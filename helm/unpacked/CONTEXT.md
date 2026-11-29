# unpacked — domain redirect

The Unpacked by Mugiwara website was retired on 2026-11-29. `unpackedbymugiwara.com`, `www.` and
any other subdomain (public DNS is a wildcard) now redirect (301) to
https://www.youtube.com/@UnpackedByMugiwara. Traefik answers the redirect itself via
`noop@internal`, so there is no Deployment, image, pull secret or PVC.

- **TLS:** the Let's Encrypt cert (HTTP-01) covers only the apex and `www.` — HTTP-01 can't issue
  wildcards. Other subdomains redirect fine over HTTP; over HTTPS they hit Traefik's default
  self-signed cert first. Fixing that needs a DNS-01 issuer, which this repo doesn't have.
- **In-cluster DNS:** keep the `unpackedbymugiwara.server` block in `helm/coredns-custom.yaml`;
  cert-manager's HTTP-01 self-check still needs it to renew the cert (router blocks hairpin).
- The site's source still lives in the private `SaratAngajalaoffl/unpacked-by-mugiwara-web` repo;
  restoring it means reverting the commit that introduced this file's current contents (and
  re-sealing the `ghcr-pull` secret if the PAT has expired).
