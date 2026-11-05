<!-- Generated from README.md by .github/wiki/build.mjs. Edit that file, not the wiki. -->

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/.github/assets/thingport-ascii-dark.gif">
  <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/.github/assets/thingport-ascii-light.gif" alt="Thingport" width="320">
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
  <a href="https://github.com/TautvydasDerzinskas/Thingport/actions/workflows/regression.yml"><img src="https://github.com/TautvydasDerzinskas/Thingport/actions/workflows/regression.yml/badge.svg" alt="Regression pack"></a>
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

Have in mind that these screenshots follow your GitHub theme (matches it). Thingport has a light and a dark theme, or follows your system's.

<table>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/01_dashboard.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/01_dashboard.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/01_dashboard.png" width="100%" alt="Dashboard"></picture></a><br><sub><b>Dashboard</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/02_dashboard_customize.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/02_dashboard_customize.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/02_dashboard_customize.png" width="100%" alt="Dashboard in edit mode, Customize dashboard dialog on Panels"></picture></a><br><sub><b>Customize Dashboard</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/03_dashboard_configuration.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/03_dashboard_configuration.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/03_dashboard_configuration.png" width="100%" alt="Configuration dialog, Providers section"></picture></a><br><sub><b>Configuration — Providers</b></sub></td>
  </tr>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/04_models.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/04_models.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/04_models.png" width="100%" alt="Models"></picture></a><br><sub><b>Models</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/05_models_download.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/05_models_download.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/05_models_download.png" width="100%" alt="Three selected models and the download dialog"></picture></a><br><sub><b>Download Models</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/06_model_details.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/06_model_details.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/06_model_details.png" width="100%" alt="Model details"></picture></a><br><sub><b>Model Details</b></sub></td>
  </tr>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/07_model_3d_preview.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/07_model_3d_preview.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/07_model_3d_preview.png" width="100%" alt="3D preview of a model's plates"></picture></a><br><sub><b>3D Preview</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/08_model_print_quality.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/08_model_print_quality.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/08_model_print_quality.png" width="100%" alt="Print quality dialog listing a model's problems"></picture></a><br><sub><b>Print Quality Checks</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/09_collections.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/09_collections.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/09_collections.png" width="100%" alt="Collections"></picture></a><br><sub><b>Collections</b></sub></td>
  </tr>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/10_collections_merge.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/10_collections_merge.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/10_collections_merge.png" width="100%" alt="Merge dialog for three selected collections"></picture></a><br><sub><b>Merge Collections</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/11_tags.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/11_tags.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/11_tags.png" width="100%" alt="Tags"></picture></a><br><sub><b>Tags</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/12_tags_select.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/12_tags_select.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/12_tags_select.png" width="100%" alt="Tags in selection mode"></picture></a><br><sub><b>Select Tags</b></sub></td>
  </tr>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/13_downloads.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/13_downloads.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/13_downloads.png" width="100%" alt="Downloads"></picture></a><br><sub><b>Downloads</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/14_profile.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/14_profile.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/14_profile.png" width="100%" alt="Profile with activity heatmap"></picture></a><br><sub><b>Profile &amp; Activity</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/15_profile_configuration.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/15_profile_configuration.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/15_profile_configuration.png" width="100%" alt="Configuration dialog, Appearance section"></picture></a><br><sub><b>Configuration</b></sub></td>
  </tr>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/16_admin_overview.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/16_admin_overview.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/16_admin_overview.png" width="100%" alt="Administration overview with System Health"></picture></a><br><sub><b>Administration</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/17_admin_providers.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/17_admin_providers.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/17_admin_providers.png" width="100%" alt="Administration, Providers page with on/off switches"></picture></a><br><sub><b>Administration — Providers</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/18_admin_storage.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/18_admin_storage.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/18_admin_storage.png" width="100%" alt="Administration, Storage page"></picture></a><br><sub><b>Administration — Storage</b></sub></td>
  </tr>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/19_admin_dashboard.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/19_admin_dashboard.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/19_admin_dashboard.png" width="100%" alt="Administration, Dashboard page with custom widget switches"></picture></a><br><sub><b>Administration — Dashboard</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/20_admin_ai.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/20_admin_ai.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/20_admin_ai.png" width="100%" alt="Administration, AI page with models and features"></picture></a><br><sub><b>Administration — AI</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/dark/21_admin_captcha_search.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/21_admin_captcha_search.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/21_admin_captcha_search.png" width="100%" alt="Search opened over the Captcha administration page"></picture></a><br><sub><b>Search</b> — in the other theme</sub></td>
  </tr>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/31_tools.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/31_tools.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/31_tools.png" width="100%" alt="Tools page, with the tools on shelves by what they do"></picture></a><br><sub><b>Tools</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/32_tool_window.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/32_tool_window.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/32_tool_window.png" width="100%" alt="The QR code generator tool open in its window"></picture></a><br><sub><b>Tools — QR Code Generator</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/frontend/src/assets/screenshots/light/35_model_customize.png" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/dark/35_model_customize.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/light/35_model_customize.png" width="100%" alt="Customizer with a model's OpenSCAD parameters and the model it generated"></picture></a><br><sub><b>Customize a Model</b></sub></td>
  </tr>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/extension/docs/screenshots/collection-printables.jpg" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/collection-printables-dark.jpg"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/collection-printables.jpg" width="100%" alt="Thingport Grab importing a Printables collection"></picture></a><br><sub><b>Thingport Grab — Collections</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/extension/docs/screenshots/panel-printables.jpg" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/panel-printables-dark.jpg"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/panel-printables.jpg" width="100%" alt="Thingport Grab on Printables"></picture></a><br><sub><b>Thingport Grab — Printables</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/extension/docs/screenshots/panel-thingiverse.jpg" target="_blank"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/panel-thingiverse.jpg" width="100%" alt="Thingport Grab on Thingiverse"></a><br><sub><b>Thingport Grab — Thingiverse</b></sub></td>
  </tr>
  <tr>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/extension/docs/screenshots/panel-makerworld.jpg" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/panel-makerworld-dark.jpg"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/panel-makerworld.jpg" width="100%" alt="Thingport Grab on MakerWorld"></picture></a><br><sub><b>Thingport Grab — MakerWorld</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/extension/docs/screenshots/collection-makerworld.jpg" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/collection-makerworld-dark.jpg"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/collection-makerworld.jpg" width="100%" alt="Thingport Grab syncing a MakerWorld collection"></picture></a><br><sub><b>Thingport Grab — Sync a Collection</b></sub></td>
    <td width="33%"><a href="https://github.com/TautvydasDerzinskas/Thingport/blob/main/extension/docs/screenshots/panel-crealitycloud.jpg" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/panel-crealitycloud-dark.jpg"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/panel-crealitycloud.jpg" width="100%" alt="Thingport Grab on Creality Cloud"></picture></a><br><sub><b>Thingport Grab — Creality Cloud</b></sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/popup-setup-dark.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/popup-setup.png" width="260" alt="Thingport Grab popup before an instance is added, with Pair with Thingport"></picture><br><sub><b>Thingport Grab — Setup</b></sub></td>
    <td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/popup-connected-dark.png"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/extension/docs/screenshots/popup-connected.png" width="260" alt="Thingport Grab popup connected to an instance, with the sites it runs on"></picture><br><sub><b>Thingport Grab — Connected</b></sub></td>
  </tr>
