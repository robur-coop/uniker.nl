---
name: ptt
kind: unikernel
description: Unikernels for emails (SMTP)
repo: https://github.com/robur-coop/ptt
homepage: https://mailingl.st
tags: [email, smtp]
authors:
  - name: Romain Calascibetta
    email: romain.calascibetta@gmail.com
    url: https://din.osau.re/
---

`ptt` is a suite of unikernels designed to send and receive emails. They bring
together a whole suite of libraries for verifying, manipulating, processing
and/or generating emails. We will therefore give a brief overview of them and
explain how to use and deploy them.

These unikernels are available on our reproducible platform:
- [`lipap.hvt`][lipap.hvt]
- [`nec.hvt`][nec.hvt]

## `nec`, sign incoming emails with DKIM

`nec` is a unikernel that allows incoming emails to be signed and, potentially,
a primary DNS server to be synchronised with public keys. To understand how
`nec` works, you need to understand [DKIM][dkim] and [ARC][arc] signatures.
When an email passes through or is received by an SMTP server, a signature is
usually added to it.

### DKIM and DNS

DKIM is a signing mechanism that allows the content of an email, as well as
certain fields, to be verified against a DNS authority: in other words, a
signature is attached to a domain name. For example, an email's signature can
be verified using a public key that is normally available via the
`<selector>._domainkey.your-domain.name` record.

In other words, setting up DKIM verification is intrinsically linked to what is
available in your [`zonefile`][zonefile]. This is why `nec` can synchronise
with your `zonefile` via [`nsupdate(8)`][nsupdate]. Whilst not mandatory, it is
generally advisable to _rotate_ the DKIM key in order to limit the compromise
of emails to a specific period.

`nec` can therefore be integrated, for example, with [our primary DNS
server][dns-primary], but it can also be integrated with a name server such as
[bind9][bind9]. By default, `nec`'s communication protocol is SMTP, meaning
that it receives and sends signed emails via SMTP. However, some
infrastructures prefer the [Milter protocol][milter], which `nec` also supports
(for DKIM signing only).

:::annotate

We will assume that Solo5 is available and that you have a `tap0` interface as
well as a `br0` bridge that the unikernel can use. Let's take the example of a
domain name **example.org**.

```shell
$ ip link add br0 type bridge
$ ip addr add 10.0.0.1/24 dev br0
$ ip link set br0 up
$ ip tuntap add tap0 mode tap
$ ip link set tap0 master br0
$ ip link set tap0 up
```

:::

The explanations below are fairly straightforward and describe scenarios using
only `solo5-hvt`, but you can easily replicate these scenarios using
[Albatross][albatross] or [Aussi][aussi].

#### `nec` and `bind9`

In order for the unikernel to communicate with a `bind9` server managing a
particular zone, we need to generate a symmetric key.

:::annotate

The key is generated here.

```shell
$ tsig-keygen -a hmac-sha256 nec._update.example.org >> /etc/bind/nec.key
```

We store the secret in the variable `SECRET`.

```shell
$ SECRET=$(sed -n 's/.*secret "\(.*\)";.*/\1/p' /etc/bind/nec.key)
```

And we add this key to the `bind9` configuration.

```shell
$ echo 'include "/etc/bind/nec.key";' >> /etc/bind/named.conf.local
```

Here, we assume that `zone "example.org"` already exists, but we need to
authorise both the update and the transfer using our unikernel.

```shell
$ cat >>/etc/named.conf.local<<EOF
zone "example.org" {
  allow-update { key "nec._update.example.org"; };
  allow-transfer { key "nec._update.example.org"; };
};
EOF
$ named-checkconf
```

We can now start our name server.

```shell
$ named
```

:::

