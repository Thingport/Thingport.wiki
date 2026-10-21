<!-- Generated from README.md by .github/wiki/build.mjs. Edit that file, not the wiki. -->

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="frontend/src/assets/logos/thingport-lockup-compact-on-dark.svg">
  <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/logos/thingport-lockup-compact-color.svg" alt="Thingport" width="320">
</picture>

<h3>Your personal 3D model library.</h3>

<p>
Collect, organize, preview, and manage your 3D printing models<br>
from the places where you discover them.
</p>

<p>
  <a href="https://thingport.net/"><b>Website</b></a> ·
  <a href="https://thingport.net/docs/">Docs</a> ·
  <a href="https://thingport.net/features/">Features</a> ·
  <a href="https://thingport.net/blog/">Blog</a>
</p>

<p>
  <a href="https://thingport.net/"><img src="https://github.com/TautvydasDerzinskas/Thingport/actions/workflows/web-pages.yml/badge.svg" alt="Website build"></a>
  <img src="https://github.com/TautvydasDerzinskas/Thingport/actions/workflows/frontend-image.yml/badge.svg" alt="Frontend">
  <img src="https://github.com/TautvydasDerzinskas/Thingport/actions/workflows/backend-image.yml/badge.svg" alt="Backend">
  <img src="https://github.com/TautvydasDerzinskas/Thingport/actions/workflows/bridge-release.yml/badge.svg" alt="Slicer Bridge">
  <img src="https://github.com/TautvydasDerzinskas/Thingport/actions/workflows/extension-release.yml/badge.svg" alt="Thingport Grab">
</p>

</div>

## About

To put it simply, if you're into 3D printing, you probably look for models across multiple platforms, with **MakerWorld, Printables, Thingiverse, and MyMiniFactory** being some of the most popular ones. And, if you're anything like me, you've probably built up quite a collection of bookmarked models across these sites.

But there's a problem.

Sometimes, authors remove their models, and when you come back looking for something you bookmarked months ago, it's simply gone. Other times, authors update their models, and you discover that you actually preferred the older version.

And sometimes... the internet goes down. 🙃

Wouldn't it be nice to have your entire collection available locally, even when you're offline?

That's exactly what **Thingport** is here to solve.

**Thingport is a self-hosted 3D model library designed to make importing and syncing models between your own library and external providers as seamless as possible.**

You can sync collections from supported providers directly to your Thingport instance. And with collection syncing enabled, new models you bookmark on external sites can be automatically imported into your personal library.

No more worrying about losing access to your favourite models. Your library stays yours.

## Screenshots