</table>

## Installation

See **[Installation](Installation)** for Docker Compose, and the sidebar for Unraid, TrueNAS SCALE and CasaOS.

## Features

- **[Import from 18 sites](Import-from-MakerWorld,-Printables,-Thingiverse-and-more)** — MakerWorld, Printables, Thingiverse, MyMiniFactory, Snapmaker Space, MakerOnline, Creality Cloud, NexPrint, Thangs, Cults3D, eufyMake, Pinshape, OwlCAD, Toymakr3D, Makerables, CGTrader, GrabCAD and Meshy
- **[Your own import queue, in one line that survives a restart](Import-from-MakerWorld,-Printables,-Thingiverse-and-more#the-import-queue)**
- **[Import bookmarklet](Import-with-a-bookmarklet)**
- **[Synced collections](Synced-collections)**
- **[Bring your existing library](Bring-your-existing-model-library)**
- **[Consume folder](Import-a-library-with-the-consume-folder)**
- **[3D previews](3D-previews)**
- **[Multicolour models in their own colours](3D-previews)**
- **[Print quality checks](Print-quality-checks)**
- **[Studio: design parts with an AI, or by hand](Studio)**
- **[AI categorization and descriptions, on a local model or Claude](AI-categorization-and-descriptions)**
- **[Organize, search and bulk-edit](Organize-and-search)**
- **[Dashboard](Dashboard)**
- **[Profile and activity](Profile-and-activity)**
- **[Author pages](Author-pages)**
- **[Open in your slicer](Open-in-your-slicer)**
- **[Normalized MakerWorld 3MFs](Normalized-MakerWorld-3MFs)**
- **[Everything to print it](Everything-to-print-it)**
- **[Customize models that came with their OpenSCAD script](Everything-to-print-it#models-you-can-generate-again)**
- **[Download as ZIP](Download-as-ZIP)**
- **[Plain files on your disk](Plain-files-on-your-disk)**
- **[Repair models whose files are gone](Plain-files-on-your-disk#when-the-files-are-gone)**
- **[Multi-user](Multi-user)**
- **[Share collections and chat with your household](Multi-user#sharing-with-each-other)**
- **[Single sign-on](Single-sign-on-(OIDC))**
- **[Administration](Administration)**
- **[System Health](System-Health)**
- **[API token](Connect-other-apps-with-an-API-token)**
- **[Connect an AI assistant (MCP)](Connect-an-AI-assistant-with-MCP)**
- **[Custom dashboard widgets](Custom-dashboard-widgets)**
- **[Tools: planners, generators, calculators and a 3MF normalizer](Tools)**
- **[Make your own tools, or have an AI write them](Tools#have-an-ai-write-one)**
- **[Light and dark themes, accent colours, in English, Spanish, French and Lithuanian](Themes,-colours-and-languages)**
- **[Self-hosted](#installation)**

## Companion Apps

Thingport ships two small companion apps, each downloadable from the in-app **Downloads** page or GitHub Releases:

- **[Thingport Bridge](Thingport-Bridge)** — a lightweight desktop helper that makes "Open in {Slicer}" work for slicers (Bambu Studio, PrusaSlicer, Cura, Anycubic Slicer Next) whose own URL-protocol handlers won't accept a link from a self-hosted domain.
- **[Thingport Grab](Thingport-Grab-browser-extension)** — a browser extension for Chrome, Edge and Firefox that imports models from all 18 sites straight from their own pages, without leaving the site (see the screenshots above), and hands Thingport your sign-in on the sites that need one as you use them. **Pair with Thingport** connects it to your instance: Thingport opens in a tab to approve the browser, and no password is saved in the extension. Even without a Thingport instance, it adds a "Download normalized" button to MakerWorld model pages that converts Bambu Studio projects into 3MFs other slicers open with their colours and settings. Get it from the [Chrome Web Store](https://chromewebstore.google.com/detail/nmblahmglpbplmfcggghdgohohlaeiee), [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/thingport-grab/) or [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/kahfidpmojfocohinlmglnfoaimocbol).

## Provider Setup

MakerWorld needs each user's session cookie, Printables works with no setup, and Thingiverse needs an App Token an admin sets once for the whole instance. Most of the others need a sign-in or key of their own, usually handed over by [Thingport Grab](Thingport-Grab-browser-extension); OwlCAD needs none at all, and eufyMake, MakerOnline and Makerables only for your likes or saved projects. MakerOnline's files come only through Grab, and so do OwlCAD's CAD projects. Printables, Thingiverse and MyMiniFactory work best with FlareSolverr, and CGTrader needs Grab or FlareSolverr to get its downloads past AWS's bot check. Connect them under **Configuration → Providers** (from the user menu): right-click a provider to connect it, or choose **About** for what it needs. All 18 are on by default; admins can turn any of them off for the whole instance under **Administration → Providers**. See **[docs/PROVIDER_SETUP.md](Providers)** for a comparison of them all, and a setup page for each.

## Contributing

Bug reports and pull requests are welcome. See [CONTRIBUTING.md](Contributing-to-Thingport) for the branch,
commit and pull request workflow, and [docs/DEVELOPMENT.md](Development-setup) for how to run
Thingport locally with hot reload. Adding a model site is in
[docs/PROVIDER_DEVELOPMENT.md](https://github.com/TautvydasDerzinskas/Thingport/blob/main/docs/PROVIDER_DEVELOPMENT.md), and writing a tool for the Tools page in
[docs/TOOL_DEVELOPMENT.md](Tool-development).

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
    <td align="center" width="140">
      <a href="https://github.com/kreativmonkey"><img src="https://avatars.githubusercontent.com/u/8607439?v=4&s=160" width="80" height="80" alt="Sebastian"></a><br>
      <sub><b>kreativmonkey</b></sub><br>
      <a href="https://github.com/kreativmonkey"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/icons/github.svg" width="16" height="16" alt="GitHub"></a>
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
