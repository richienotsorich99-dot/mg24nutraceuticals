# MG-24 Nutraceuticals Website

Static site hosted on Cloudflare Pages. The files here are the BUILT output of the Astro project (source: MG24_GoLive_source.zip in the mg24\go-live folder). To change the site, edit the source, run `npm install && npm run build`, and copy the contents of `dist/` here.

Enquiry forms deliver to info@mg24nutra.com via FormSubmit (one-time activation click needed on first submission).

- **Live site:** https://mg24nutraceuticals.com
- **Pages project:** https://dash.cloudflare.com/?to=/:account/pages/view/mg24nutraceuticals
- **GitHub repo:** https://github.com/richienotsorich99-dot/mg24nutraceuticals

## How updates work

Cloudflare Pages auto-deploys on every push to the `main` branch. To update the site:

```bash
# replace the files with a fresh dist/ build, then:
git add -A
git commit -m "describe your change"
git push
```

Cloudflare picks up the push within seconds, builds (no build step needed — it's plain HTML), and deploys automatically. Check progress under the "Deployments" tab in the Cloudflare Pages dashboard.

## Rolling back

In the Pages dashboard → Deployments tab, any previous deployment can be re-promoted to production with "Retry deployment" / "Rollback" from its menu.

## Preview deployments

Pushing to any branch other than `main` (or opening a pull request) creates a preview URL (`<hash>.mg24nutraceuticals.pages.dev`) without affecting the live site — useful for testing changes before merging to `main`.
