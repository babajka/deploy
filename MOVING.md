# Moving to a new server

For replacing a server, including upgrading Ubuntu: set up a new VM next to the old one, test it,
switch DNS. Do staging first, leave it running for a few days, then do production.

Commands run on your own computer, from a checkout of this repo, unless it says otherwise.

## 1. Before

- [ ] List the cron jobs on the old server: `crontab -l` and `sudo crontab -l`.
- [ ] List the DNS records of every domain in `caddy/`, including `AAAA` (IPv6).
- [ ] Write down the old server's IP: you need it after the domain has moved.
- [ ] Lower the DNS TTL to 5 minutes, at least a day ahead.
- [ ] Back up the database.
- [ ] Check that the server will be able to download both app images from ghcr.io.

## 2. Set up the new VM

- [ ] Create an Ubuntu LTS VM with your SSH key.
- [ ] Allow its IP in the database's access list.
- [ ] Run the setup, with `staging` or `production` at the end:

```bash
rsync -r --exclude=.git ./ root@NEW_IP:/root/deploy/ && ssh root@NEW_IP bash /root/deploy/setup-vm.sh staging
```

- [ ] It ends by printing the commands that copy the config and data from the old server and start the
      apps. Run those. Resized images aren't copied: they are created again when needed.

## 3. Test it before anyone else sees it

The new server uses self-signed certificates until step 4, hence `-k`:

```bash
curl -k --resolve dev.wir.by:443:NEW_IP https://dev.wir.by/be
```

- [ ] To click through the site, point its domains at the new IP in your `/etc/hosts` and use a fresh
      browser profile.
- [ ] Check the home page, an article with images, RSS, an audio file, login, and publishing from
      Fibery. It uses the same database as the old server, so changes are real.

## 4. Get real certificates

Doing this before the switch means HTTPS never stops working.

- [ ] On the **old** server, forward certificate checks to the new one. For nginx, add this to every
      HTTPS `server` block whose domain is moving, and reload nginx:

```nginx
location /.well-known/acme-challenge/ {
    proxy_pass http://NEW_IP;
    proxy_set_header Host $host;
}
```

- [ ] On the **new** server, set `CADDY_GLOBAL_OPTIONS=` (empty) in `/srv/wir/.env`, then run
      `docker compose up -d caddy` in `/srv/wir`.
- [ ] `docker compose logs caddy` shows `certificate obtained successfully` for each domain, and the
      `curl` command above works without `-k`.

## 5. Switch

- [ ] Copy the RSS feeds and audio again, to catch recent changes.
- [ ] Point the DNS records (`A` and `AAAA`) at the new server.
- [ ] Move the cron jobs that are still needed, so that they run on one server only.
- [ ] Watch the logs on both servers.

**To go back:** point DNS at the old server again. It hasn't changed, but copy back any RSS or audio
files created since the switch.

## 6. After 1–2 weeks

- [ ] The old server gets no more traffic.
- [ ] Remove its IP from the database's access list.
- [ ] Rotate the secrets. Changing the session or JWT secret logs everyone out.
- [ ] Delete the old VM. Keep old staging until production has moved: the Map of Legends is copied
      from it.
- [ ] Restore the DNS TTL.

## What changes in the move from nginx

- `www.` addresses redirect to the plain domain instead of serving a second copy of the site.
- `map.wir.by` moves from staging to production, because it's a public site.
- `diary.wir.by` and `tinder.wir.by` redirect every path to their page, not just `/`.
- `api6.`, `dev6.`, `www.api.` and `www.api-prod.` are dropped.
- The `babajka-analytics` cron jobs are not moved: the site no longer shows those numbers.