At this stage, we can launch our unikernel `nec.hvt` with a few options. `nec`
will first query your primary DNS server for some information to check whether
a public key already exists. If it has expired or if `nec` is unable to
regenerate the associated private key from the "password" and the _iterations_,
a new entry will be generated in your `zonefile` in the form `dkim-<iteration>`
(`--selector 'dkim-%d'`). Thereafter, `nec` will be able to sign incoming
emails, and recipients will be able to verify their integrity using this new
entry.  Otherwise (if the key has not yet expired and if `nec` can regenerate
the private key from the "password"), `nec` sets a timer to rotate the keys
before they expire (you can specify the expiry time using the `--expiration`
option).

```shell
$ PASSWORD=$(dd if=/dev/urandom count=1 bs=32 | base64 -)
$ solo5-hvt --net:service=tap0 -- nec.hvt \
  --ipv4 10.0.0.2/24 --ipv4-gateway 10.0.0.1 \
  --domain example.org \
  --nameserver udp:10.0.0.1 \
  --dst 10.0.0.1 \
  --password $PASSWORD \
  --algorithm ed25519 \
  --dns-server 10.0.0.1 \
  --dns-key nec._update.example.org:SHA256:$SECRET \
  --verify-domain-key --update-domain-key \
  --selector 'dkim-%d' \
  --expiration 30d
```

So one of the key points to understand about `nec` is its _stateless_ nature:
it is based on your _password_ and the contents of your `zonefile` that `nec`
decides whether or not to add the DKIM public key. If you stop the unikernel
and restart it a second time, as it will already have created the new entry, on
the second run it will simply set a timer until the key expires.

To check that everything is working properly, you can use our [`blaze`][blaze]
tool, our Swiss Army knife for emails. Our unikernel `nec.hvt` is configured
(via its `--dst` option) to send signed emails to 10.0.0.1 (which corresponds
to your local network). We therefore expect there to be an SMTP server at this
IP address that can relay the signed emails.

:::annotate

First, we start an SMTP server running in the background, which `nec.hvt` can
connect to and which saves incoming emails in the `mails/` folder.

```shell
$ opam pin add blaze https://github.com/dinosaure/blaze
$ mkdir mails
$ blaze srv -o mails/ 10.0.0.1:25 &
```

We can then simulate sending an email (again using `blaze`) to our unikernel.

```shell
$ echo 'Hello World!' \
  | blaze make --from alice@example.org --to bob@example.org \
      -f 'Subject: A simple DKIM test' \
  | blaze send -s alice@example.org -r bob@example.org \
      -h client.example.org -n udp:localhost --internal - smtp.example.org
```

We can now check the email we have received, noting that the information (and
in particular the public DKIM key) is available on our `bind9` server.

```shell
$ blaze dkim verify --newline crlf -n udp:localhost mails/*.eml
```

:::

The `nec` unikernel is therefore _stateless_ and should operate on a local
network to sign incoming emails and forward them, once signed, to another SMTP
service for relaying. The principle is that the signing mechanism is
_containerised_ both in terms of the code that runs (since it is a unikernel)
and in terms of the network (it is a unikernel designed for a local network).

### Milter protocol

The example using `bind9` demonstrates how to deploy `nec` in a network where
it would communicate with other services (such as email submission or
forwarding) that use SMTP; however, there is another protocol that allows `nec`
to be integrated into an existing infrastructure such as [Postfix][postfix].

As for `nec`, you simply need to run it with the additional option `--milter
8891` (the port). This still requires configuration with your name server (as
we saw earlier with `bind9`). Next, you need to configure `postfix`: we'll
assume that you only want to sign emails at the time of submission (i.e. when
one of your users wishes to send an email under your authority).

```shell
$ postconf -P 'submission/inet/smtpd_milters=inet:10.0.0.2:8891'
$ postconf -P 'submission/inet/milter_default_action=tempfail'
$ postconf -e 'non_smtpd_milters = inet:10.0.0.2:8891'
$ postfix reload
```

You can still test the signature using `blaze`, but you'll need to enter your
password when submitting it, of course.

## `lipap`, a mailing list manager

The primary aim of the `ptt` project is to provide a turnkey mailing list
service. This service is implemented via our unikernel `lipap`: it is also an
SMTP server, like `nec`, but it handles port 25, TLS certificate requests and
the submission port, enabling the setup of a forum.

