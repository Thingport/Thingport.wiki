<!-- Generated from docs/PROVIDER_SETUP.md by .github/wiki/build.mjs. Edit that file, not the wiki. -->

# Providers

Thingport imports from the model sites below. **MakerWorld**, **Printables** and **Thingiverse** are the main ones and
have been supported the longest; the rest came later. Each has a page of its own with what it imports, what it needs and
how to connect it:

<!-- providers:list -->
<!-- Written by scripts/sync-providers.mjs from providers/: change it there. -->

- <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/makerworld.svg" alt="" width="18" height="18" align="absmiddle"> [MakerWorld](MakerWorld) -- your own session cookie; Thingport Grab connects it for you.
- <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/printables.svg" alt="" width="18" height="18" align="absmiddle"> [Printables](Printables) -- works out of the box.
- <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/thingiverse.svg" alt="" width="18" height="18" align="absmiddle"> [Thingiverse](Thingiverse) -- one App Token, set by an admin.
- <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/myminifactory.svg" alt="" width="18" height="18" align="absmiddle"> [MyMiniFactory](MyMiniFactory) -- one API key, set by an admin; your own sign-in for paid models.
- <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/snapmaker-space.svg" alt="" width="18" height="18" align="absmiddle"> [Snapmaker Space](Snapmaker-Space) -- your own sign-in, which only Thingport Grab keeps alive.
- <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/makeronline.svg" alt="" width="18" height="18" align="absmiddle"> [MakerOnline](MakerOnline) -- its files come only through Thingport Grab.
- <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/creality-cloud.svg" alt="" width="18" height="18" align="absmiddle"> [Creality Cloud](Creality-Cloud) -- your own sign-in, for a week at a time.
- <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/nexprint.svg" alt="" width="18" height="18" align="absmiddle"> [NexPrint](NexPrint) -- your own sign-in, renewed as you use the site.
- <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/thangs.svg" alt="" width="18" height="18" align="absmiddle"> [Thangs](Thangs) -- your own sign-in, which Thingport renews for about a year.
- <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/cults3d.svg" alt="" width="18" height="18" align="absmiddle"> [Cults3D](Cults3D) -- your own API key, and your browser's sign-in for files.
- <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/eufymake.svg" alt="" width="18" height="18" align="absmiddle"> [eufyMake](eufyMake) -- no sign-in to import; yours adds your likes.
- <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/pinshape.svg" alt="" width="18" height="18" align="absmiddle"> [Pinshape](Pinshape) -- your own sign-in, for the files; collections and likes read without it.

<!-- /providers:list -->

Inside Thingport, **About** in a provider's menu under **Configuration → Providers**, or a click on a model's provider
badge, shows the same in short.

## At a glance

<!-- providers:table -->
<!-- Written by scripts/sync-providers.mjs from providers/: change it there. -->

