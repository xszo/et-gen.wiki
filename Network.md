Config for Network Tools (\*/net & \*/filter)

## Introduction

These config are only designed to route traffic and bypass geo-restrictions. Those routes are mainly based on geo-location of destination IP address, other rules including domain and ip-cidr, are added to avoid unexpected routing, and because domain lookup is much slow, less popular ones were removed to reduce load.

In software ui, each `static` group at top reqresent one filter. `Node` groups are shorthands, `RegionCode` groups can auto select from corresponding region.

|  name  | content                                  |
| :----: | :--------------------------------------- |
| direct | intranet, none proxy domains             |
| system | lower layer, os                          |
| global | domains used by most services            |
| stream | domains used by media services           |
|  r-cn  | domains used by Chinese local services   |
|  r-jp  | domains used by Japanese local services  |
|  r-tw  | domains used by Taiwanese local services |
|  r-us  | domains used by American local services  |

## Usage

### Quantumult (iOS/macOS)

<https://apps.apple.com/app/id1443988620>

Everything outside misc settings and ball long press can be managed through config file and thus not included. There's a colorful triangle ball bottum right on screen, and misc settings lies bottom on single click popup menu.

Long press the ball mentioned above will open shortcut overlay and quick switch mode, update external and trigger functions. Selected proxy in proxy section of proxy tab is only used for info top left and proxy mode dest. You may add your subscriptions by long pressing proxy tab and use add icon top right on popup.
To make the most out of this repo, set running mode to filter (func), enable icloud drive (sync across device), disable network activity (save power), enable filter match optimization (save power), enable dns hijack (func), enable mpm (avoid jatter), set GeoLite update to 7 days and replace source or get a free key from maxmind (func). You may also enable always on, exclude 0/31 to hide vpn icon, enhanced compatibility to exclude more routes.

1. open browser and download the config file from <https://xszo.github.io/etc/network/quantumult.conf>.

1. open Files.app and drag the downloaded file into `iCloud - Quantumult - Profiles`. The default download path of Safari is `iCloud - Downloads`.

1. open Quantumult, make sure to enable icloud, tap the colorful ball bottom right, and find the profile link function top right on popup menu. Select the file from iCloud.

1. return to Quantumult's home page and add subscriptions by long tapping proxy tab from the top bar, and use add icon top right on popup.

If you already have a linked profile, manually copy and paste everything using edit function bottom left on home page.

### Clash (All)

<https://github.com/Dreamacro/clash>

1. find a [subconverter](https://github.com/tindy2013/subconverter) like `https://id9.cc/sub`, find a url encoder like <https://urlencoder.io/>.

1. pass some arguments to use this repo's config, like `https://id9.cc/sub?config=https://xszo.github.io/etc/clash/scv.ini&target=clash`.

1. pass your subscription. Encode your link by pasting your subscriptions separated by `|` (all in one line) into url encoder above. Copy the encoded text and append it like `&url=link%7Chttps%3A%2F%2Fexample.com%2Fsample.txt`. Be careful the origional link must be legal.

1. Download a converted profile from the link you created.

In short, append your url encoded subscription to `https://id9.cc/sub?config=https://xszo.github.io/etc/clash/scv.ini&target=clash&url=`.

There's also an empty sample config for preview at <https://xszo.github.io/etc/clash/config.yml>.

If you care less about power and want dns level adblock, use `https://xszo.github.io/etc/clash/ad-scv.ini`.

#### Clash for Windows

<https://github.com/Fndroid/clash_for_windows_pkg>

C4W is a desktop clash client based on electron. To use, download profile from above link in profiles tab, install service mode and allow `clash-win.exe` (at ./resources/static/files/win/x64/clash-win64.exe) NOT `Clash for Windows.exe` through firewall (at Windows Security), and adjust routes in proxy tab. You may set log level to silent and use lite mode in settings to save power.

If you are on Linux, and can't use clash dns module, disable `systemd-resolve` dns listener at port 53.

#### Clash for Android

<https://github.com/Kr328/ClashForAndroid>

To use, add profile from above link in profile section and select, adjust routes in proxy section, run the app, turn always on in system settings.

#### Stash on iOS

<https://apps.apple.com/app/id1596063349>

1. Import <https://xszo.github.io/etc/clash/Stash.yml>

1. Edit and add proxy providers.

1. Link in proxy groups.

1. Or, read Developer, and add your links in `var/net/list.yml`

### Surge (iOS/macOS)

<https://apps.apple.com/app/id1442620678>

1. import <https://xszo.github.io/etc/surge/base.conf>.

1. import <https://xszo.github.io/etc/surge/Profile.conf>.

1. append encoded subscription to `https://id9.cc/sub?config=https://xszo.github.io/etc/network/scv.ini&target=surge&ver=4&url=` and import.

1. switch to `Profile`, replace `proxy.conf` with name in step 3, done.

1. If you want more control, only import <https://xszo.github.io/etc/surge/Server.conf>.

### NOT MAINTAINED

- ShadowRocket (iOS)  
  Config at <https://xszo.github.io/etc/network/shadowrocket.conf>
- Loon (iOS)  
  Config at <https://xszo.github.io/etc/network/loon.conf>

## Developer