Such a system generally needs to generate DKIM signatures, as we have seen with
`nec`, but also so-called ARC signatures: incoming emails have been sent by
third parties, and our unikernel acts as a relay, _modifying_ these emails
(and, in doing so, compromising their integrity and the chain of verification)
before forwarding them to other peers. We need (and indeed are required) to
sign these emails to confirm that we have carried out our checks (DKIM and
SPF), that we are modifying these emails, and that, despite all this, the other
peers can trust us.

ARC works more or less like DKIM in terms of DNS and your domain name: it is
also necessary to publish a public key in your `zonefile`. This allows peers to
verify the emails we send them, despite our modifications.

So, this time, we're going to deploy three unikernels:
- `lipap`, to handle incoming connections
- `nec`, for DKIM signing as we saw earlier
- `nec`, but this time for ARC signing

These last two unikernels will then _forward_ the signed emails to `lipap` so
that it can send them on to the actual recipients (ensuring that the signing
mechanism, whether DKIM or ARC, remains on the local network). So we're going
to need two new interfaces:

```shell
$ ip tuntap add tap1 mode tap
$ ip link set tap1 master br0
$ ip link set tap1 up
$ ip tuntap add tap2 mode tap
$ ip link set tap2 master br0
$ ip link set tap2 up
```

We can now move on to configuring the information required by `lipap`. `ptt`
provides a small executable that allows you to prepare the image required by
`lipap`: this image is a simple FAT32 image used to store certain configuration
files as well as temporary error logs (you can easily examine its contents
using `mount -t vfat disk.img /mnt`). We will also generate a random value,
which we will use to generate a TLS certificate _in-the-fly_ for our `lipap`
unikernel. It is possible, using our other unikernel
[`letsencrypt`][letsencrypt], to obtain a certificate from Let's Encrypt, but
that is not the subject of this tutorial.

```shell
$ ptt create disk.img
$ ptt add disk.img --domain example.org devel --moderator mod@example.org \
  --subscriber alice@example.org
$ ptt show disk.img --domain example.org
Temporary emails: 0
Lists: 1
$ dd if=/dev/urandom bs=32 count=1 status=none | base64 - > cert.key.seed
```

We can now launch our first unikernel! Its purpose will be to forward all
emails to a specific address: 10.0.0.1 (using the `--forward-to` option). If
this is not specified, `lipap` can perform the usual DNS resolution to deliver
the emails to their actual recipients (such as Gmail, mailbox.org, etc.).
Please bear in mind that this is a test deployment (the same applies to the
certificate).

:::annotate

```shell
$ solo5-hvt --block:lipap=disk.img --net:service=tap0 -- lipap.hvt \
  --ipv4=10.0.0.2/24 --ipv4-gateway=10.0.0.1 \
```

Here, we specify our _nameserver_ as our primary DNS server. It is possible to
do this because **all** our emails should be routed to 10.0.0.1, but in a
real-world scenario, we would need to specify an actual DNS resolution server.

```shell
  --nameserver udp:10.0.0.1 \
  --domain example.org \
```

`--destination` specifies our unikernel for adding an ARC signature.
`--submission-destination` specifies our unikernel for adding a DKIM signature.
We then authorise the forwarding of emails signed by these unikernels.

```shell
  --destination 10.0.0.3 \
  --submission-destination 10.0.0.4 \
  --forward-granted-for 10.0.0.3/32 \
  --forward-granted-for 10.0.0.4/32 \
  --forward-to 10.0.0.1 \
  --cert-key-seed $(cat cert.key.seed)
```

As our unikernel generates a certificate on the fly, it is not associated with
any [CAs][ca]. We will therefore extract a key fingerprint from it so that,
when sending emails, we can verify that we are indeed communicating with our
unikernel via TLS.

