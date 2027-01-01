---
title: Lakka 6.2 release
created_at: '2027-01-06 10:00:00'
author_name: vudiq
kind: article
tags:
 - Release
social:
  thumbnail: media/thumb.png
---

![Thumbnail](media/thumb.png)
_Thumbnail by jdalmanza_


New version of Lakka has been released!

We are happy to announce a new release of Lakka!

# Release summary

Besides many bugfixes here are major changes since version 6.1:

- Updated libretro cores
- New libretro cores added:
  - `applewin` - Apple II
  - `armsx2` - Sony Playstation 2 (for aarch64 devices)
  - `azahar` - Nintendo 3DS
  - `boytacean` - Nintento Game Boy
  - `gearcoleco` - ColecoVision
  - `jollycv` - ColecoVision / CreatiVsision / MyVision
  - `lakkasimpleclock` - Standalone Pixel-Art Analog and Digital Clock
  - `minivmac` - Apple Macintosh
  - `parallel_dc` - Sega Dreamcast / NAOMI / NAOMI 2 / Atomiswave
  - `pcee2` - Sony Playstation 2 (for x86-64 and aarch64 devices)
  - `rustation_ng` - Sony Playstation
- Updated images for Rockchip RK3326 based handhelds (Odroid Go Advanced / Super, Anbernic RG351P / RG351M / RG351V)

# Full Changelog

A detailed list of all changes, fixes, and updates is available on our [GitHub](<%= config[:links][:github] %>/compare/v6.1...v6.2).

# Known issues

See [GitHub](<%= config[:links][:github] %>/issues) for information about currently open bugs and issues and also for possible workarounds for these bugs/issues.

# Final notes

You can download the latest release from [Lakka download page](/get/). If you want to follow the development of Lakka more closely, you can download [latest Lakka development builds](<%= @config[:devel][:'all-latest'] %>).

If you want to show your support for further development of the Libretro projects and ecosystem, you can learn more [here](https://retroarch.com/index.php?page=donate).

We’d like to extend our deepest thanks also to the entire Lakka and Libretro community — contributors, testers, translators, and especially the developers behind the incredible libretro cores. Your dedication, creativity, and collaboration make each release possible.

And as always, happy retro-gaming!
