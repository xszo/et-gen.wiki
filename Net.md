Config for Network Tools (\*/net/)

## Introduction

These filters are based on geolocation of destination IP address. Other rules including domains and ip-cidrs, are added to speed up evaluation. Those rules intend to cover popular domains around the world, and to reduce string look up load, those less popular ones were removed.

Each `static` groups at top reqresent one filter. `Node` groups can store some selection. RegionCode groups auto select one node in corresponding region.

These filters are designed as below: special requests go `direct`, most sites go `global`, media and geo-restricted sites go `region`.

|  \*.   | content                                           |
| :----: | :------------------------------------------------ |
| direct | intranet, no-proxy domains                        |
| global | domains used by services without geo restrictions |
| system | domains used by services of OS                    |
|  r-cn  | domains used by PRC related services              |
|  r-jp  | domains used by Japanese local services           |
|  r-tw  | domains used by Taiwanese local services          |
|  r-us  | domains used by American local services           |

## Usage

### Quantumult

<https://apps.apple.com/app/id1443988620>

Everything outside misc settings and ball long press can be managed through config file and thus not included. There's a colorful triangle ball bottum right on screen, and misc settings lies bottom on single click popup menu.
Long press the ball mentioned above will open shortcut overlay and quick switch mode, update external and trigger functions. Selected proxy in proxy section of proxy tab is only used for info top left and proxy mode dest. You may add your subscriptions by long pressing proxy tab and use add icon top right on popup.
To make the most out of this repo, set running mode to filter (func), enable icloud drive (sync across device), disable network activity (save power), enable filter match optimization (save power), enable dns hijack (func), enable mpm (avoid jatter), set GeoLite update to 7 days and replace source or get a free key from maxmind (func). You may also enable always on, exclude 0/31 to hide vpn icon, enhanced compatibility to exclude more routes.

1. open browser and download the config file from <https://xszo.github.io/etc/net/quantumult/profile.conf>.

1. open Files.app and drag the downloaded file into `iCloud - Quantumult - Profiles`. The default download path of Safari is `iCloud - Downloads`.

1. open Quantumult, make sure to enable icloud, tap the colorful ball bottom right, and find the profile link function top right on popup menu. Select the file from iCloud.

1. return to Quantumult's home page and add subscriptions by long tapping proxy tab from the top bar, and use add icon top right on popup.

If you already have a linked profile, manually copy and paste everything using edit function bottom left on home page.

### Clash

<https://github.com/Dreamacro/clash>

1. find a [subconverter](https://github.com/tindy2013/subconverter) like `https://id9.cc/sub`, find a url encoder like <https://urlencoder.io/>.

1. pass some arguments to use this repo's config, like `https://id9.cc/sub?target=clash&config=https://xszo.github.io/etc/net/clash/scv.ini`.

1. pass your subscription. Encode your link by pasting your subscriptions separated by `|` (all in one line) into url encoder above. Copy the encoded text and append it like `&url=link%7Chttps%3A%2F%2Fexample.com%2Fsample.txt`. Be careful the origional link must be legal.

1. Download a converted profile from the link you created.

In short, append your url encoded subscription to `https://id9.cc/sub?target=clash&config=https://xszo.github.io/etc/net/clash/scv.ini&url=`.

There's also an empty sample config for preview at <https://xszo.github.io/etc/net/clash/config.yaml>.

If you care less about power and want dns level adblock, use `https://xszo.github.io/etc/net/clash/ad-scv.ini` as config, preview at <https://xszo.github.io/etc/net/clash/ad-config.yaml>

#### Clash for Windows

<https://github.com/Fndroid/clash_for_windows_pkg>

C4W is a desktop clash client based on electron. To use, download profile from above link in profiles tab, install service mode and allow `clash-win.exe` (at ./resources/static/files/win/x64/clash-win64.exe) NOT `Clash for Windows.exe` through firewall (at Windows Security), and adjust routes in proxy tab. You may set log level to silent and use lite mode in settings to save power.

If you are on Linux, and can't use clash dns module, disable `systemd-resolve` dns listener at port 53.

#### Clash for Android

<https://github.com/Kr328/ClashForAndroid>

To use, add profile from above link in profile section and select, adjust routes in proxy section, run the app, turn always on in system settings.

### Surge

<https://apps.apple.com/app/id1442620678>

1. import <https://xszo.github.io/etc/net/surge/base.conf>.

1. import <https://xszo.github.io/etc/net/surge/Profile.conf>.

1. append encoded subscription to `https://id9.cc/sub?target=surge&ver=4&config=https://xszo.github.io/etc/net/other/scv.ini&url=` and import.

1. switch to `Profile`, done. If you need remote controller and dhcp, import <https://xszo.github.io/etc/net/surge/Server.conf>.

### NOT MAINTAINED

- ShadowRocket  
  Config at <https://xszo.github.io/etc/net/other/shadowrocket.conf>
- Loon  
  Config at <https://xszo.github.io/etc/net/other/loon.conf>

### Nonsense

For Apple users, I recommend Quantumult X. There are numerous avaliable like gabage in plant, such as stash(clash based), shadowrocket and surge.
I don't like surge. It's expensive; It drains battery, I tested qt and sg on config in this repo, one for today and another for tomorrow a full month, and sg consumed over 2 times more than qt in all three 10-day report, and battery usage is 20 percentage points more (early 2023); It won't parse, which means an external service is necessary to apply customizations; It uses 254.1.1.1, a reserved address; But mac ver is still best for scripting and router.
I don't like shadowrocket, it crashes often.
I don't like stash, it has many unnecessary low-level settings, and mac ver is no more than clash core alone.

For Windows users, I recommend Clash for Windows. Setting up proxy at localhost is against windows' security policy, and will cause some apps to refuse connection, so tun only mode is a must to reduce trouble, and c4w is almost the only choice.

For Android users, I recommend Clash for Android. There's also surfboard, v2rayng and kitsunebi on android, but only c4a has advanced routing support, which is nessary for always on.

For those set up on OpenWRT, I recommend passwall. There's only ssr+, passwall and openclash avaliable for openwrt, and openclash is not stable enough for 7\*24 use with complicated interface. Although yet no complete routing support, bypassing given domain list and ip-cidr range is possible with passwall and ssr+, and both worth a try.

## Developer

Evaluation of `domain` rule family is usually faster, because modern software uses domain name to specify the desired host, and a local DNS lookup is not necessary for domain rules. `ip-cidr` and geoip rules are more applicateble because few software directly involve layer 1 or 2. A common request at layer 5 can be forwarded directly, but may need additional requests to be layer 3, thus to be evaluated, which can be slower.

These lists use a different syntax from common approach. Wildcard is not supported.

```yaml
domain:
  - _example.com
  - example.com
ipcidr:
  - 0.0.0.0/31
  - "[::/127]"
port:
  - 80
```

generates:

```txt
DOMAIN,example.com
DOMAIN-SUFFIX,example.com
IP-CIDR,0.0.0.0/31
IP6-CIDR,::/127
DST-PORT,80
```

I have to say that it's terrible to evaluate rules by order in file (you, surge) rather than according to zone size and type (like nftables), since it will make reusing those rules harder, and takes additional effort to enforce the order. A converter at `net/main` is introduced to resolve this issue.
