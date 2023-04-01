[Config for Network Tools](https://github.com/xszo/etc/tree/net/main)

## Introduction

The branch `net/main` is separated from `net/`, and mainly act as entrypoint and host network general options.

Each `static` groups at top reqresent one filter. `Node` groups can store some selection. RegionCode groups auto select one node in corresponding region.

## Explanation

gen.py reads from src and create a src object, then call each .py for output.

## Usage

### Quantumult

First, download the config file from <https://raw.githubusercontent.com/xszo/etc/etc/net/quantumult/profile.conf> using browser.

Second, open Files.app and drag the downloaded file into `iCloud - Quantumult - Profiles`. The default download path of Safari is `iCloud - Downloads`.

Third, open Quantumult, tap the colorful button bottom right, make sure to enable icloud in misc settings at bottom, and find the profile switch function top right on popup menu. Select the file from iCloud.

Fourth, return to Quantumult's home page and add node subscriptions by long tapping the policies icon from the top bar, and use add icon top right on popup.

If you already have a linked profile, you will have to manually copy and paste everything using edit function bottom left on home page.

### Clash

First, you need to find a [subconverter](https://github.com/tindy2013/subconverter) endpoint, like `https://id9.cc/sub`.

Second, append template information `?target=clash&config=https://raw.githubusercontent.com/xszo/etc/etc/net/clash/scv.ini` to the link in last step.

Third, append your url encoded subscription link. Google a url encoder or use <https://urlencoder.io/>, paste your subscription links, separating each with `|` (all in one line). Then copy the encoded text, append it like `&url=https%3A%2F%2Fexample.com%2Fsample.txt`, or `&url=link%7Clink`.

Finally, the url will be like `https://id9.cc/sub?target=clash&config=https://raw.githubusercontent.com/xszo/etc/etc/net/clash/scv.ini&url=`. From which you can download a converted profile.

There's also an empty sample config for preview at <https://raw.githubusercontent.com/xszo/etc/etc/net/clash/config.yaml>.

#### Common Issues

If you are using "Clash for Windows" on Windows, install service mode, and allow `clash-win.exe` (at ./resources/static/files/win/x64/clash-win64.exe) NOT `Clash for Windows.exe` through firewall (at Windows Security).

If you are on Linux, and can't use clash dns module, disable `systemd-resolve` dns listener at port 53.

### Surge

First, import <https://raw.githubusercontent.com/xszo/etc/etc/net/surge/base.conf>. This file contains groups, rules etc.

Second, import <https://raw.githubusercontent.com/xszo/etc/etc/net/surge/Profile.conf>. This file acts like entry point and tells surge to include content from another file.

Third, import node info. Append your url encoded subscription link to `https://id9.cc/sub?target=surge&ver=4&config=https://raw.githubusercontent.com/xszo/etc/etc/net/other/scv.ini&url=` and download from url.

Finally, switch to `Profile`, done. If you need remote controller and dhcp, add <https://raw.githubusercontent.com/xszo/etc/etc/surge/Server.conf>.

### ShadowRocket

**NOT MAINTAINED.**

Config at <https://raw.githubusercontent.com/xszo/etc/etc/net/other/shadowrocket.conf>.
