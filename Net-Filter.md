[Filters for Network Tools](https://github.com/xszo/etc/tree/net/filter).

## Introduction

The branch `net/filter` is separated from `net/`, and mainly host network package filtering rules.

These filters are based on geolocation of destination IP address. Other rules including domains and ip-cidrs, are added to speed up evaluation. Those rules intend to cover popular domains around the world, and to reduce string look up load, those less popular ones were removed.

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

## Explanation

Because this branch is separated from `net/`, only source files are included, scripts still live at `net/main`. The lists are inside `src` folder, and `gen.py` only copy them into `var/net/filter/`, to keep them avaliable after branch checkout.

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
