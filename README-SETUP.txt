SHIVANSH SUTEL — PORTFOLIO DEPLOYMENT PACKAGE

WHAT'S INCLUDED
- index.html: public portfolio
- /admin/: Decap CMS editor dashboard
- /content/portfolio.json: editable portfolio content
- /media/certificates/: uploaded certificate assets
- netlify.toml: basic Netlify publishing settings

IMPORTANT: CMS CONNECTION IS A SETUP STEP, NOT YET ACTIVE.
The admin dashboard requires a Decap Turbo site ID. Do not publish and expect /admin to save changes until you complete the connection below.

RECOMMENDED SETUP
1. Create a GitHub repository named shivansh-portfolio under github.com/shivansh-sutel. Keep the branch name main.
2. Upload the CONTENTS of this folder (index.html, admin, content, media, netlify.toml) to the repository root. Do not upload the enclosing folder as an extra nested directory.
3. Create a free account at https://decapcms.org/turbo/ and connect your GitHub account. Install/authorize the Decap Turbo GitHub App for this repository.
4. In Decap Turbo, create a site for repository shivansh-sutel/shivansh-portfolio, branch main, config path admin/config.yml, and admin URL https://YOUR-NETLIFY-SITE.netlify.app/admin/. Copy the Site ID.
5. Replace REPLACE_WITH_DECAP_TURBO_SITE_ID in admin/config.yml with that Site ID, then commit the file.
6. Import the GitHub repository into Netlify and deploy with publish directory set to the repository root (no build command needed).
7. Open /admin/ on your published site and sign in to Decap Turbo. Use invite-only access if you later add other editors.

EDITING
In /admin/, edit profile, skills, projects, education, experience, certifications, milestones and contact details. Upload certificates in the Certifications and achievements section. Publish changes; the CMS commits them to GitHub and Netlify rebuilds the site.

CERTIFICATES
Use PDF, JPG or PNG. The public site shows View and Download actions for uploaded files. The preview uses an in-page PDF viewer with a fallback link for mobile browsers that do not render embedded PDFs.

SECURITY / NOTES
- Never put GitHub passwords, personal access tokens, or private keys in this folder or website code.
- The old browser-local Manage Portfolio editor has been removed; edits now go through the authenticated CMS.
- Decap Turbo Free currently has plan limits; check its current plan details before relying on it for heavy use.
- Keep the GitHub repository private if you do not want source/content files publicly browsable. Public site content itself is public once deployed.
