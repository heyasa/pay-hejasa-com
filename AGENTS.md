# AGENTS.md — heyasa/pay-hejasa-com

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-hejasa-com`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/hejasa.com/pay-hejasa-com-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
