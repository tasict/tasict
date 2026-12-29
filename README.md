# ctsite.cc

Apps for Mac, Windows, Linux, iPhone and Apple Watch; free, open-source Homebridge plugins and ESP32 bridges that bring the devices you already own into Apple Home; firmware for Zigbee gateways; and tools for QNAP NAS and Gmail. All products: **[www.ctsite.cc](https://www.ctsite.cc/)**

| Product | What it does |
| --- | --- |
| [Turnout](https://turnout.ctsite.cc/) | A VPN client for macOS and Windows that connects to WireGuard servers the way wg-quick does |
| [InputWeave](https://inputweave.ctsite.cc/) | One keyboard and mouse, clipboard and file drops shared between Mac, Windows and Linux computers on your local network; free and open source |
| [Peaberry](https://peaberry.ctsite.cc/) | A macOS menu bar app that lets AI agents keep the Mac awake while they work |
| [Wata](https://wata.ctsite.cc/) | Water reminders for iPhone and Apple Watch that log a glass when you hold your iPhone to your bottle |
| [homebridge-roborock-vacuum](https://github.com/tasict/homebridge-roborock-vacuum) | Roborock robot vacuums in Apple Home over HomeKit or Matter, with local control |
| [homebridge-daikin-local-platform](https://github.com/tasict/homebridge-daikin-local-platform) | Daikin air conditioners in Apple Home over HomeKit or Matter, local network only |
| [homebridge-jci-hitachi-platform](https://github.com/tasict/homebridge-jci-hitachi-platform) | Hitachi air conditioners from AirCloud Home (Hitachi Taiwan) in Apple Home |
| [homebridge-panasonic-smart-app](https://github.com/tasict/homebridge-panasonic-smart-app) | Appliances from Panasonic Smart App (Taiwan) in Apple Home |
| [homebridge-mqttthing-ex](https://github.com/tasict/homebridge-mqttthing-ex) | MQTT topics as HomeKit accessories; the maintained successor to homebridge-mqttthing |
| [DownloadCenter](https://github.com/tasict/DownloadCenter) | Download manager for QNAP NAS |
| [pigeon-post-for-gmail](https://github.com/tasict/pigeon-post-for-gmail) | Gmail unread counts and notifications in Chrome |

## In organizations

These projects live in GitHub organizations, so they don't show in this account's repository list.

| Repository | What it does |
| --- | --- |
| [ctsite/KazeBridge32](https://github.com/ctsite/KazeBridge32) | [KazeBridge32](https://kazebridge32.ctsite.cc/): firmware for an ESP32 board that adds HomeKit or Matter to the Wi-Fi air conditioners you already own, without modifying them and without a Homebridge server; open source |
| [ctsite/LampSmartBridge32](https://github.com/ctsite/LampSmartBridge32) | [LampSmartBridge32](https://ctsite.github.io/LampSmartBridge32/): firmware for an ESP32 board that puts a Bluetooth ceiling light, which only its phone app could control, on your home network with MQTT, Home Assistant and HomeKit, without modifying the lamp; open source |
| [ctsite/NamiBridge32](https://github.com/ctsite/NamiBridge32) | [NamiBridge32](https://namibridge32.ctsite.cc/): firmware that turns a Sonoff Zigbee Bridge Pro or another ESP32 Zigbee gateway into a bridge that runs by itself, with a web page, triggers and MQTT on the bridge and no server beside it; open source |
| [ctsite/ZigRouter](https://github.com/ctsite/ZigRouter) | [ZigRouter](https://zigrouter.ctsite.cc/): firmware that turns a Sonoff ZBBridge (ESP8266) into a Zigbee router, which extends the Zigbee network you already have and shows on its own web page how it is connected; open source |
| [ctsite/icloud-vault](https://github.com/ctsite/icloud-vault) | [Vault for iCloud](https://icloud-vault.ctsite.cc/): backs up iCloud Photos and iCloud Drive from several Apple IDs to your own storage, and serves them as a private web album; open source |
| [ctsite/icloud-vault-qnap](https://github.com/ctsite/icloud-vault-qnap) | The QNAP app that installs and manages Vault for iCloud on QTS through Container Station |
| [homebridge/qnap-homebridge-manager](https://github.com/homebridge/qnap-homebridge-manager) | Several Homebridges on one QNAP NAS, each in its own Docker container with its own address on your network |

## This repository

This repository is also the source of [www.ctsite.cc](https://www.ctsite.cc/), served by GitHub Pages from the root of the `master` branch. There is no build step.

| File | Purpose |
| --- | --- |
| `index.html` | The page |
| `site.css` | Styles; color tokens in `:root`, dark mode under `prefers-color-scheme: dark` |
| `site.js` | The floor plan: pointing at or scrolling to a product lights its room. The filters: picking a feature narrows the Homebridge plugins and highlights those devices on the plan. The app cards: launch state, price, "New" badge and line, and the directory's status lines, from the products' own published data |
| `404.html` | Page for unknown addresses |
| `about.html` | Who makes the products, what they are for, the blog article for each, and how to get help |
| `privacy.html` | Privacy policy, with the disclosures AdSense requires |
| `apple-touch-icon.png` | The 180 px icon iOS uses for a bookmark on the Home Screen, drawn from `favicon.svg` without its rounded corners |
| `og.png` | The picture link previews show for the home page (1200×630) |
| `icons/` | Product icons, copied from each product's site |
| `fonts/archivo-latin.woff2` | Archivo variable font (Latin), self-hosted |
| `CNAME` | Custom domain for GitHub Pages |
| `ads.txt` | Authorizes the site's AdSense account to sell ads on ctsite.cc |
| `robots.txt` | Allows crawling and names the sitemap |
| `sitemap.xml` | The pages for search engines, with the date each last changed |

### How the home page is organized

The page opens with a directory of five categories by where the software runs, each a tile linking to its section: Mac, Windows & Linux (`#desktop`), iPhone & Apple Watch (`#iphone`), Homebridge (`#smart-home`, the plugins only), ESP32 & Zigbee (`#esp32`, KazeBridge32, LampSmartBridge32, NamiBridge32 and ZigRouter) and NAS & Chrome (`#tools`). The Homebridge plugins, the firmware and the tools sit beside the floor plan, where each is a device in the home; the feature filters apply to the plugins only.

The app cards carry their state as data, so a launch or a price change needs no edit:

- `data-status` is `soon` or `live`. A `soon` card with `data-store` (`mac` or `ios`), `data-bundle-id` and `data-store-label` is looked up in Apple's lookup service (US store); once the store has the app, `site.js` adds the store link and price and switches the card to `live`.
- `data-released` (YYYY-MM-DD) and `data-new-line`: a `live` app released within `data-new-days` (on `<main>`, 60) days gets a "New" badge, and the newest one is named, linked to `data-site`, above the heading. A card marked `live` in the markup without `data-released` shows no "New": to end an app's "New" early, take `data-released`, `data-new-line` and `data-site` off its card.
- `data-pricing` points at a price file on the product's site (Turnout's `pricing.json`). Its price replaces the text in `[data-price]`, and a sale that hasn't ended shows in `.sale`.
- The directory's status lines for `#desktop` and `#iphone` are counted from those cards. The text in the markup is what visitors without JavaScript see, so update it, and the cards' static state, when convenient after a launch.

Any new origin that `site.js` reads from must be added to `connect-src` in the CSP of `index.html` and described in `privacy.html`. While no card waits for the App Store, `itunes.apple.com` is in neither: before marking a card `soon` with `data-store`, add it back to both.

### Adding a product

1. Put the product icon in `icons/` as `.svg` or `.png`, named in lowercase letters, digits and `-`. Copy it from the product's own site instead of linking to it. An icon drawn as a full square (as App Store icons are) gets `class="icon-square"`, which rounds it.
2. In `site.css`, add the brand color to the product colors (one for light, one for dark) and a line `.c-<name> { --c: var(--<name>); }`.
3. In `index.html`, copy a `<li class="project">` into the section for where it runs and change the `id`, the `c-` class, the icon, name, description, facts and links. For an app, set the data attributes above. Add its icon to that category's tile in the directory, and update the tile's line and the counts in its status line.
4. For a Homebridge plugin, set `data-tags` on that `<li>` to the features it has, separated by spaces: `matter` (works with Matter), `local` (controls the device over the home network), `verified` (Verified by Homebridge, or Certified by Homebridge, the program that replaced it; the label beside the name says which), `taiwan` (for appliances sold in Taiwan). Leave it out if none apply. A new feature needs its own `<button class="chip">` in `.filters`; the counts on the chips are filled in by `site.js`.
5. To show a plugin or tool on the floor plan, add an `<a class="dev">` to `<g class="devices">`: `href` points to the `id` from step 3, `data-project` is the same `id`, `data-room` is the room (bedroom, study, balcony, kitchen, living, dining, entry) and `data-where` describes the device. Draw it with `class="shape"` outlines and `class="detail"` lines, and optionally a `<g class="fx">` that appears while the device is lit; its animation goes in `site.css`, and its power-on delay in the `nth-child` list there.
6. Add a line for it to `about.html`, and update the `lastmod` dates in `sitemap.xml`.
7. If it has a site of its own, add it to the “More from ctsite.cc” block at the foot of every other product site, and give that site the same block.
