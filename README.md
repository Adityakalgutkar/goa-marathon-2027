# Goa Marathon 2027

New site for Goa Marathon 2027. Static HTML and CSS, no build step.

Pages: Home, About, Races, Bib Expo, Rules, Contact.

## Deploying

Every push to `main` uploads the site to goamarathon.org (BigRock) through GitHub Actions, using the FTP_SERVER, FTP_USERNAME and FTP_PASSWORD secrets. Only changed files are uploaded. `.htaccess` and `old-backup/` on the server are never touched.