```shell
$ openssl s_client -starttls smtp \
    -connect 10.0.0.2:25 < /dev/null 2>/dev/null \
  | openssl x509 2>/dev/null \
  | openssl x509 -pubkey -noout \
  | openssl pkey -pubin -outform der \
  | openssl dgst -sha256 -binary | base64 - > fingerprint.txt
```

:::

We can now deploy our two other unikernels, `nec`, and, in particular, reuse
our symmetric key (as [seen](#nec-and-bind9) in the deployment of a DKIM signer)
to communicate with our primary DNS server. Here's how we deploy our unikernel
for ARC signatures.

:::annotate

```shell
$ PASSWORD=$(dd if=/dev/urandom count=1 bs=32 status=none | base64 -) 
$ solo5-hvt --net:service=tap1 -- nec.hvt \
  --ipv4 10.0.0.3/24 --ipv4-gateway 10.0.0.1 \
  --nameserver udp:10.0.0.1 \
  --domain example.org \
```
We would like to make it clear here that we wish to forward our emails to
`lipap`.

```shell
  --dst 10.0.0.2 \
```

In particular, we add the key fingerprint used by our unikernel `lipap`, which
we extracted using `openssl`, so that they can communicate via `starttls`.

```shell
  -a "key-fp:SHA256:$(cat fingerprint.txt)" \
  --with-arc \
  --password $PASSWORD \
  --selector 'arc-%d' \
  --dns-server 10.0.0.1 \
```

`$SECRET` is the value generated by `tsig-keygen`, which we used in our `nec`
[example](#nec-and-bind9) to generate a DKIM signature.

```shell
  --dns-key nec._update.example.org:SHA256:$SECRET \
  --verify-domain-key --update-domain-key \
  --expiration 30d
```

:::

And we can replicate the deployment of our unikernel for DKIM signatures.

```shell
$ PASSWORD=$(dd if=/dev/urandom count=1 bs=32 status=none | base64 -) 
$ solo5-hvt --net:service=tap2 -- nec.hvt \
  --ipv4 10.0.0.4/24 --ipv4-gateway 10.0.0.1 \
  --nameserver udp:10.0.0.1 \
  --domain example.org \
  --dst 10.0.0.2 \
  -a "key-fp:SHA256:$(cat fingerprint.txt)" \
  --with-dkim \
  --password $PASSWORD \
  --selector 'dkim-%d' \
  --dns-server 10.0.0.1 \
  --dns-key nec._update.example.org:SHA256:$SECRET \
  --verify-domain-key --update-domain-key \
  --expiration 30d
```

### In practice!

The _pipeline_ is now complete. We can set up a `blaze` server to simulate the
Internet (as all emails will be forwarded to 10.0.0.1) and simulate the
registration of a new user and the sending of an email to the mailing list.

:::annotate
```shell
$ blaze srv -o mails/ 10.0.0.1:25 &
```

Here, `bob@example.org` attempts to register with `devel@example.org`. This
generates an email with a DKIM signature (which you can verify using `blaze
dkim verify`) that is sent to `mod@example.org`, as specified when configuring
our `disk.img` image.

```shell
$ echo 'Hello!' \
  | blaze make --from bob@example.org --to devel-subscribe@example.org \
    -f 'Subject: Subscribe' \
  | blaze send -s bob@example.org -r devel-subscribe@example.org \
    -a "key-fp:SHA256:$(cat fingerprint.txt)" \
    -n udp:localhost \
    --internal - smtp.example.org
```

Next, we assume the identity of `mod@example.org` and accept Bob's request,
which involves sending an email to a specific address.

```shell
$ echo 'Accept!' \
  | blaze make --from mod@example.org \
    --to devel-subscribe-accept-bob=example.org@example.org \
    -f 'Subject: Accept Bob!' \
  | blaze send -s mod@example.org \
    -r devel-subscribe-accept-bob=example.org@example.org \
    -a "key-fp:SHA256:$(cat fingerprint.txt)" \
    -n udp:localhost \
    --internal - smtp.example.org
```

Finally, Bob can send an email to `devel@example.org`. This email will be
forwarded to all subscribers (including `alice@example.org`). Finally, Bob can
send an email to `devel@example.org`. This email will be forwarded to all
subscribers (including `alice@example.org`). This time, we can check the new
emails using `blaze arc verify`.

```shell
$ echo 'Hello everyone!' \
  | blaze make --from bob@example.org --to devel@example.org \
    -f 'Subject: Hello everyone!' \
  | blaze send -s bob@example.org -r devel@example.org \
    -a "key-fp:SHA256:$(cat fingerprint.txt)" \
    -n udp:localhost \
    --internal - smtp.example.org
```
:::

There you go, the mailing list system is up and running! It's only local at the
moment, but all you need to do is specify a valid `--nameserver` (a DNS server
such as [uncensoreddns.org][uncensoreddns] or another [unikernel][annuaire])
and remove the `--forward-to` option from `lipap` (so that emails can be sent
out).

## `ptt` and OCaml

Modularity is central to the `ptt` project and to what we generally offer in
OCaml. Furthermore, `ptt` comprises a series of email-related implementations;
here is a comprehensive list of them so that you have all the pieces to hand:
- [`mrmime`][mrmime] allows you to parse and encode emails in accordance with
  standards. It is one of the cornerstones of the project.
- [`prettym`][prettym] is a small, slightly more general-purpose library that
  handles what is known as _folding whitespace_ when generating emails
- [`unstrctrd`][unstrctrd] is the _opposite_ of `prettym`; it decodes the most
  general form of email field values
- [`rosetta`][rosetta] (and its friends) normalises certain encodings to UTF-8
  (such as KOI8 or ISO-8859)
- [`ocaml-dkim`][ocaml-dkim] is, of course, the benchmark OCaml implementation
  for verifying and signing emails with a DKIM signature
- [`ocaml-arc`][ocaml-arc], in this case, relates to ARC
- [`colombe`][colombe] / `sendmail` is the implementation of the SMTP protocol
- [`ocaml-dmarc`][ocaml-dmarc] is the tool used to perform DMARC verification
- [`uspf`][uspf] performs SPF verification
- [`emile`][emile] is one of the most comprehensive implementations for email
  addresses
- and, of course, [`blaze`][blaze], our Swiss Army knife for emails and their
  archiving.

[zonefile]: https://en.wikipedia.org/wiki/Zone_file
[nsupdate]: https://linux.die.net/man/8/nsupdate
[dkim]: https://en.wikipedia.org/wiki/DKIM
[arc]: https://en.wikipedia.org/wiki/Authenticated_Received_Chain
[dns-primary]: https://builds.robur.coop/job/dns-primary-git/
[bind9]: https://www.isc.org/bind/
[milter]: https://en.wikipedia.org/wiki/Milter
[blaze]: https://github.com/dinosaure/blaze
[postfix]: https://www.postfix.org/
[letsencrypt]: https://builds.robur.coop/job/dns-letsencrypt/
[ca]: https://en.wikipedia.org/wiki/Certificate_authority
[uncensoreddns.org]: https://blog.uncensoreddns.org/
[annuaire]: https://github.com/dinosaure/annuaire
[mrmime]: https://github.com/mirage/mrmime
[prettym]: https://github.com/dinosaure/prettym
[unstrctrd]: https://github.com/dinosaure/unstrctrd
[rosetta]: https://github.com/mirage/rosetta
[ocaml-dkim]: https://github.com/mirage/ocaml-dkim
[ocaml-arc]: https://github.com/robur-coop/ocaml-arc
[colombe]: https://github.com/mirage/colombe
[ocaml-dmarc]: https://github.com/dinosaure/ocaml-dmarc
[uspf]: https://github.com/mirage/uspf
[emile]: https://github.com/mirage/emile
[lipap.hvt]: https://builds.robur.coop/job/lipap/build/latest
[nec.hvt]: https://builds.robur.coop/job/nec/build/latest
[uncensoreddns]: https://blog.uncensoreddns.org/
