# LIGHT-TECH Digital Hub website

Plain HTML, CSS and JavaScript. No install or build step.

- `index.html`: the whole page
- `images/`: photo, logo and portfolio pieces
- `vercel.json`: hosting settings

## Deploy
1. Upload these files to the top level of a GitHub repository.
2. In Vercel: Add New > Project > import the repository.
3. Framework Preset: Other. Leave build and output settings empty. Deploy.

Every commit to the main branch redeploys the site.

## Add a portfolio piece
1. Upload a `.jpg` to `images/` (lowercase, no spaces).
2. In `index.html`, find `const works=` and add `["Creative","Title","file-name-without-jpg"]` inside the list, with a comma before it.
