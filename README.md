# NATS for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[NATS](https://github.com/nats-io/nats-server) — an open-source
messaging system — for TerraMaster NAS devices running TOS 7.0+.

Single container, no external database. Packaged from the
official NATS Alpine container image, `nats:2.15.3-alpine`,
with JetStream enabled and its file store in the TOS data
folder. Only the client port is published, on port 18148: a
single-node server with no web interface; the monitoring and
cluster ports are not published.

## License

NATS is licensed under the **Apache-2.0** license; see
`upstream-LICENSE.txt`.

## First run

Authentication is off and the protocol is unencrypted, so
anyone who can reach the port can read and publish all
messages. Use it only on a trusted LAN and never expose it to
the internet. Back up the data folder with the rest of your
NAS data: it holds the JetStream store.
