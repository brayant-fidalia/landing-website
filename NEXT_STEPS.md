# Next steps for the Fidalia Labs website

## Must do before you share the site
- [ ] **Set up Formspree.** Create a form at formspree.io, then add `PUBLIC_FORMSPREE_ID` in Cloudflare (Pages project → Settings → Variables and Secrets) as plain text, for both Production and Preview. Redeploy.
- [ ] **Test the contact form** on the live site and confirm the message reaches your inbox. Do the same on the Support page.
- [ ] **Set up the `info@` email.** Use Cloudflare Email Routing to forward `info@fidalialabs.com` to your personal inbox. Send a test message to it.
- [ ] **Confirm the domain in code.** Check that `site` in `astro.config.mjs` matches your real domain. It affects canonical links and social previews. Push the change if you edit it.
- [ ] **Review the legal pages.** The Privacy and Terms text is template content. Edit it to match what you actually do, ideally with legal counsel, then remove the "Template text" notice.

## Should do
- [ ] **Check the site on a phone** and in a couple of browsers, including the header, form and footer.
- [ ] **Add `www` as a custom domain** in the Pages project, with a redirect between `www` and the bare domain.
- [ ] **Write your own copy.** Edit the tagline and "what we do" text in `src/pages/index.astro`.
- [ ] **Make a social preview image** (1200×630). The current one is just the logo.
- [ ] **Add a sitemap.** Run `npx astro add sitemap`, then submit it in Google Search Console.

## When you have apps
- [ ] **Add each app to `src/data/apps.ts`** with its name, description, icon and store links.
- [ ] **Add app-specific privacy and support URLs.** Apple and Google require these for each app. `/privacy` and `/support` can serve the first one.
- [ ] **Update the Privacy Policy** to cover each app's data collection.

## Optional
- [ ] **Add privacy-friendly analytics**, such as Cloudflare Web Analytics (free).
- [ ] **Add social links** (X, LinkedIn, GitHub) to the footer.
- [ ] **Run Lighthouse** in Chrome DevTools for performance, accessibility and SEO.
- [ ] **Add legal and business details**, such as your LLC address or registered state, to the Terms page.

## Deployment (in progress)
- [ ] **Fix automatic builds on push.** In Cloudflare, go to Settings → Builds → Git repository. Check that the GitHub connection works, the production branch is `main`, and automatic deployments are on. If it still won't build, disconnect and reconnect the repo, or recreate the project with Connect to Git.
- [ ] **Use the `develop` branch for previews.** Set Preview branches to "All non-production branches" in Cloudflare. Push to `develop`, check the preview URL, then merge into `main` to release.