| Provider                                                                                                                                         | Sign-in                         | Thingport Grab | FlareSolverr | Collections | Likes | Sync | Print profiles |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------- | -------------- | ------------ | ----------- | ----- | ---- | -------------- |
| <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/makerworld.svg" alt="" width="18" height="18" align="absmiddle"> [MakerWorld](MakerWorld)                | Your cookie                     | Recommended    | Optional     | ✓           |       | ✓    | ✓              |
| <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/printables.svg" alt="" width="18" height="18" align="absmiddle"> [Printables](Printables)                | None                            | Optional¹      | Recommended  | ✓           | ✓¹    | ✓    |                |
| <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/thingiverse.svg" alt="" width="18" height="18" align="absmiddle"> [Thingiverse](Thingiverse)             | Admin's App Token               | Optional       | Recommended  | ✓           | ✓     | ✓    |                |
| <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/myminifactory.svg" alt="" width="18" height="18" align="absmiddle"> [MyMiniFactory](MyMiniFactory)       | Admin's API key, yours for paid | Optional       | Recommended  | ✓           |       | ✓    |                |
| <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/snapmaker-space.svg" alt="" width="18" height="18" align="absmiddle"> [Snapmaker Space](Snapmaker-Space) | Yours, for a day                | Recommended²   |              | Bookmarks   | ✓     | ✓    | ✓              |
| <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/makeronline.svg" alt="" width="18" height="18" align="absmiddle"> [MakerOnline](MakerOnline)             | Yours, for likes only           | **Required**   |              | ✓           | ✓     | ✓    | ✓              |
| <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/creality-cloud.svg" alt="" width="18" height="18" align="absmiddle"> [Creality Cloud](Creality-Cloud)    | Yours, for a week               | Recommended    |              | ✓           | ✓     | ✓    | ✓              |
| <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/nexprint.svg" alt="" width="18" height="18" align="absmiddle"> [NexPrint](NexPrint)                      | Yours                           | Recommended    |              | ✓           |       | ✓    | ✓              |
| <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/thangs.svg" alt="" width="18" height="18" align="absmiddle"> [Thangs](Thangs)                            | Yours, renewed for a year       | Recommended    | Optional     | ✓           | ✓     | ✓    |                |
| <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/cults3d.svg" alt="" width="18" height="18" align="absmiddle"> [Cults3D](Cults3D)                         | Your API key + browser sign-in  | Recommended³   |              | Printlists  | ✓     | ✓    |                |
| <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/eufymake.svg" alt="" width="18" height="18" align="absmiddle"> [eufyMake](eufyMake)                      | Yours, for likes only           | Recommended    |              |             | ✓     | ✓    |                |
| <img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/providers/pinshape.svg" alt="" width="18" height="18" align="absmiddle"> [Pinshape](Pinshape)                      | Yours, for the files            | Recommended    |              | ✓           | ✓     | ✓    |                |

1. Your private Printables collections and your likes are read by Grab, while you're on Printables.
2. Snapmaker's sign-in lasts a day and only Grab renews it; without Grab you paste a new one every day.
3. Cults3D's files need your browser's Cloudflare clearance, and Thingport on the same IP address as that browser.

<!-- /providers:table -->

**Sign-in** is what Thingport needs before it can import; "yours" means each user connects their own account.

## Dependencies

### Thingport Grab

[Thingport Grab](Thingport-Grab-browser-extension) is Thingport's browser extension for Chrome, Edge and Firefox. Besides
importing straight from a model's page, it hands your browser's sign-in to Thingport, so the sites that need one connect
by just being visited, and stay connected. On MakerOnline it does the downloading itself, so there it's required.
Sites after MakerWorld, Printables and Thingiverse need one click first: **Enable** next to the site in Grab's popup.
Install it from the **Downloads** page.

### FlareSolverr

Printables, Thingiverse and MyMiniFactory sit behind Cloudflare, which now and then challenges a server instead of
answering it. [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) gets past those challenges with a real
browser. It's part of the standard Docker Compose stack; its address is set under **Administration → Connections →
FlareSolverr**, and [System Health](System-Health) checks it. Without it, imports and syncs from those sites
fail whenever Cloudflare steps in. MakerWorld and Thangs use it only as a fallback, and it can't help with Cults3D.

## Connecting a provider

Connect them under **Configuration → Providers**: open the user menu (your avatar, top right) and choose
**Configuration**, or click one of the provider chips at the bottom of that menu. Right-click a provider to connect or
disconnect it, or double-click one that isn't connected yet. A green tick means it's connected. A provider your admin
has [turned off](#turning-a-provider-off) isn't listed.

![Configuration, Providers section with MakerWorld, Thingiverse, Printables and MyMiniFactory connected](https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/frontend/src/assets/screenshots/11_configuration_providers.png)

## Turning a provider off

Admins choose which providers this Thingport imports from, under **Administration → Providers**. All are on by
default. Turn one off and nothing new comes from it for anyone: links to it, Thingport Grab and the import queue are
refused, its synced collections pause, and background jobs skip it. It also disappears from everyone's
**Configuration → Providers**. Models already imported from it stay as they are, and turning it back on picks up where
it left off. The Thingiverse App Token and the MyMiniFactory API key are set on the same page.
