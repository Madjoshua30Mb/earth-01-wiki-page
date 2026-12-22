# Earth-01 Wiki

A personal encyclopedia for the original Earth-01 universe.

## Website

Once GitHub Pages is enabled, the site will be available at:

https://madjoshua30mb.github.io/earth-01-wiki-page/

## One-time GitHub Pages setup

1. Open the repository's **Settings**.
2. Select **Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. The workflow in `.github/workflows/pages.yml` will build and publish the static site after a push to `main`.
5. Wait for the first deployment to finish, then open the website link above.

The website is public. Anyone can visit the published site.

## Important: how your wiki data is saved

The current app stores entries and uploaded images in this browser's IndexedDB database.

- Entries remain in this browser on this device.
- They do not automatically upload to GitHub or sync to other devices.
- Clearing browser site data can erase the local archive.
- Browser storage is limited by the browser and available device storage; it is not unlimited.
- The app asks the browser for persistent storage where supported, but backups are still essential.

## Back up your encyclopedia

Use **Export backup** in the wiki to download a JSON backup. Keep copies outside the browser, such as on your computer and a cloud drive. Use **Import backup** to restore or merge entries later.

Export backups regularly, especially after adding important characters, images, and lore pages.

## Current features

- Categories for characters, teams, powers, locations, organizations, history, stories, universe lore, species, artifacts, and more
- Create, edit, search, sort, and delete wiki entries
- Detailed article fields for biographies, classifications, affiliations, abilities, and lore
- Image uploads and image URLs
- JSON export and import
- Local browser archive using IndexedDB

Repository: https://github.com/Madjoshua30Mb/earth-01-wiki-page
