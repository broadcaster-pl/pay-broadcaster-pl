# AGENTS.md — broadcaster-pl/pay-broadcaster-pl

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-broadcaster-pl`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/broadcaster.pl/pay-broadcaster-pl-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
