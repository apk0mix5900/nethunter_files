# libnexmonkali Compatibility Patch for Wifite

A compatibility patch of [wifite2](https://github.com/kimocoder/wifite2) for Nexmon on Kali NetHunter phones.

## Overview

This patch makes Wifite:

- Skip the `iw` monitor mode switch.
- Use `aireplay` instead of `scapy`.

## Activation Conditions

The patch is only active when:

- `libnexmonkali` is loaded.
- The interface is Broadcom.

## Related Projects

- [Libnexmonkali-Plus](https://github.com/pr0misc/Libnexmonkali-Plus) by GitHub@libnexmonkali
- [wifite2](https://github.com/kimocoder/wifite2) by GitHub@wifite2
