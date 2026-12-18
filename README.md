# kupcad.com

The commercial website of [KupCAD](https://kupcad.org): one page for now, "coming soon", with
links to the open-source project's sites. Astro, built and deployed to GitHub Pages by
`.github/workflows/deploy.yml` on every push to `main`; the custom domain is `public/CNAME`.

```sh
pnpm install
pnpm dev      # http://localhost:4321
pnpm check    # astro check
pnpm build    # -> dist/
```
