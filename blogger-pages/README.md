# Blogger page content updates

These files are prepared page content for the Blogger site. They are stored in GitHub as the source of truth, but Blogger Pages are not automatically updated by the theme workflow.

## Apply the updates
1. Open Blogger Dashboard for `bollynewshere.blogspot.com`.
2. Open **Pages**.
3. Edit the existing **About Us** page and replace its body with `about-us.html`.
4. Edit the existing **Privacy Policy** page and replace its body with `privacy-policy.html`.
5. Edit the existing **Contact Us** page and replace its body with `contact-us.html`.
6. Create a new Blogger Page titled **Editorial Policy**, set its permalink to `editorial-policy` if Blogger allows, and paste the content from `editorial-policy.html`.
7. Import the updated Blogger XML theme from the repository's `index.html` file using **Theme → Restore/Upload**. The theme includes Blogger's native Contact Form widget in the footer; the Contact Us page links directly to it.
8. After importing, open the public Contact Us page, submit a test message using an email address you can access, and confirm the message arrives. Do not treat the form as operational until this end-to-end test passes.

## Important
- Do not publish a fake contact email address. The Blogger Contact Form widget is the selected contact method.
- The Contact Form widget is included in the theme source, but it will not appear on the live Blogger site until the theme is imported.
- Blogger Pages are separate content records and must be updated manually.
- The Privacy Policy must be reviewed against the actual services enabled on the site. If Analytics, newsletter tools, or other third-party services are enabled, disclose them accurately.
