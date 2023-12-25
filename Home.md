Welcome to the `xszo/etc` Wiki.

## Introduction

This repo intend to provide a simple config for some software, and a simple way to update these config. And there's config file in Pages and generate file in Repo.

If you want a configuration or usage guide, refer to "Introduction" and "Usage" sections.
If you want to customize or help improve, refer to "Developer" sections.

| Category         | Page                                                |
| :--------------- | :-------------------------------------------------- |
| Config File      | <https://xszo.github.io/etc/>                       |
| Config Generator | [Run](https://github.com/xszo/etc/wiki/run)         |
| Network Tools    | [Network](https://github.com/xszo/etc/wiki/network) |

## Developer

The `doc` dir is used for documents. It syncs with this wiki.

The `out` dir is used for ready-to-use config. It syncs with branch etc in this repo.

The `run` script is start point of generate. Go to `./run --help` or page run in wiki for further info.

The `var` dir is used for raw config. These are in my own syntax, and will generate out config with src.

The `src` dir is used for generate. I tried to make each part independent, and it might look wired.

There is a Actions to publish to Pages, and to peridically update external.

## LICENSE

Everything in this wiki & `xszo/etc.wiki` repo, is licensed under _GNU GPL 3.0_ & _GNU FDL 1.3_.

Everything in `xszo/etc` repo, except noted in `README`, is licensed under _GNU GPL 3.0_.
