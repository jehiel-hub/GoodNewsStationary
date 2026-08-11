# Good News Stationery

Static website for Good News Stationery in Kigali.

## HTTPS Support

This project is a static HTML/CSS/JS website. HTTPS is enabled by the server that hosts it, not by the static files themselves.

### Local HTTPS testing

1. Generate a self-signed certificate in the project root:

```powershell
openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 365 -subj "/CN=localhost"
```

2. Run the local HTTPS server:

```powershell
node server.js
```

3. Open:

```text
https://localhost:8443/
```

> Browsers will warn when using a self-signed certificate. This is expected for local testing.

### Production HTTPS

For real HTTPS in production, deploy the site to a hosting provider that issues TLS automatically, such as:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages

These services provide secure HTTPS without requiring certificate setup in your repository.

## DNS Records

To point a custom domain at your hosted site, add DNS records at your domain registrar or DNS provider.

- For `www.example.com` with GitHub Pages, Netlify, Vercel, or Cloudflare Pages:
  - Add a `CNAME` record for `www` pointing to the provider’s target hostname.
  - Example: `CNAME www -> your-site.netlify.app`.

- For a root domain like `example.com`:
  - Use `A` records to point to the provider’s IPv4 addresses.
  - Some hosts also support `ALIAS` or `ANAME` records at the root.

- If your provider uses an IP address:
  - Add `A` records for `@` pointing to the IPs they provide.

### Example DNS entries

- `A @ 104.198.14.52`
- `A @ 35.185.44.232`
- `CNAME www your-site.examplehost.com`

> After updating DNS, wait for propagation (usually a few minutes to a couple of hours), then verify the site loads securely at your custom domain.
