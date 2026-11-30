# Deploy the PostForge public website

1. Edit `contact-config.js`: enter a real public support email between the quotes. Review legal text for your actual operator identity, data practices and applicable law. Add operator name/address where legally required.
2. Create a public GitHub repository named `postforge` (or `postforge-site` if that name already exists). Upload **only** the contents of this folder, including `.nojekyll`. Never upload your local data, OAuth files, launch URL, tokens, videos or `.secret` files.
3. Settings > Pages > Build and deployment > Deploy from a branch > main > /(root) > Save. Wait for the GitHub Pages URL to appear.
4. Open the published site and each legal page in a private window. Example URLs (replace USERNAME and repository):
   - https://USERNAME.github.io/postforge/
   - https://USERNAME.github.io/postforge/terms.html
   - https://USERNAME.github.io/postforge/privacy.html
5. Enter the real URLs in TikTok developer app. If asked for URL property verification, choose URL prefix, use the actual published prefix, and upload the signature file supplied by TikTok to the exact path it requests. Commit it unchanged and check its public URL, then click Verify. Do not invent a signature.

GitHub Pages hosts static legal pages only, not the PostForge API or OAuth callback. TikTok app audit and scopes are still required. Direct Post public visibility is not guaranteed.

Official docs: https://developers.tiktok.com/docs/en/getting-started-create-an-app and https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
