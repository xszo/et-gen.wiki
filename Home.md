Welcome to the `xszo/etc` Wiki.

First read wiki or search repo, then ask in issues.

## Introduction

If you are only looking for a configuration or usage guide, "Introduction" and "Usage" sections
in this wiki shall be enough. If you want to make changes or help improve, refer to "Explanation" and "Developer" sections.

Index
| Software | Page |
| ----------------------------------------------------- | ------------------------------------------- |
| [Clash](https://github.com/Dreamacro/clash) | [net](https://github.com/xszo/etc/wiki/net) |
| [Quantumult](https://apps.apple.com/app/id1443988620) | [net](https://github.com/xszo/etc/wiki/net) |
| [Surge](https://apps.apple.com/app/id1442620678) | [net](https://github.com/xszo/etc/wiki/net) |

## Explanation

This repo is utilizing multiple branches to host source files, scripts and output, which is different from a typical repo putting everything under different folders on single branch. The branch `main` is used for index point, and branch `etc` contains generated output files which can be used directly in corresponding software.

One branch listed below hosts a part of source files, and a `gen.py` defining how these modules shall collaborate and generate output into folder `out`.

| branch                                                    | content          |
| :-------------------------------------------------------- | :--------------- |
| [net/main](https://github.com/xszo/etc/tree/net/main)     | network tools    |
| [net/filter](https://github.com/xszo/etc/tree/net/filter) | filters from net |

The script `gen` at `main` acts as start point of the generat process, and will loop through all branches above, run `gen.py` in each, and fill folder `out`, then move everything into branch `etc`.

The script `install` at `main` will install some dependencies and clone this wiki into `tmp/wiki`.
