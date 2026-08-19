# Zibele LLC website

Static site for [zibele.com](https://zibele.com): HTML, CSS, and a small JS file. No build step.

## Local preview

Open `index.html` in a browser, or from this folder:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Cloudflare Pages

1. Log in at [dash.cloudflare.com](https://dash.cloudflare.com).
2. **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Authorize GitHub and select this repository.
4. Settings:
   - Production branch: `main`
   - Framework preset: **None**
   - Build command: leave empty
   - Build output directory: leave empty
5. **Save and Deploy**.
6. After the first deploy, **Custom domains** → add `zibele.com` and `www.zibele.com`.
7. In Namecheap, change nameservers to the two Cloudflare nameservers shown (or add the DNS records Cloudflare lists if you keep Namecheap DNS).

Cloudflare issues HTTPS automatically. Later pushes to `main` republish the site.