<table>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/01_dashboard.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/01_dashboard.png" width="100%" alt="Dashboard"></a><br><sub><b>Dashboard</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/02_models.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/02_models.png" width="100%" alt="Models"></a><br><sub><b>Models</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/03_model_details.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/03_model_details.png" width="100%" alt="Model details"></a><br><sub><b>Model Details</b></sub></td>
  </tr>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/04_model_details_3d_preview.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/04_model_details_3d_preview.png" width="100%" alt="3D preview"></a><br><sub><b>3D Preview</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/05_collections.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/05_collections.png" width="100%" alt="Collections"></a><br><sub><b>Collections</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/12_collection_sync.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/12_collection_sync.png" width="100%" alt="A synced collection's sync configuration"></a><br><sub><b>Synced Collection</b></sub></td>
  </tr>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/06_tags.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/06_tags.png" width="100%" alt="Tags"></a><br><sub><b>Tags</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/07_downloads.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/07_downloads.png" width="100%" alt="Downloads"></a><br><sub><b>Downloads</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/08_my_models.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/08_my_models.png" width="100%" alt="My models"></a><br><sub><b>My Models</b></sub></td>
  </tr>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/09_dark_theme.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/09_dark_theme.png" width="100%" alt="Dark theme"></a><br><sub><b>Dark Theme</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/10_profile.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/10_profile.png" width="100%" alt="Profile with activity heatmap"></a><br><sub><b>Profile &amp; Activity</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/11_configuration_providers.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/11_configuration_providers.png" width="100%" alt="Configuration, Providers section"></a><br><sub><b>Configuration — Providers</b></sub></td>
  </tr>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/22_ai_suggestions.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/22_ai_suggestions.png" width="100%" alt="AI category suggestions to accept or reject"></a><br><sub><b>AI Categorization</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/23_ai_description_compare.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/23_ai_description_compare.png" width="100%" alt="An AI-improved description next to the original"></a><br><sub><b>Improved Descriptions</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/25_sign_in_sso.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/25_sign_in_sso.png" width="100%" alt="Sign-in page with a single sign-on button"></a><br><sub><b>Single Sign-On</b></sub></td>
  </tr>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/13_admin_overview.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/13_admin_overview.png" width="100%" alt="Administration overview with System Health"></a><br><sub><b>Administration</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/14_admin_providers.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/14_admin_providers.png" width="100%" alt="Administration, Providers page with on/off switches"></a><br><sub><b>Administration — Providers</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/17_admin_ai.png" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/17_admin_ai.png" width="100%" alt="Administration, AI page with models and features"></a><br><sub><b>Administration — AI</b></sub></td>
  </tr>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/extension/docs/screenshots/collection-printables.jpg" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/collection-printables.jpg" width="100%" alt="Thingport Grab importing a Printables collection"></a><br><sub><b>Thingport Grab — Collections</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/extension/docs/screenshots/panel-printables.jpg" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/panel-printables.jpg" width="100%" alt="Thingport Grab on Printables"></a><br><sub><b>Thingport Grab — Printables</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/extension/docs/screenshots/panel-thingiverse.jpg" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/panel-thingiverse.jpg" width="100%" alt="Thingport Grab on Thingiverse"></a><br><sub><b>Thingport Grab — Thingiverse</b></sub></td>
  </tr>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/extension/docs/screenshots/panel-makerworld.jpg" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/panel-makerworld.jpg" width="100%" alt="Thingport Grab on MakerWorld"></a><br><sub><b>Thingport Grab — MakerWorld</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/extension/docs/screenshots/collection-makerworld.jpg" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/collection-makerworld.jpg" width="100%" alt="Thingport Grab syncing a MakerWorld collection"></a><br><sub><b>Thingport Grab — Sync a Collection</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/extension/docs/screenshots/panel-myminifactory.jpg" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/panel-myminifactory.jpg" width="100%" alt="Thingport Grab on MyMiniFactory"></a><br><sub><b>Thingport Grab — MyMiniFactory</b></sub></td>
  </tr>
</table>

## Installation

See **[Installation](Installation)** for Docker Compose, and the sidebar for Unraid, TrueNAS SCALE and CasaOS.

## Features

