# Changelog

## [1.0.18](https://github.com/zedensix/localassistant/compare/v1.0.17...v1.0.18) (2026-12-26)

## [1.0.17](https://github.com/zedensix/localassistant/compare/v1.0.16...v1.0.17) (2026-12-08)

### Bug Fixes

* **ci:** run the Go hooks on 1.27.4 to match go.mod (#21) ([339534d](https://github.com/zedensix/localassistant/commit/339534d1add033e35327fa4dba272ebfd1d1ab8c))

## [1.0.16](https://github.com/zedensix/localassistant/compare/v1.0.15...v1.0.16) (2026-11-27)

### Features

* **assistant:** know who is asking and list the household's accounts for notifications ([ba744ae](https://github.com/zedensix/localassistant/commit/ba744ae4548e2e98f72aaea5c6813cab513d22c2))

### Bug Fixes

* **bambu:** keep light and speed changes and stop commands hanging, energy totals in routine notifications ([781c3f3](https://github.com/zedensix/localassistant/commit/781c3f39694020fd2bc995b5055da001efd76d7d))

## [1.0.15](https://github.com/zedensix/localassistant/compare/v1.0.14...v1.0.15) (2026-11-27)

### Features

* **weather:** record two years of past temperatures from the Homes menu ([1684f9d](https://github.com/zedensix/localassistant/commit/1684f9d064d041efd2fa051517c7871d787fb014))

## [1.0.14](https://github.com/zedensix/localassistant/compare/v1.0.13...v1.0.14) (2026-11-27)

### Features

* **assistant:** stored conversations with search and thinking, daily weather beside energy ([70e005b](https://github.com/zedensix/localassistant/commit/70e005bf9a5a1ed9d45a3a00cbf1225050b23224))

## [1.0.13](https://github.com/zedensix/localassistant/compare/v1.0.12...v1.0.13) (2026-11-27)

### Features

* **assistant:** read energy history through a get_energy tool, in the app and over MCP ([05b88f2](https://github.com/zedensix/localassistant/commit/05b88f2fc9866e6f45de4937db1c973a18b8bb07))

## [1.0.12](https://github.com/zedensix/localassistant/compare/v1.0.11...v1.0.12) (2026-11-27)

### Bug Fixes

* **linky:** fetch daily use again instead of renewing a stale cache, add check now and token link ([509564f](https://github.com/zedensix/localassistant/commit/509564f74568f83ae2ed449c537ee26fd3c4e46b))

## [1.0.11](https://github.com/zedensix/localassistant/compare/v1.0.10...v1.0.11) (2026-11-16)

## [1.0.10](https://github.com/zedensix/localassistant/compare/v1.0.9...v1.0.10) (2026-11-13)

### Bug Fixes

* point the footer links at zedensix ([df73104](https://github.com/zedensix/localassistant/commit/df73104f9f3ea52c814fbf2fa8b9484a8eeefb77))

## [1.0.9](https://github.com/zedensix/localassistant/compare/v1.0.8...v1.0.9) (2026-11-12)

### Bug Fixes

* docs and refs (oro to zn6) ([5adfeb5](https://github.com/zedensix/localassistant/commit/5adfeb5b465a6dfc2e6f5bcd95451906848eb89d))

## [1.0.7](https://github.com/zedensix/localassistant/compare/v1.0.6...v1.0.7) (2026-11-09)

### Features

* **automations:** tell everyone why a routine step failed, and have Dreame refuse a start it can't clean with the reason ([551cb2e](https://github.com/zedensix/localassistant/commit/551cb2e5e54dca1b149b308556f79b140ef81dd3))

## [1.0.6](https://github.com/zedensix/localassistant/compare/v1.0.5...v1.0.6) (2026-11-06)

### Bug Fixes

* **logger:** keep colours off a TTY and log a warning's error as its message, not a stack dump ([8a8f14a](https://github.com/zedensix/localassistant/commit/8a8f14a73705754de27c47d007a8f140f9845396))

## [1.0.5](https://github.com/zedensix/localassistant/compare/v1.0.4...v1.0.5) (2026-11-06)

### Features

* **plugins:** let a plugin list a choice field's options with a choices hook, and show the device form only on devices added from it ([79f273c](https://github.com/zedensix/localassistant/commit/79f273c933bf6523c6ee61d0d386aa9c71872525))
* **plugins:** let a plugin list a choice field's options with a choices hook, and show the device form only on devices added from it ([131b06e](https://github.com/zedensix/localassistant/commit/131b06ef8137991c868813551b06a223a9554163))
* **plugins:** let a plugin list a choice field's options with a choices hook, and show the device form only on devices added from it ([b24610a](https://github.com/zedensix/localassistant/commit/b24610a1cdf0557c7bf5da76edaf5aa63264a39f))
* **integrations:** sidebar Integrations page with an add page, RTSP test and reveal, header bell, Renault and Google Cast plugins ([7c18a67](https://github.com/zedensix/localassistant/commit/7c18a6794c5cca62e402384562e0ab4f448f5fcb))
* **plugins:** alert admins when an integration is broken, with a button to fix it ([d329514](https://github.com/zedensix/localassistant/commit/d3295141790c9c948dfa4c3eaf0a2d82d5f7ebb2))
* **mobile:** device pages, full controls, adding devices and the APK updater (#10) ([f13a67d](https://github.com/zedensix/localassistant/commit/f13a67de2f8b534db6286e12a1121b7aa9e20139))

### Bug Fixes

* **ci:** green e2e on main, a phone add button on Devices, cover device-admin, and release direct pushes without a PR ([b361984](https://github.com/zedensix/localassistant/commit/b361984ba8a4e2baa9aba9f62462561a3e61d58d))
* **plugins:** recognise a Gitea or Forgejo that requires sign-in ([e989797](https://github.com/zedensix/localassistant/commit/e9897970c65035ec5b08d08d8015c4298afbe269))
* **renault:** read cars through the MyRenault account and say which data Renault refused ([09dc9b3](https://github.com/zedensix/localassistant/commit/09dc9b3970efe32ed74c630c618bf35eb4200eb7))

## [1.0.5](https://github.com/zedensix/localassistant/compare/v1.0.4...v1.0.5) (2026-11-03)

### Features

* **mobile:** device pages, full controls, adding devices and the APK updater (#10) ([f13a67d](https://github.com/zedensix/localassistant/commit/f13a67de2f8b534db6286e12a1121b7aa9e20139))

## [1.0.4](https://github.com/zedensix/localassistant/compare/v1.0.3...v1.0.4) (2026-11-03)

### Features

* **mobile:** cameras and scene editing in the app, pairing code tab (#8) ([b5fb086](https://github.com/zedensix/localassistant/commit/b5fb086593f0d872420a30359f86294d1699f9d7))

## [1.0.3](https://github.com/zedensix/localassistant/compare/v1.0.2...v1.0.3) (2026-11-02)

### Features

* **mobile:** show notifications on the phone, instant through UnifiedPush or checked in the background ([1035c0e](https://github.com/zedensix/localassistant/commit/1035c0e0144c7b9f96cbd2a082cded3937dbebb4))
* **api:** let the native app register a push endpoint ([f7bb76b](https://github.com/zedensix/localassistant/commit/f7bb76b3a538034f02510e35d09c69bb8cd7e145))

### Bug Fixes

* **dreame:** add CleanGenius routine and deep cleaning, stop settings snapping back ([99f89d9](https://github.com/zedensix/localassistant/commit/99f89d9dd9fcc30ac608cfb68f8f967bc6dc11a1))

### Documentation

* **mobile:** document phone notifications ([7faabcf](https://github.com/zedensix/localassistant/commit/7faabcfbf8f5a6329a5eec7ce93fc7977cf2e1f5))

## [1.0.2](https://github.com/zedensix/localassistant/compare/v1.0.1...v1.0.2) (2026-10-31)

### Features

* **mobile:** add the notifications inbox with an unread badge on Home ([1bded42](https://github.com/zedensix/localassistant/commit/1bded42eda70db2bab27a600183aac96c7660784))
* **api:** read, mark read and remove notifications from the native app ([3f00e6f](https://github.com/zedensix/localassistant/commit/3f00e6f7cf487f58a71a25b9bc667c9152ed23da))
* **notifications:** add the notifications page ([5228885](https://github.com/zedensix/localassistant/commit/5228885117aeed124d8ee5198cb5b609e96a6e09))
* **ui:** show unread notifications in the sidebar, the More drawer and a bell in the app bar ([b569e8f](https://github.com/zedensix/localassistant/commit/b569e8f8526a5217245725f7ceb652f7e78d12ea))
* **notifications:** keep every notification in a per-person inbox for 30 days ([59899c2](https://github.com/zedensix/localassistant/commit/59899c25dcda54a573716cfe0f83550797be4f2f))
* **dreame:** opt in to restarting a robot that says it's stuck ([d01e440](https://github.com/zedensix/localassistant/commit/d01e440bf5feae4f2bbc71452847734b89c28ebf))

### Documentation

* **mobile:** document the notifications inbox and its API ([610bb24](https://github.com/zedensix/localassistant/commit/610bb24cb197c7246f3c9988e5cd74e39ad504ec))
* **notifications:** document the inbox ([8080769](https://github.com/zedensix/localassistant/commit/8080769314f97f00f0b2749c200e172dedfbb759))
* **dreame:** document restarting when stuck ([4d0b36b](https://github.com/zedensix/localassistant/commit/4d0b36bc1df7e43ef0fefa9b0119fd46bdefb64b))

## [1.0.1](https://github.com/zedensix/localassistant/compare/v1.0.0...v1.0.1) (2026-10-30)

### ⚠ BREAKING CHANGES

* **admin:** leave database backups to the server ([f64c6ca](https://github.com/zedensix/localassistant/commit/f64c6cac8f85136dbd1ce828d7fd2ebb53297a3b))
* **devices:** house configuration files are version 2: devices carry fields
and secrets, plugin connections replace the MELCloud account. Version 1 files
are refused.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01CfgTQHhVb1nk7FsobwW5c5 ([27f8b3d](https://github.com/zedensix/localassistant/commit/27f8b3df210a3cae64aa9a695709a75f66adeae9))
* **db:** ESPHome units with web-server auth need their username and
password typed again. Camera recordings now live in <data>/plugin-data/camera/;
move the old <data>/cameras/ folder there by hand.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01CfgTQHhVb1nk7FsobwW5c5 ([fa99dc4](https://github.com/zedensix/localassistant/commit/fa99dc4599fe5d9bc0993129e7b323c0f8baa77a))

### Features

* **climate:** show the room temperature next to the target ([0a10696](https://github.com/zedensix/localassistant/commit/0a10696d76fc4f82ddd7ba4e0b3bae0c2753434c))
* **devices:** recheck offline devices on navigation and every 30 seconds ([c450f94](https://github.com/zedensix/localassistant/commit/c450f9477c87e263c1965d4133b278909c8c9539))
* **dreame:** name the robot's errors on its card and notify everyone of new ones ([c000811](https://github.com/zedensix/localassistant/commit/c0008110f2da14019e28512832cb52aa47ab54ed))
* **admin:** show the MCP server address on Admin, AI ([d835906](https://github.com/zedensix/localassistant/commit/d83590619674f68b7b547ce518a64decdbcc572e))
* **assistant:** write and manage routines and scenes from the chat ([c96e652](https://github.com/zedensix/localassistant/commit/c96e652f93ff8a06ca5d9ece30b466652469f415))
* **mcp:** let AI apps create, change, run and delete routines and scenes ([560a98c](https://github.com/zedensix/localassistant/commit/560a98ce262b009adcb3317245fd4960f29153e5))
* **mobile:** pull to refresh on Home and Routines ([bd11234](https://github.com/zedensix/localassistant/commit/bd1123422737b400f9717d28d3fbd1382eaee15c))
* **ui:** pull to refresh on phones ([45b6851](https://github.com/zedensix/localassistant/commit/45b68517ed8eb86add2f219016ace03c493b3b23))
* **plugins:** add url fields checked by zod and DNS, and encrypted headers fields ([45fa2f6](https://github.com/zedensix/localassistant/commit/45fa2f662aeb89ee2e260a2a62a042dccfd6637f))
* **plugins:** reach Frigate and Home Assistant behind a proxy with extra headers ([23310e2](https://github.com/zedensix/localassistant/commit/23310e25ee4e2eb848cf332c6f076db10d3910a5))
* **sdk:** read headers fields in the Go and Python SDKs ([d53ae63](https://github.com/zedensix/localassistant/commit/d53ae635ff1a94fe7ca51925c8ee3b674796c9ba))
* **mobile:** add home, device controls, routines, assistant and settings screens ([50eee41](https://github.com/zedensix/localassistant/commit/50eee41e58199ef922a7db3c9b2b819731f3995d))
* **mobile:** sign in with PKCE or a pairing code and talk to /api/v1 ([79dbebd](https://github.com/zedensix/localassistant/commit/79dbebdcf49784503e24fb280d60c888dad873a3))
* **assistant:** render replies as Markdown in a bordered bubble ([0afb7fe](https://github.com/zedensix/localassistant/commit/0afb7fec77f3f59ac2783578a2823af69d581634))
* **api:** add the JSON API the native app reads and drives the house with ([b923d3e](https://github.com/zedensix/localassistant/commit/b923d3e5f833500c55838f00c6a7946726967afb))
* **auth:** sign the native app in with PKCE or a pairing QR code ([f6be993](https://github.com/zedensix/localassistant/commit/f6be99357b077789187820f9615be865e7458f57))
* **mcp:** let AI apps list and set scenes ([67ed464](https://github.com/zedensix/localassistant/commit/67ed46425b89b7b5ec58467a927657d247a18364))
* **assistant:** make the chat a full-screen page with inline thinking and errors ([db6547b](https://github.com/zedensix/localassistant/commit/db6547bc02aeb3106213fb12d720f6a1050a54e8))
* **admin:** show the server's health on the overview ([b55afeb](https://github.com/zedensix/localassistant/commit/b55afebf761958d72d02b759679c2a2e56044729))
* **updates:** check GitHub daily and tell admins when a release is out ([f4f8ec1](https://github.com/zedensix/localassistant/commit/f4f8ec17fa81f3d8e5ec5a8ad099c90ea4e738d5))
* **backups:** copy the database every day and let admins download it ([7538978](https://github.com/zedensix/localassistant/commit/75389788826aa0b2c7025c8a10f75b99a39b81a1))
* **admin:** add an AI tab for the assistant's key and what AI can see ([70c6b5b](https://github.com/zedensix/localassistant/commit/70c6b5b7115694ccc6e16ddb34e7036497c4f133))
* **assistant:** add a Claude-powered chat that reads the house and drives it ([b9797bb](https://github.com/zedensix/localassistant/commit/b9797bb753303a1b932fb158680a6fa284aa1f6d))
* **ai:** let admins hide devices from AI apps ([b1d4c02](https://github.com/zedensix/localassistant/commit/b1d4c021d6fe340f064549f6be7565ac936c9ca0))
* **notifications:** let each person set their own tell-me-when alerts ([6639ec8](https://github.com/zedensix/localassistant/commit/6639ec876cc2c028c4639dc88b2d53da2c81d852))
* **routines:** add a step that sends a notification ([d4c09fb](https://github.com/zedensix/localassistant/commit/d4c09fbde00a3323e0f625929220c40f2be1e5a2))
* **notifications:** let a push carry buttons that set a scene ([be49ff6](https://github.com/zedensix/localassistant/commit/be49ff6867c09d032de910116cf6110f836b2896))
* **home:** link your dashboards from Home ([0d1a1aa](https://github.com/zedensix/localassistant/commit/0d1a1aad3ccfdce924402e1bed8d5c774ce45c5a))
* **dashboards:** let everyone make dashboards of their own ([1785579](https://github.com/zedensix/localassistant/commit/178557925689ff7e03f907142cc2c56f15d697a2))
* **logbook:** add a Logbook page ([517b37f](https://github.com/zedensix/localassistant/commit/517b37f7d87ae188706fa33611ada56439d0e4e5))
* **devices:** graph a device's history and its latest logbook lines in its menu ([45112a4](https://github.com/zedensix/localassistant/commit/45112a421b99aa411c86f7a5344df80f6eada85c))
* **history:** keep 30 days of device readings and a logbook of what changed ([880cf21](https://github.com/zedensix/localassistant/commit/880cf21d42b0cf16a2379fbbf37e15bc6b89d899))
* **home:** show who's home on Home ([91ba938](https://github.com/zedensix/localassistant/commit/91ba938b73be0166d4b74bd6c5ce68dedad9fa6f))
* **routines:** trigger on arrivals and departures and check who's home ([cd1ad3f](https://github.com/zedensix/localassistant/commit/cd1ad3f4c79ecd32aaf4037cf177bc2efb2bc4b0))
* **presence:** work out who's home from the trackers and phones each person owns ([fac6510](https://github.com/zedensix/localassistant/commit/fac65104442c998ca00ba85d56732dff3d3d0390))
* **plugins:** bring person trackers in from MQTT discovery and Home Assistant ([7d46119](https://github.com/zedensix/localassistant/commit/7d4611920b9e7b30b0e5f81183244c0c4cf7f671))
* **devices:** add a presence card for person trackers ([02162b3](https://github.com/zedensix/localassistant/commit/02162b3cc66581d9bb904472f8c3c972752e90e6))
* **routines:** split Routines into routines, scenes and history tabs ([d43828f](https://github.com/zedensix/localassistant/commit/d43828f989075affaf1049e62ef9b71540df7110))
* **routines:** edit conditions, device steps and waits in the routine sheet ([bb7d12b](https://github.com/zedensix/localassistant/commit/bb7d12b256b9fa1c5599d8cd2de8f8ed10ff5e9f))
* **routines:** add conditions, device triggers, waits, scenes and run history to the engine ([96c82b6](https://github.com/zedensix/localassistant/commit/96c82b697f3071d17ae882aa62f6c90d59241217))
* **mcp:** let AI apps drive switches, lights, locks, fans, speakers and buttons ([b84e119](https://github.com/zedensix/localassistant/commit/b84e119ed8f9e5f4c90b0b014e99c8b327d28db9))
* **plugins:** add Zigbee2MQTT lights and locks ([53a98df](https://github.com/zedensix/localassistant/commit/53a98df238e070d467caadd9bf4768a992c5da68))
* **plugins:** map Home Assistant lights, locks, fans, media players, sensors and scenes ([264d0a4](https://github.com/zedensix/localassistant/commit/264d0a47b57f250d8de6ee8de615788a5a6ba6d3))
* **plugins:** bring lights, locks, fans, buttons and sensors in through MQTT discovery ([525ead1](https://github.com/zedensix/localassistant/commit/525ead14715296801af559ac96bb1d239b673415))
* **devices:** show lights, locks, fans, speakers, sensors and buttons on their own cards ([a3e46bb](https://github.com/zedensix/localassistant/commit/a3e46bb8a002f0ba1ea5fae6bfd3ad05760350f7))
* **devices:** add light, lock, fan, media, sensor and button states and commands ([90a3e17](https://github.com/zedensix/localassistant/commit/90a3e1778d62c486b4c3e867c3c5815054c95a40))
* **admin:** keep one access token per site and show where each integration comes from ([38ba997](https://github.com/zedensix/localassistant/commit/38ba997d3f379c26ae7340289d9f9f6502481883))
* **plugins:** install integrations from GitLab, Gitea, Forgejo and folders on the server ([e3851e6](https://github.com/zedensix/localassistant/commit/e3851e6df372bfd2403f1f703511451c66d3dabe))
* **plugins:** reach private integrations with a saved GitHub token ([5f609d7](https://github.com/zedensix/localassistant/commit/5f609d7f7e7ee706afb34d9da2c722ac900d3597))
* **plugins:** bridge a Home Assistant instance's entities over its WebSocket API ([81f0440](https://github.com/zedensix/localassistant/commit/81f04400c78c1ed9c84a48ad969ab202895df521))
* **plugins:** import devices that announce themselves through MQTT discovery ([f7002dc](https://github.com/zedensix/localassistant/commit/f7002dc816eb9b8c8422acaeced1fd84cbc5de51))
* **sdk:** add TypeScript, Go and Python plugin SDKs with examples ([8d8d0cf](https://github.com/zedensix/localassistant/commit/8d8d0cfe434ac1dfcd502b9f763c33432d250ce9))
* **admin:** add an Integrations tab to install plugins from a GitHub link ([b8721cd](https://github.com/zedensix/localassistant/commit/b8721cd959e7cf3b6944812c7e2122c9bb085d06))
* **devices:** build setup sheets from plugin manifests and serve media through one route ([38363aa](https://github.com/zedensix/localassistant/commit/38363aadd148bf636a48c6e24d080c0c6f2404fc))
* **plugins:** run plugins in a registry with GitHub installs, updates and maintenance checks ([fbe906b](https://github.com/zedensix/localassistant/commit/fbe906bb4798700acc032c836f07ee484682186a))
* **db:** add the plugin table and move device secrets and fields to JSON columns ([fa99dc4](https://github.com/zedensix/localassistant/commit/fa99dc4599fe5d9bc0993129e7b323c0f8baa77a))
* **plugins:** define the plugin contract, manifest schema and kind catalog ([fa1497e](https://github.com/zedensix/localassistant/commit/fa1497e762d0439325a27f3a84782fb1d41e143b))

### Bug Fixes

* **ui:** keep every responsive grid within the screen on phones ([26137b5](https://github.com/zedensix/localassistant/commit/26137b5ad3dc30a3146aefa8bcc24e7256868b8e))
* **ui:** keep a dialog's content from widening it and scrolling sideways ([fca464c](https://github.com/zedensix/localassistant/commit/fca464ce42a95037421b39ba8e7d192e79c7f6a1))
* **ui:** drag drawers closed from their content, and keep taps above them closing ([2af4a34](https://github.com/zedensix/localassistant/commit/2af4a34e420546262ab17aa676a3fce159e5c651))
* **ui:** let drawers drag closed over a scrolled page ([1b127a9](https://github.com/zedensix/localassistant/commit/1b127a9f94100f56b0dcf90f06213f8a3904df0c))
* **ai:** tell people AI apps can manage routines and scenes ([d779a2b](https://github.com/zedensix/localassistant/commit/d779a2b4dac28c55b15a57f4112987cf07afd5f8))
* **admin:** drop the floating invite button on phones ([98b1f7f](https://github.com/zedensix/localassistant/commit/98b1f7fd063191bb65387845b92c3b0a76281e49))
* **ui:** no autocapitalize or autocorrect on addresses, emails and passwords ([b4ae477](https://github.com/zedensix/localassistant/commit/b4ae477c870d76cbe3e60108fd7b8c7bad4523c2))
* **house:** give the location drawer a pinned Save button and visible search states ([d855789](https://github.com/zedensix/localassistant/commit/d855789bd672e47f7eaf25aca64b1246f6149796))
* **ui:** keep the homes page within a phone's width, so drawers stay on screen ([3045750](https://github.com/zedensix/localassistant/commit/30457509994567ecdff23036592a06f2ccbb47c9))
* **ui:** show a label under icon-only choices on phones ([f405ecb](https://github.com/zedensix/localassistant/commit/f405ecbd99e660fb80fc990ae8cb1f36084787c5))
* **routines:** name the routine or scene in its saved toast ([2878ecf](https://github.com/zedensix/localassistant/commit/2878ecfedff517a09672cb277c3efbf69ef0eb7d))
* **screenshots:** seed routines with conditions and shoot the routines tab ([b29f0c5](https://github.com/zedensix/localassistant/commit/b29f0c54f602a8f51eb4207533e92524264bcdb6))
* **server:** accept remote calls over plain HTTP without a proxy ([ec37d05](https://github.com/zedensix/localassistant/commit/ec37d058b7f8511d7d03ef22e1d219cc5de0914e))
* **email:** send the test email at once and explain SMTP refusals ([0341925](https://github.com/zedensix/localassistant/commit/03419250911557b4c64c26254a63b3a9edfbc0da))

### Documentation

* **dreame:** document error names and notifications ([36af78f](https://github.com/zedensix/localassistant/commit/36af78fc8b0bc90835e95a5c1d6ee360e5d278c4))
* AI apps and the assistant manage routines and scenes ([544fd65](https://github.com/zedensix/localassistant/commit/544fd65f808397cc78cdeddc896e839d90e342b4))
* document url and headers fields and reaching services behind a proxy ([1db3954](https://github.com/zedensix/localassistant/commit/1db39545181d4a11bcd3509716af5b6d62691e65))
* **mobile:** document the native app, its sign-in and API ([341b519](https://github.com/zedensix/localassistant/commit/341b51951a95388caea156e6dec06e461fdb1423))
* drop in-app backups from the feature list ([fc9089e](https://github.com/zedensix/localassistant/commit/fc9089ea6b7238ab34e676c003ecdcf13136d761))
* **maintenance:** document backups, restore, health and updates ([e423d3a](https://github.com/zedensix/localassistant/commit/e423d3ade48e134ba79ed8f5b4425d59f94adbdd))
* **ai:** document the assistant and device visibility ([8bcb6ff](https://github.com/zedensix/localassistant/commit/8bcb6ff96dff9bc8a336521974195008ee85b0b7))
* **notifications:** document alerts, notify steps and their buttons ([ef4889c](https://github.com/zedensix/localassistant/commit/ef4889c0bcdffa4ad65dbde2fce0e9ec5fb1e3ee))
* **dashboards:** document personal dashboards ([5bf9999](https://github.com/zedensix/localassistant/commit/5bf999951881337ea477944a515455965a866d32))
* **history:** document device history and the logbook ([21d9ba4](https://github.com/zedensix/localassistant/commit/21d9ba4d925638ff1be0ade5424436db9e0663fe))
* **presence:** explain who's home, trackers and the phone's limits ([9f64cd7](https://github.com/zedensix/localassistant/commit/9f64cd79948bbb977e15d8624d5bf497dc528082))
* **routines:** document conditions, device triggers, waits, scenes and history ([897aca0](https://github.com/zedensix/localassistant/commit/897aca0abc1808d5e4c2c1a813bae91db0005dcf))
* **plugins:** document the new cards and what Home Assistant devices come in ([79091fe](https://github.com/zedensix/localassistant/commit/79091fe766d3e6f8bcbcfdb0bda42e8c3db6bd4d))
* **integrations:** explain GitLab, Gitea and Forgejo sources, per-site tokens and folder installs ([f8c4c9c](https://github.com/zedensix/localassistant/commit/f8c4c9c0184854efa9d53231b206edeb3de2319f))
* **integrations:** explain how to add a private integration ([ad5ec33](https://github.com/zedensix/localassistant/commit/ad5ec33a059e5a0b5530acdf61660b1f17dfec88))
* document integrations, writing plugins and the Home Assistant ecosystem ([637263a](https://github.com/zedensix/localassistant/commit/637263a7ea248f6c5a8314be476fc03bd2d17a4b))
* **env:** say JSON logs are opt-in ([78b0a49](https://github.com/zedensix/localassistant/commit/78b0a490e08b524f387f28183d04c9a68431d761))

### Code Refactoring

* **automations:** save routines and scenes through one shared service ([568d106](https://github.com/zedensix/localassistant/commit/568d106c00fbb3e9a4afe5ed095f98bf99489cfe))
* **assistant:** map Claude API failures to HTTP errors in the service ([0a72ede](https://github.com/zedensix/localassistant/commit/0a72edefdd7b290189feb487d87709a10f2f394e))
* **admin:** leave database backups to the server ([f64c6ca](https://github.com/zedensix/localassistant/commit/f64c6cac8f85136dbd1ce828d7fd2ebb53297a3b))
* **scenes:** share the button that sets a scene ([6ab74a5](https://github.com/zedensix/localassistant/commit/6ab74a52908daecfbb8d54f0942dc5dfa5b85e00))
* **devices:** pick routines, energy, MCP and house config by card, not kind ([27f8b3d](https://github.com/zedensix/localassistant/commit/27f8b3df210a3cae64aa9a695709a75f66adeae9))
* **integrations:** turn the ten official integrations into plugins ([57f3220](https://github.com/zedensix/localassistant/commit/57f3220b046bb7f5950efe16cf8174c9e6a86eb8))

## 1.0.0 (2026-10-29)

### Features

* arrange device cards, Linky details on its card, plan export, a phone tab bar with a More drawer, automations renamed routines ([181dcf6](https://github.com/zedensix/localassistant/commit/181dcf6954c4d134a5368fd2617b5ef58b81c318))
* arrange device cards, Linky details on its card, export the plan as PNG, SVG or a LocalAssistant file with plans and pins ([9823b8e](https://github.com/zedensix/localassistant/commit/9823b8e1e0560a6c304b353b9de73de0fec75b83))
* resizable device cards, Dreame vacuum settings and maintenance, a drawn house plan with pins, shapes and staircases, door or window automations with presets, energy periods, seasons, stats and charts, Linky on the new Conso API ([9f234b5](https://github.com/zedensix/localassistant/commit/9f234b5761c2bc7549a9adfa2734ff6f7d124cba))
* resizable device cards, Dreame vacuum settings and maintenance, a drawn house plan with pins, shapes and staircases, door or window automations with presets, energy periods and stats, Linky on the new Conso API ([d2fb997](https://github.com/zedensix/localassistant/commit/d2fb9971fbf9dba13b26300da9d10f7713ac68ff))
* weather, phones as devices, Dreame, automations with presets, Zigbee2MQTT and Shelly, energy charts, Linky online, cameras with recording, Frigate, printer camera, ESPHome CN105 and a wall panel ([ea64d10](https://github.com/zedensix/localassistant/commit/ea64d10afbe17091061626421768e24ab6be5ceb))
* opt-in multiple homes, JSON configuration import and export, rooms unique per floor, more room icons, fix clearing settings ([d0b5e82](https://github.com/zedensix/localassistant/commit/d0b5e8269004dd939ba637e66e4120defc288fd4))
* base ([680627c](https://github.com/zedensix/localassistant/commit/680627cf633c3be1e229c694da3b30e7fb1c55e2))

### Bug Fixes

* update the routines e2e test and show the compose file inline (#1) ([0b14102](https://github.com/zedensix/localassistant/commit/0b14102813be2d5794f06bd91b0179955970c1d7))
* show Dreame's own reason when an API call is refused ([def89f7](https://github.com/zedensix/localassistant/commit/def89f7525fcdbdb16c41cfa58196c35d85707ab))
* crash opening an integration from a device's settings, keep password managers off non-credential fields ([b5efaa9](https://github.com/zedensix/localassistant/commit/b5efaa93ab168fbaf9bf6b45bbcf4c8a0dea0697))
