# Blogger page content updates

These files are prepared page content for `bollynewshere.blogspot.com`. They are stored in GitHub as the source of truth, but Blogger Pages are separate content records and are not automatically updated by importing the theme.

## Import the updated theme

1. Open Blogger Dashboard for `bollynewshere.blogspot.com`.
2. Go to **Theme → Restore/Upload**.
3. Download the repository's `index.html` file from the `main` branch and upload it as the Blogger XML theme.
4. Preview the site on desktop and mobile before confirming the import.

## Update or create these Blogger Pages

Open **Pages** in Blogger. Replace the body of the existing page with the matching file below; create a page if it does not already exist. Keep the page titles and permalinks shown here.

| Blogger page title | Permalink | GitHub source |
|---|---|---|
| About Us | `about-us` | `blogger-pages/about-us.html` |
| Contact Us | `about` | `blogger-pages/contact-us.html` |
| Privacy Policy | `privacy` | `blogger-pages/privacy-policy.html` |
| Disclaimer | `disclaimers` | `blogger-pages/disclaimers.html` |
| Terms and Conditions | `terms-conditions` | `blogger-pages/terms-conditions.html` |
| Editorial Policy | `editorial-policy` | `blogger-pages/editorial-policy.html` |

## After importing

1. Check that the navigation menu links only to this website's own categories and pages.
2. Check the homepage hero slider, latest-stories ticker, category links, recent posts, sidebar and footer.
3. Open every legal/editorial page and confirm its content and permalink.
4. Send a test message through the Contact Us form and confirm it arrives. Do not treat the form as operational until this end-to-end test passes.
5. Check each post has a meaningful Blogger post title, a useful original article, a clear publication date, relevant labels and descriptive image alt text.
6. Review the live feed and unpublish or correct any incomplete, blank-title, test, placeholder or unrelated posts. The theme intentionally does not invent article titles from URL slugs.
7. Verify the AdSense publisher ID belongs to the correct account and configure the Blogger `ads.txt` setting only with the exact seller line provided by the AdSense account. Do not copy another publisher's ID.
8. In **Settings → Crawlers and indexing → Custom robots.txt**, if you enable a custom file, use this conservative content:
   ```text
   User-agent: *
   Disallow: /search
   Allow: /
   Sitemap: https://bollynewshere.blogspot.com/sitemap.xml
   ```
   Do not add a site-wide `Disallow: /` rule. Confirm the sitemap remains accessible.
9. Add the exact `ads.txt` seller line shown in your own AdSense account under Blogger's custom ads.txt setting. Do not guess or reuse another publisher ID.
10. Test mobile layout, HTTPS, sitemap, robots.txt and Search Console after the theme is live.

## Important

- Importing the theme does not update Blogger Pages or repair existing Blogger post records.
- The Contact Form widget is part of the theme source, but it will not appear on the live site until the theme is imported and the form is tested.
- Do not publish a fake contact email address.
- The Privacy Policy must accurately describe the services actually enabled on the website (for example, AdSense, Analytics, newsletter tools or embedded third-party services).
- A compliant theme does not guarantee AdSense approval. Approval also depends on the complete live site, its original content, policies and account status.
