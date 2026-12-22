# Dominica Solomon, PMP, GISP — Professional Portfolio

This repository powers my public GIS and project management portfolio.

## Editing the website

**All portfolio information is in [portfolio-data.js](portfolio-data.js).** The website design and functionality live in `index.html` and `portfolio.js`, so you do not need to modify the design to update your information.

1. Open [portfolio-data.js](portfolio-data.js) in this repository.
2. Click the pencil icon (**Edit this file**).
3. Update the text between the quotation marks. Leave the quotation marks, property names, brackets, and commas intact.
4. Click **Commit changes**, enter a short description, and commit to the `main` branch.
5. GitHub Pages will redeploy your website; check the site after the deployment finishes.

### What to edit

| Section | Field in portfolio-data.js |
|---|---|
| Name, credentials and headline | `name`, `certificationsShort`, `hero` |
| GIS and project management case studies | `projects` |
| Professional biography and skills | `about` |
| Certifications and education | `credentials` |
| Presentations | `presentations` |
| Printable résumé | `resume` |
| LinkedIn or professional contact links | `contactLinks` |

To add a project, copy one complete project object, paste it into the `projects` array with a comma between objects, and replace its text. Use `gis`, `management`, or `both` as the category.

After uploading an approved map, photo or graphic into the repository (for example, `assets/my-map.png`), put that relative path in the project's `image` field and describe it in `imageAlt`. Use `projectUrl` and `projectUrlLabel` to link to public work such as an ArcGIS StoryMap or approved project report.

To include a verified certification link, enter its public credential URL in that credential's `verificationUrl` field.

To add a professional contact link, replace the empty `contactLinks` array with an array of objects containing `label` and `url` (for example, a link to your own LinkedIn profile). Do not include personal phone numbers or email addresses unless you want them to be public.

## Privacy and accuracy

This is a public repository and website. Only publish materials you own or are authorized to share. The first version contains résumé-based professional experience summaries, not original maps or client datasets. Review all metrics and certification details before future edits. Do not publish confidential employer maps, internal systems, private contact information, client records, or credential IDs.

## Hosting

GitHub Pages serves the site from the root of the `main` branch. The website uses plain HTML, CSS and JavaScript; it requires no build system or paid dependencies.
