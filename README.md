# Agile Sustainable Development

Static website for Agile Sustainable Development (ASD), designed for the existing GitHub Pages project site at <https://dhtardini.github.io/asd/>.

## Publish on GitHub Pages

1. In the `dhtardini/asd` repository, replace the existing `index.html`, `about.html`, `service.html`, and `contact.html` with the versions in this folder.
2. Add `styles.css` and `script.js` to the repository root.
3. Replace `feature.html` with the included redirect so the old consultancy page continues to lead to Services.
4. Keep the existing `images/` and `img/` folders. The new pages reuse the ASD logo and existing sustainability illustrations. Keep all existing support folders as well; the redesigned pages do not depend on third-party scripts or the legacy theme files.
5. Commit and push the changes to the branch configured for GitHub Pages (the live site currently uses the repository root on `main`).
6. Wait for the Pages deployment to finish, then open <https://dhtardini.github.io/asd/> and check Home, About, Services, and Contact.

All page, stylesheet, script, image, and in-page links use relative paths, so the project site works under `/asd/`. Contact actions use the email address and social links already published by ASD. No contact form is shown because this static site has no form-processing service configured.