- **[Import from MakerWorld, Printables, Thingiverse, MyMiniFactory, Snapmaker Space, MakerOnline, Creality Cloud, NexPrint, Thangs and Cults3D](Import-from-MakerWorld,-Printables,-Thingiverse-and-MyMiniFactory)**
- **[Import bookmarklet](Import-with-a-bookmarklet)**
- **[Synced collections](Synced-collections)**
- **[Bring your existing library](Bring-your-existing-model-library)**
- **[Consume folder](Import-a-library-with-the-consume-folder)**
- **[3D previews](3D-previews)**
- **[AI categorization and descriptions](AI-categorization-and-descriptions)**
- **[Organize and search](Organize-and-search)**
- **[Dashboard](Dashboard)**
- **[Profile and activity](Profile-and-activity)**
- **[Author pages](Author-pages)**
- **[Open in your slicer](Open-in-your-slicer)**
- **[Normalized MakerWorld 3MFs](Normalized-MakerWorld-3MFs)**
- **[Everything to print it](Everything-to-print-it)**
- **[Download as ZIP](Download-as-ZIP)**
- **[Plain files on your disk](Plain-files-on-your-disk)**
- **[Multi-user](Multi-user)**
- **[Single sign-on](Single-sign-on-(OIDC))**
- **[Administration](Administration)**
- **[System Health](System-Health)**
- **[API token](Connect-other-apps-with-an-API-token)**
- **[Connect an AI assistant (MCP)](https://github.com/TautvydasDerzinskas/Thingport/blob/main/docs/guides/mcp.md)**
- **[Light and dark themes, in English and Lithuanian](Themes-and-languages)**
- **[Self-hosted](#installation)**

## Companion Apps

Thingport ships two small companion tools, each downloadable from the in-app Download page or GitHub Releases:

- **[Thingport Bridge](Thingport-Bridge)** — a lightweight desktop helper that makes "Open in {Slicer}" work for slicers (Bambu Studio, PrusaSlicer, Cura, Anycubic Slicer Next) whose own URL-protocol handlers won't accept a link from a self-hosted domain.
- **[Thingport Grab](Thingport-Grab-browser-extension)** — a browser extension for Chrome, Edge and Firefox that imports MakerWorld, Printables, Thingiverse, MyMiniFactory, Snapmaker Space, MakerOnline, Creality Cloud, NexPrint, Thangs and Cults3D models straight from their own pages, without leaving the site (see the screenshots above). Even without a Thingport instance, it adds a "Download normalized" button to MakerWorld model pages that converts Bambu Studio projects into 3MFs other slicers open with their colours and settings. Get it from the [Chrome Web Store](https://chromewebstore.google.com/detail/nmblahmglpbplmfcggghdgohohlaeiee), [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/thingport-grab/) or [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/kahfidpmojfocohinlmglnfoaimocbol).

## Provider Setup

MakerWorld needs each user's session cookie, Printables works with no setup, and Thingiverse needs an App Token an admin sets once for the whole instance. The newer sites each need their own sign-in or key, mostly handed over by [Thingport Grab](Thingport-Grab-browser-extension); MakerOnline's files come only through Grab, and Printables, Thingiverse and MyMiniFactory work best with FlareSolverr. Connect them under **Configuration → Providers** (from the user menu): right-click a provider to connect it, or choose **About** for what it needs. Admins can turn any provider off for the whole instance under **Administration → Providers**. See **[docs/PROVIDER_SETUP.md](Providers)** for a comparison of all ten, and a setup page for each.

## Contributing

Bug reports and pull requests are welcome. See [CONTRIBUTING.md](Contributing-to-Thingport) for the branch,
commit and pull request workflow, and [docs/DEVELOPMENT.md](Development-setup) for how to run
Thingport locally with hot reload.

### Honourable contributors

<table>
  <tr>
    <td align="center" width="140">
      <a href="https://github.com/Ruivalim"><img src="https://avatars.githubusercontent.com/u/15039284?v=4&s=160" width="80" height="80" alt="Rui Valim"></a><br>
      <sub><b>Ruivalim</b></sub><br>
      <a href="https://github.com/Ruivalim"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/icons/github.svg" width="16" height="16" alt="GitHub"></a>&nbsp;
      <a href="https://ruivalim.com.br"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/icons/website.svg" width="16" height="16" alt="Website"></a>&nbsp;
      <a href="https://www.linkedin.com/in/rui-valim/"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/icons/linkedin.svg" width="16" height="16" alt="LinkedIn"></a>
    </td>
  </tr>
</table>

## Support

If Thingport is useful to you, consider supporting its development:

- [GitHub Sponsors](https://github.com/sponsors/TautvydasDerzinskas)
- [Buy Me a Coffee](https://buymeacoffee.com/TautvydasDerzinskas)

## License

Thingport is free software: you can redistribute it and/or modify it under the terms of the
[GNU Affero General Public License, version 3](https://github.com/TautvydasDerzinskas/Thingport/blob/main/LICENSE) (AGPL-3.0-only), as published by the Free
Software Foundation.
