# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.9.13-63](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-62...6.9.13-63) - 2026-12-13

### Commits

- beta release [`8d58e77`](https://github.com/ImageMagick/ImageMagick6/commit/8d58e77758ab7f0bb486e5ec5d857a5c0cd2aee8)
- GetList() function could write one slot past the end [`3bbc9e0`](https://github.com/ImageMagick/ImageMagick6/commit/3bbc9e06e68a933fc39f254c931bd4e7c31882f5)
- bitmap glyphs now render consistently, and color (BGRA) glyphs are skipped [`0a71a24`](https://github.com/ImageMagick/ImageMagick6/commit/0a71a24e6e7d785bb78e3bbfdbf69a0f32062d64)
- IsValidPixelOffset() now rejects an extent larger than MAGICK_SSIZE_MAX [`edc9701`](https://github.com/ImageMagick/ImageMagick6/commit/edc9701cef8ca304824d9a384a71b044ee062580)
- short and longs no longer overflow the buffer by 2-4 bytes [`c558ead`](https://github.com/ImageMagick/ImageMagick6/commit/c558ead9627dcb36665c9fdf59ed8a1821f4bc91)
- if allocating memory failed, the code used a NULL pointer [`c21b7b5`](https://github.com/ImageMagick/ImageMagick6/commit/c21b7b569b06447ccf3ec8f15df9c0df6fd4af71)
- avoid circular entities in xml-tree + inserting into the middle of a list lost the new element [`33d072e`](https://github.com/ImageMagick/ImageMagick6/commit/33d072e440c87d65fbbbcdea6c8f09660776c153)
- possible buffer overwrite for Log colorspace + add lock when looking up a colorname [`f1f13a5`](https://github.com/ImageMagick/ImageMagick6/commit/f1f13a52d3064ac458f28caf85de6ae9252bfe39)
- don't convert out-of-range number to integer + kaiser window no longer returns NaN [`c6bc576`](https://github.com/ImageMagick/ImageMagick6/commit/c6bc576533fe89fe22bde15267dfe6e7693ab5dc)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-x4xh-p2vh-mrg3 [`14c3b4c`](https://github.com/ImageMagick/ImageMagick6/commit/14c3b4cc708c00364d67d9e62247b9554cf5e6f3)
- Switch to 7z [`e23dd9b`](https://github.com/ImageMagick/ImageMagick6/commit/e23dd9bf9fdab03a23d9681bc894b1bc216ff992)
- Try a different variable instead. [`63d6c68`](https://github.com/ImageMagick/ImageMagick6/commit/63d6c680c69b0dab064edee55d0736543ee000a2)
- The writer now escapes backslashes and the reader decodes escapes anywhere in a value [`64144b4`](https://github.com/ImageMagick/ImageMagick6/commit/64144b437fed670ea6ff1be3e80c91e4dcb69e05)
- dpc_receive() now treats an expired socket receive timeout as a failure instead of retrying [`15db16e`](https://github.com/ImageMagick/ImageMagick6/commit/15db16ed2c6621b8cc76a5b52de73327dedf1980)
- failed resample returns 'invalid' color + 'nan' entry no longer leaves the pointers out of step [`2c267bb`](https://github.com/ImageMagick/ImageMagick6/commit/2c267bba7e421e1ad29d2601231486407207fce7)
- lasted documentation update [`ac270e0`](https://github.com/ImageMagick/ImageMagick6/commit/ac270e0907a32b1bbe1708753aca06a0faf089f0)
- FormatSanitizedDelegateOption() no longer cuts off a long value [`23461fa`](https://github.com/ImageMagick/ImageMagick6/commit/23461fa95fd51bd3e3788c050fb11c8401d36339)
- do() read past the end of memory + mod() gave wrong answers [`89c7534`](https://github.com/ImageMagick/ImageMagick6/commit/89c7534bbe9141fc12eea595459debb9b80f18a5)
- IsPixelAtDepth() now returns MagickFalse for NaN [`9a964c3`](https://github.com/ImageMagick/ImageMagick6/commit/9a964c3a6c4770f167d0dd0b5e9e7f602090c6fb)
- SetQuantumExtent() now overflow-checks every multiplication in the staging-buffer size [`5d39eec`](https://github.com/ImageMagick/ImageMagick6/commit/5d39eec4ceea1c0db3ddc4ab859028f5d32161e7)
- Correct the value in our policy (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-9m33-v4q4-4q69) [`19f2ede`](https://github.com/ImageMagick/ImageMagick6/commit/19f2ede8fdd36cf066a28138253ff8730a9d29fb)
- Updated the Windows dependencies. [`e11e793`](https://github.com/ImageMagick/ImageMagick6/commit/e11e793380c7c5c7e74df68e63a1a86b34106d27)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-974f-3pp8-c4vr [`ededab4`](https://github.com/ImageMagick/ImageMagick6/commit/ededab4ebdee40d38a4d01da7ace17118544a49f)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-fx3c-vcf5-3fxf [`1e346fd`](https://github.com/ImageMagick/ImageMagick6/commit/1e346fd1b835a976bda62430fe853fa29e204009)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-94qf-gw9c-hgpg [`fd38ee4`](https://github.com/ImageMagick/ImageMagick6/commit/fd38ee48870e350cb8bef9a3de4168d562324b96)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-2cx6-mprq-r5j6 [`ce2a349`](https://github.com/ImageMagick/ImageMagick6/commit/ce2a3498d97289ef50403304f2ee3cd2bfd4d751)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-fcp7-h6cg-gm9g [`b21a4a4`](https://github.com/ImageMagick/ImageMagick6/commit/b21a4a49d6c9c00aa1c99faadac820fddd0acfbc)
- add PCL to the coder list [`a0108ab`](https://github.com/ImageMagick/ImageMagick6/commit/a0108abcc9701df64afa0ba7f25e91d6e4220583)
- an application cannot weaken the admin’s policy.xml at runtime [`41d8693`](https://github.com/ImageMagick/ImageMagick6/commit/41d8693fd6460e65098b2689c272fd77f2359219)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-7895-9fv7-766p [`9462232`](https://github.com/ImageMagick/ImageMagick6/commit/946223268ef6f04f09271e846538dffd0e2c1ae7)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-rrg6-6h8x-q83f [`a1212dc`](https://github.com/ImageMagick/ImageMagick6/commit/a1212dcda336c58af5462d151c3fed7c84c575cd)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-46x2-79cw-652w [`9afa430`](https://github.com/ImageMagick/ImageMagick6/commit/9afa4309b82f03d5b6b7b177cb0c66797c62a2fb)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-f3cg-97v8-wfg8 [`2e86699`](https://github.com/ImageMagick/ImageMagick6/commit/2e866998f19d05297a5288a9666f2c3f53aed6d9)
- release [`2210cfe`](https://github.com/ImageMagick/ImageMagick6/commit/2210cfeabf7630967b62a5be8e49c07dbd465542)

## [6.9.13-62](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-61...6.9.13-62) - 2026-12-06

### Merged

- build(deps): bump the codeql-action group across 1 directory with 2 updates [`#500`](https://github.com/ImageMagick/ImageMagick6/pull/500)
- build(deps): bump the codeql-action group across 1 directory with 2 updates [`#498`](https://github.com/ImageMagick/ImageMagick6/pull/498)
- build(deps): bump msys2/setup-msys2 from 2.33.0 to 2.34.0 [`#499`](https://github.com/ImageMagick/ImageMagick6/pull/499)
- build(deps): bump actions/create-github-app-token from 3.3.0 to 3.4.0 [`#493`](https://github.com/ImageMagick/ImageMagick6/pull/493)

### Commits

- beta release [`f6dee43`](https://github.com/ImageMagick/ImageMagick6/commit/f6dee43b7fbdb4aa2640312f1b76de0473470679)
- Cosmetic. [`2a5b44e`](https://github.com/ImageMagick/ImageMagick6/commit/2a5b44e401206ca11010f54e3fc539a4dce0b9eb)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vv46-hfqg-834x [`fc420d2`](https://github.com/ImageMagick/ImageMagick6/commit/fc420d2c38f7aac68199c198d28cf1dfe9b442cf)
- always acquire mutex before reading or initializing the semaphore pointer [`cd3cb49`](https://github.com/ImageMagick/ImageMagick6/commit/cd3cb49a7b10ee129a81edc110d4759a1d3cc234)
- add TEXT to the code policy [`3ffabc9`](https://github.com/ImageMagick/ImageMagick6/commit/3ffabc9c52bea50f2734f58e2ef798ce9abfc2c1)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4245-c586-mpqr [`5f37bef`](https://github.com/ImageMagick/ImageMagick6/commit/5f37bef65d0477681200ee09aafe5a358d551dc4)
- cosmetic [`e3182b5`](https://github.com/ImageMagick/ImageMagick6/commit/e3182b567151b7f931f9435345a2e54006d3999d)
- https://github.com/ImageMagick/ImageMagick/issues/9124 [`904f9c0`](https://github.com/ImageMagick/ImageMagick6/commit/904f9c05f520dbc9d1bc8f0ffc2f48377b96715b)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8gq7-vwh9-5pj8 & https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8xj8-jg2m-c6p7 [`bb80d98`](https://github.com/ImageMagick/ImageMagick6/commit/bb80d986d8deffa44f39c082a5c9f15f4dc9f371)
- https://github.com/ImageMagick/ImageMagick/pull/9129 [`37961aa`](https://github.com/ImageMagick/ImageMagick6/commit/37961aa8e04593e2a17469b7b28d51e64812fc55)
- No longer sign our Windows binaries. [`86b41f3`](https://github.com/ImageMagick/ImageMagick6/commit/86b41f3922e2a9ae50f6749eabd742bac0ae3cf7)
- https://github.com/ImageMagick/ImageMagick/issues/9133 [`ebe626b`](https://github.com/ImageMagick/ImageMagick6/commit/ebe626b0a8c80fcdd0fa388a595579a92666261a)
- https://github.com/ImageMagick/ImageMagick/issues/9132 [`0b75c61`](https://github.com/ImageMagick/ImageMagick6/commit/0b75c616bc5a4695946cd0085c22ac34c3942db1)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-mgx5-6pwr-j4wc [`29501bb`](https://github.com/ImageMagick/ImageMagick6/commit/29501bbe8b146cd14eece27523509940d993bf85)
- Backport patch for https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-c764-55gw-gj6c [`4204f71`](https://github.com/ImageMagick/ImageMagick6/commit/4204f719015ce6f7e9ddf03b1c23d5445706a83c)
- https://github.com/ImageMagick/ImageMagick/issues/9145 [`1715b3a`](https://github.com/ImageMagick/ImageMagick6/commit/1715b3a118ecc45b4efe0685d05e153f41aa5bb2)
- https://github.com/ImageMagick/ImageMagick/issues/9146 [`99f5448`](https://github.com/ImageMagick/ImageMagick6/commit/99f5448522c86493a3191c908c6aac399b4eecc2)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qwpw-qfw4-242f [`f2eb164`](https://github.com/ImageMagick/ImageMagick6/commit/f2eb164d6c8269b35abf0d97d51454ec898e867e)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qwpw-qfw4-242 [`d14a085`](https://github.com/ImageMagick/ImageMagick6/commit/d14a085c8b409b7c6aac504dfe3e7c754244cdc3)
- take ImageMagick offline temporarly for maintenance [`fac1b2e`](https://github.com/ImageMagick/ImageMagick6/commit/fac1b2e9028c044008b5ca9d3bd6b26ddb2a3cd7)
- Corrected return value and fixed memory leak. [`0cc452a`](https://github.com/ImageMagick/ImageMagick6/commit/0cc452af1c1c2cd45259da9ba56ae2a8654b74e3)
- Corrected patch for: https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-gr4q-6v79-qj3g [`e830dbd`](https://github.com/ImageMagick/ImageMagick6/commit/e830dbd2b451198aeefdbae0a5e3afbd1f12705a)
- Updated the windows dependencies. [`f70a3e8`](https://github.com/ImageMagick/ImageMagick6/commit/f70a3e8152b31a07b72ef8aa58aa126f92865b9c)
- Make sure we set magick_module in the heic coder (#492). [`6b33852`](https://github.com/ImageMagick/ImageMagick6/commit/6b338529be2cc57ef57b809b348c92d65573322b)
- Updated unit tests. [`6d18cd0`](https://github.com/ImageMagick/ImageMagick6/commit/6d18cd01b4c613dfd42d27d66580a8e1b8475282)
- add AI & EPS to coder policy [`6f9f310`](https://github.com/ImageMagick/ImageMagick6/commit/6f9f310c5577530a6d326b28ca06ee50540da288)
- Fix race condition when an environment value changes on Windows between calls. [`1b9ae4a`](https://github.com/ImageMagick/ImageMagick6/commit/1b9ae4a41b598e554b1e25eee7258973b10b469f)
- Fixes for https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-mf84-8w53-2f2c. [`73e255a`](https://github.com/ImageMagick/ImageMagick6/commit/73e255a54760ffcdf5984e93801d7feba0ba7a0e)
- ClipPixelCacheNexus() and MaskPixelCacheNexus() no longer leak memory [`4e34633`](https://github.com/ImageMagick/ImageMagick6/commit/4e346336b6077e81427667c995b072ec63ce9ec9)
- mention unix sockets [`2be0b90`](https://github.com/ImageMagick/ImageMagick6/commit/2be0b90e2337c4c870f9b922f4f8bdf8bc157b87)
- https://github.com/ImageMagick/ImageMagick/issues/9143 [`f1f27df`](https://github.com/ImageMagick/ImageMagick6/commit/f1f27dfd9b23329f986c18c5ca4f0512da31c881)
- every failure path sets errno ENOMEM instead of returning silently [`c76b189`](https://github.com/ImageMagick/ImageMagick6/commit/c76b189aba3f037f2eef3d6a16136208f094512e)
- cap read & write to 4GB [`81534bc`](https://github.com/ImageMagick/ImageMagick6/commit/81534bcd14eb909a2d3a15c1b33f287b2a7027c4)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4952-2pjg-h8h8 [`444a360`](https://github.com/ImageMagick/ImageMagick6/commit/444a360366090b0c11dfc01ed9ce277480f4c702)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-2f4j-mw5x-pwj5 [`9761554`](https://github.com/ImageMagick/ImageMagick6/commit/976155471c9855e40b3e103086e686e9a5275335)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-xvrf-w5wx-j4q8 [`b54008a`](https://github.com/ImageMagick/ImageMagick6/commit/b54008ac011d631625d4f7ed97ac78c824ae86ac)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-fhgm-cvxq-2mrx [`2e4e395`](https://github.com/ImageMagick/ImageMagick6/commit/2e4e3957854bf759ffabfb264438e6773a765d31)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qcxq-qcc7-c3v2 [`69ff4ae`](https://github.com/ImageMagick/ImageMagick6/commit/69ff4ae90f4038651e6c0def2734ba31c5a3f3f0)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5gg9-p566-q4cg [`5847253`](https://github.com/ImageMagick/ImageMagick6/commit/584725361f7a5fbc3e60c1c158848a00bf0da967)
- Updated the Windows dependencies. [`c9309cd`](https://github.com/ImageMagick/ImageMagick6/commit/c9309cdbac0db02e46a3c9aa856994f7480038b0)
- Updated configure. [`7dba8ac`](https://github.com/ImageMagick/ImageMagick6/commit/7dba8ac393d5026f07f2b46e2dd0091aa43f3af6)
- release [`8e3124d`](https://github.com/ImageMagick/ImageMagick6/commit/8e3124d99dc35e4912c22c571f1b9807d3b3324d)

## [6.9.13-61](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-60...6.9.13-61) - 2026-11-16

### Merged

- build(deps): bump the codeql-action group across 1 directory with 2 updates [`#489`](https://github.com/ImageMagick/ImageMagick6/pull/489)

### Commits

- beta release [`8d4fc8e`](https://github.com/ImageMagick/ImageMagick6/commit/8d4fc8ed949f6a5d9cd581a0bd1789882f85b2c3)
- Updated configure. [`cb0250b`](https://github.com/ImageMagick/ImageMagick6/commit/cb0250b9d46f4aed2dc9ef6d2772ad85ada8a276)
- cosmetic [`aab0c7e`](https://github.com/ImageMagick/ImageMagick6/commit/aab0c7e57e2d418322a4c5b1eca70392620a2ac5)
- https://github.com/ImageMagick/ImageMagick/issues/9078 [`ec3d43b`](https://github.com/ImageMagick/ImageMagick6/commit/ec3d43b6bdad0fee8fc8a4c4145b59c40ac05808)
- https://github.com/ImageMagick/ImageMagick/issues/9079 [`f2085b2`](https://github.com/ImageMagick/ImageMagick6/commit/f2085b2265faaab31150edd0611d61592342bb00)
- latest  automake updates [`a025477`](https://github.com/ImageMagick/ImageMagick6/commit/a0254771818fb9227a50c239fd8c28d5fa3551ed)
- https://github.com/ImageMagick/ImageMagick/issues/9079 [`db5ac21`](https://github.com/ImageMagick/ImageMagick6/commit/db5ac21deb2ab444b60c14424f4667a552cc258c)
- check for if texture image is NULL [`7481337`](https://github.com/ImageMagick/ImageMagick6/commit/748133742dc2ec327efa15a25c04c6cd323bb652)
- https://github.com/ImageMagick/ImageMagick/issues/9093 [`68d2eb1`](https://github.com/ImageMagick/ImageMagick6/commit/68d2eb13bf704ee52c1830f024440e110c769eb8)
- https://github.com/ImageMagick/ImageMagick/pull/9096 [`6819224`](https://github.com/ImageMagick/ImageMagick6/commit/6819224533d2ad9913b1cd4391c202758a0d02d5)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-v56x-r6p7-8v88 [`0da9262`](https://github.com/ImageMagick/ImageMagick6/commit/0da92629bf81b347a3e576ed1221c5ca6bd5c3a0)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-w85x-jcrh-64rr [`66f6f3c`](https://github.com/ImageMagick/ImageMagick6/commit/66f6f3c321789dea1cfab226b12fd4c87d628780)
- Make sure we set the name of the profile when reading a gif (#487). [`a931779`](https://github.com/ImageMagick/ImageMagick6/commit/a931779376afa59f72d58a537369ce07ed7e2f07)
- Updated the dependencies. [`263666d`](https://github.com/ImageMagick/ImageMagick6/commit/263666d09e0bdcd7396458dba0ef3fe7c8986299)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vf87-6hhw-9hcj [`74d878d`](https://github.com/ImageMagick/ImageMagick6/commit/74d878d72d8b31e83defadbfcb8894f4ff415244)
- slight optimization [`75539d0`](https://github.com/ImageMagick/ImageMagick6/commit/75539d07bcb831306146696825d462648a154903)
- https://github.com/ImageMagick/ImageMagick/pull/9101 [`da7abb8`](https://github.com/ImageMagick/ImageMagick6/commit/da7abb81eee757c12198fa7ad2021f0370671bb1)
- https://github.com/ImageMagick/ImageMagick/issues/9102 [`be4d914`](https://github.com/ImageMagick/ImageMagick6/commit/be4d9148697c4a0f39fd03e2442f6bea25220cde)
- add an example coder policy [`8cb4cfb`](https://github.com/ImageMagick/ImageMagick6/commit/8cb4cfba5ed4f7751ba5a03eb60c67f6ae7af50c)
- clarify [`235efc2`](https://github.com/ImageMagick/ImageMagick6/commit/235efc260f728935c374091f0d7c5eadf5331d18)
- cosmetic [`fe9f96f`](https://github.com/ImageMagick/ImageMagick6/commit/fe9f96ff2daf0c988367baeb77ab127d5a3c1f98)
- cosmetic [`bcf1daa`](https://github.com/ImageMagick/ImageMagick6/commit/bcf1daa108b6a0a7d5c558dac385bc50ef3ee334)
- latest autoconf/automake updates [`7003bbc`](https://github.com/ImageMagick/ImageMagick6/commit/7003bbc496667b1224cb97f824138878e0c1effc)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-c8x7-2x5c-m4gv [`ef38044`](https://github.com/ImageMagick/ImageMagick6/commit/ef380441daf80563da7c82b4eedd27121ffee33d)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-wv7h-c62j-8wfx [`316934e`](https://github.com/ImageMagick/ImageMagick6/commit/316934ec4feb9c8bae89d4aee0f8174ef02653a5)
- https://github.com/ImageMagick/ImageMagick/pull/9109 [`e1f1d95`](https://github.com/ImageMagick/ImageMagick6/commit/e1f1d95b461147c0eb533bb14c42c1d0d93f7edf)
- https://github.com/ImageMagick/ImageMagick/issues/9111 [`df5bc4c`](https://github.com/ImageMagick/ImageMagick6/commit/df5bc4c6097a9162450960baad2fa16e775e161a)
- https://github.com/ImageMagick/ImageMagick/pull/9112/ [`70e88a4`](https://github.com/ImageMagick/ImageMagick6/commit/70e88a4019a30b55dc1a3cdaefb1b1109742c284)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-mqmh-65w8-fgjp [`be5fbbf`](https://github.com/ImageMagick/ImageMagick6/commit/be5fbbfd718c7100accbb8934b5e426db455f99e)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-949m-6h6h-4gj2 [`9d27c0d`](https://github.com/ImageMagick/ImageMagick6/commit/9d27c0d5e6b9908c45c537e1e033f3bda050a61c)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8c8r-vjh3-j578 [`eed7122`](https://github.com/ImageMagick/ImageMagick6/commit/eed71226b4e65588639f7fbdbc8c1a17d5cb59a1)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-p5vf-jpj8-mmhm [`3d6deef`](https://github.com/ImageMagick/ImageMagick6/commit/3d6deef487f1d9c6704f4aac91a3e7d8077505d8)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-cf7p-m88c-h9jh [`3ce3906`](https://github.com/ImageMagick/ImageMagick6/commit/3ce39062ca23297b4389b41e0c7e3f665dc689f3)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-rm4h-gcc3-55wx [`d68539d`](https://github.com/ImageMagick/ImageMagick6/commit/d68539dfdb5a84f34e1a250f48e548e06da6c33a)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-j4x4-q2rm-qxjf [`60e4f31`](https://github.com/ImageMagick/ImageMagick6/commit/60e4f314c94d91d89fd3d8fa1d93ed85d6e318f1)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6r6f-x5h8-fw8h [`ce8cb3e`](https://github.com/ImageMagick/ImageMagick6/commit/ce8cb3e49d5d3cca8084641f07ed12a9bcb42917)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-f965-fvcw-9vhf [`b94bffb`](https://github.com/ImageMagick/ImageMagick6/commit/b94bffbe1bf401d833ae93dfe070e33859225607)
- https://github.com/ImageMagick/ImageMagick/issues/9115 [`ec4166b`](https://github.com/ImageMagick/ImageMagick6/commit/ec4166be2cb49e16c9db17fdb87d814669b626b7)
- eliminate compiler exception [`456935c`](https://github.com/ImageMagick/ImageMagick6/commit/456935cd256f1211ecf4402e140f65845744f778)
- sanitize colon [`c6620a1`](https://github.com/ImageMagick/ImageMagick6/commit/c6620a1d4fe7161800dc7b03b5946cc1f933ece8)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6r6f-x5h8-fw8h [`45f416c`](https://github.com/ImageMagick/ImageMagick6/commit/45f416c1e5d88ee70a90715b6f3672f20b1694b9)
- revert [`ddbfaaf`](https://github.com/ImageMagick/ImageMagick6/commit/ddbfaaf77239de25a20008b590e45e2b31ce79cd)
- https://github.com/ImageMagick/ImageMagick/issues/9115 [`f784d4d`](https://github.com/ImageMagick/ImageMagick6/commit/f784d4d5f6e1eaadc90ba8fe792e809525884557)
- Correct size check to prevent an heap buffer over-write (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-rqg8-7wq4-54hj) [`1cea048`](https://github.com/ImageMagick/ImageMagick6/commit/1cea048cf207d2dc5e71763836ac57a144091789)
- Added extra checks to prevent an infinite loop when using -rotational-blur (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-h5qr-j3rh-p38h) [`1a60d88`](https://github.com/ImageMagick/ImageMagick6/commit/1a60d88ac76739da7e3c7c6b816d65b9ac85123a)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-58v3-cmwm-hj3w [`aad014b`](https://github.com/ImageMagick/ImageMagick6/commit/aad014ba953c244f1064b505ffdb1c929763f407)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5c63-85hh-8vpj [`2f51045`](https://github.com/ImageMagick/ImageMagick6/commit/2f510458b5c91753fdd84352fde77757db8731ff)
- Fixed possible out of bounds write in ShearRotateImage (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8xm2-q8hq-m68q) [`06d623e`](https://github.com/ImageMagick/ImageMagick6/commit/06d623e7db477f5f6d9fb1b1e5032cacbeadcef3)
- Correct checks in various drawing operations that could cause a null pointer dereference or heap buffer over-read (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6rm4-qg7h-vvc4) [`948b639`](https://github.com/ImageMagick/ImageMagick6/commit/948b6399fa8c9aad5cc7c124a8500f87cb254bc6)
- Added missing check for the component_size in the PICT decoder (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4jg2-g974-7w79) [`10c547b`](https://github.com/ImageMagick/ImageMagick6/commit/10c547bdd4265221cb5ca1fff991c4b5a5db3046)
- Use the correct depth value when encoding a DPX image (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4jg2-g974-7w79) [`0b30bcc`](https://github.com/ImageMagick/ImageMagick6/commit/0b30bccdbb0a2d8909cc9861b1e99276b283a97d)
- Added missing overflow checks (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4cmr-g39q-mh38) [`94949f8`](https://github.com/ImageMagick/ImageMagick6/commit/94949f801271bb80e793f1d82c699a4e2300f698)
- Another fix for https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6rm4-qg7h-vvc4. [`b896f63`](https://github.com/ImageMagick/ImageMagick6/commit/b896f6370a66a136fbacdce2ad101a6cf8681e7c)
- Serialize Graphviz calls in the DOT decoder (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-f3r8-89f9-mx43) [`f98c6b8`](https://github.com/ImageMagick/ImageMagick6/commit/f98c6b84f57e5dc7d429b953535d23e762f3a92e)
- set jbig maxsize to width/height resource limits [`ce76241`](https://github.com/ImageMagick/ImageMagick6/commit/ce7624119fa3e33d8967179acf79217ee1a1580e)
- Preserve the same key instead of replacing it in the splay tree (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-cvrx-j29f-c5q9) [`49ba69a`](https://github.com/ImageMagick/ImageMagick6/commit/49ba69ac1aba73e3aad1cf230e0ad53715d22294)
- Move node removal in the splay tree to a single method. [`4a8eb35`](https://github.com/ImageMagick/ImageMagick6/commit/4a8eb35ef254c4d5a02721b125fe17d72f5ab828)
- Fix dangling splay-tree iterator after node removal (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-cvrx-j29f-c5q9) [`2d81e4a`](https://github.com/ImageMagick/ImageMagick6/commit/2d81e4aef75ea42a5de27137c914315135d0f946)
- Perform the null checks inside a lock instead (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-cvrx-j29f-c5q9) [`ec42905`](https://github.com/ImageMagick/ImageMagick6/commit/ec42905c91b23e24f39300472935210f7b423c8d)
- Correct allocation of number of threads (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-wp55-fj9p-xx9q) [`10c55d4`](https://github.com/ImageMagick/ImageMagick6/commit/10c55d4c78edf88509b08344997a9594f9004ec3)
- Correct the patch for https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-cvrx-j29f-c5q9 that causes a crash when the value in a splay tree owns the key. [`06dee9e`](https://github.com/ImageMagick/ImageMagick6/commit/06dee9eefe09f6172e0b6672cef4be5f663c23e5)
- Correct extent calculation (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qw9c-mq27-w844) [`75e9cf7`](https://github.com/ImageMagick/ImageMagick6/commit/75e9cf7f398013e082d8ee1bab9d9c747c8c6a0a)
- potentially strip multiple newlines when reading a string [`dfffe25`](https://github.com/ImageMagick/ImageMagick6/commit/dfffe25c685ba9256d961a1b9aeb148da6ae62ee)
- use MAGICK namespace [`0017101`](https://github.com/ImageMagick/ImageMagick6/commit/00171017f6c65d91d773585f25462ca1954f7ee8)
- eliminate the extra lseek() syscall on every disk cache stripe [`5b6d486`](https://github.com/ImageMagick/ImageMagick6/commit/5b6d486734352f6f20ea9e6c3d61e9e42132457f)
- fix a relative-path bug when checking whether expanded entries are directories [`c03298d`](https://github.com/ImageMagick/ImageMagick6/commit/c03298d7da84858ad565fb37582b410fc29cd2a4)
- don't reorder the policy linked list [`42ed289`](https://github.com/ImageMagick/ImageMagick6/commit/42ed289d8f3bbbe6857d754fef68872ec4543609)
- replaced the invalid pthread_mutex_settype call with the standard POSIX function pthread_mutexattr_settype [`21ad80c`](https://github.com/ImageMagick/ImageMagick6/commit/21ad80c1908bf907efba5c34cb44ff7376fdb14b)
- Another case for https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qw9c-mq27-w844. [`9d52b47`](https://github.com/ImageMagick/ImageMagick6/commit/9d52b4715fc5236dbce17d36328be72073bba0ce)
- otential infinite loop in ParseEntities() [`e66826a`](https://github.com/ImageMagick/ImageMagick6/commit/e66826aead21e7dd958bf4e8ce418b165c52418b)
- exit gracefully if the forward or inverse plan fail [`5ea04a9`](https://github.com/ImageMagick/ImageMagick6/commit/5ea04a92a48215f69ee33f4ac9452cf24480ec0a)
- Updated the dependencies. [`89e32bb`](https://github.com/ImageMagick/ImageMagick6/commit/89e32bb46f436de4410283b76bb773a52801e6b2)
- revert until after the release [`8b5646a`](https://github.com/ImageMagick/ImageMagick6/commit/8b5646a87d276b03d5b35aee8979e8676ddc682c)
- release [`f99974d`](https://github.com/ImageMagick/ImageMagick6/commit/f99974d56148fa16fe88c1b38e12921429f9c5f8)

## [6.9.13-60](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-59...6.9.13-60) - 2026-10-31

### Merged

- build(deps): bump the codeql-action group with 2 updates [`#480`](https://github.com/ImageMagick/ImageMagick6/pull/480)
- build(deps): bump the codeql-action group with 2 updates [`#476`](https://github.com/ImageMagick/ImageMagick6/pull/476)
- build(deps): bump actions/create-github-app-token from 3.2.0 to 3.3.0 [`#475`](https://github.com/ImageMagick/ImageMagick6/pull/475)
- build(deps): bump the codeql-action group with 2 updates [`#474`](https://github.com/ImageMagick/ImageMagick6/pull/474)
- build(deps): bump actions/upload-artifact from 7.0.1 to 7.0.2 [`#473`](https://github.com/ImageMagick/ImageMagick6/pull/473)
- build(deps): bump actions/download-artifact from 8.0.1 to 8.0.2 [`#472`](https://github.com/ImageMagick/ImageMagick6/pull/472)

### Commits

- beta release [`55a9e06`](https://github.com/ImageMagick/ImageMagick6/commit/55a9e06fb1817f0ea36e62f79077df4ee83b4fb5)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-gr4q-6v79-qj3g [`d267cf0`](https://github.com/ImageMagick/ImageMagick6/commit/d267cf0c290e3364316dd7f5710db5449539a240)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pp97-v3gv-9vh4 [`b8e2595`](https://github.com/ImageMagick/ImageMagick6/commit/b8e2595bde80ef9a0e1dc743a4dfbba55e08751c)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pp97-v3gv-9vh4 [`0722e0b`](https://github.com/ImageMagick/ImageMagick6/commit/0722e0b3b48036fd9d6d8e7c85e3708b1fed4536)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pp97-v3gv-9vh4 [`ad94b1f`](https://github.com/ImageMagick/ImageMagick6/commit/ad94b1f71337425df70801eda32759ed3c3333d5)
- set reasonable max profile size [`2ccce40`](https://github.com/ImageMagick/ImageMagick6/commit/2ccce402668e0afa82e78abf202b3742f7230aa8)
- track parse entity exceptions [`589fa07`](https://github.com/ImageMagick/ImageMagick6/commit/589fa073175c986dc086b2b55b01dd54133b906f)
- throw proper exception when profile exceeds maximum [`9f8ff44`](https://github.com/ImageMagick/ImageMagick6/commit/9f8ff448d9a1b91aa795d469732d827e37bec328)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6xcw-8jvx-wh63 [`0b36d6b`](https://github.com/ImageMagick/ImageMagick6/commit/0b36d6bafb58eea8f288c456d4bfac40dc9cda90)
- buffer clone nexus [`4e807b1`](https://github.com/ImageMagick/ImageMagick6/commit/4e807b12b89459f14b3498a6331aa02fcebbac6f)
- https://github.com/ImageMagick/ImageMagick/pull/9042 [`90af4bf`](https://github.com/ImageMagick/ImageMagick6/commit/90af4bfe6f37acf365bb1625f1a7a8e263edb99a)
- https://github.com/ImageMagick/ImageMagick/issues/9040 [`5978461`](https://github.com/ImageMagick/ImageMagick6/commit/59784614872608792d821cb7bedb08b704a703a4)
- https://github.com/ImageMagick/ImageMagick/issues/9039 [`5c0033f`](https://github.com/ImageMagick/ImageMagick6/commit/5c0033fe8ed12754bcd8bc4a7d9ad5d472426d11)
- https://github.com/ImageMagick/ImageMagick/issues/9038 [`0a2cea1`](https://github.com/ImageMagick/ImageMagick6/commit/0a2cea1d61e4d47fd3af38b3aaf50d20820787b7)
- https://github.com/ImageMagick/ImageMagick/issues/9037 [`bfdada4`](https://github.com/ImageMagick/ImageMagick6/commit/bfdada40b0adde83d565ff464e450247b6e2559b)
- https://github.com/ImageMagick/ImageMagick/issues/9036 [`078c6f1`](https://github.com/ImageMagick/ImageMagick6/commit/078c6f14454119ba50d6aebc0a4d975868edbaf5)
- cosmetic [`70fc392`](https://github.com/ImageMagick/ImageMagick6/commit/70fc39266821b323f94658c91649c6dfb88f7155)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-3pf7-cjfr-3fpq [`79af8a0`](https://github.com/ImageMagick/ImageMagick6/commit/79af8a0fe97e7090ce0d4543c0751c3c97e33ccd)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-2pc3-3339-3qc9 [`d322b29`](https://github.com/ImageMagick/ImageMagick6/commit/d322b2997f2e706cfaf0611c5bfa454fe9fed8ac)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-m9p2-wqc3-mj22 [`bc04156`](https://github.com/ImageMagick/ImageMagick6/commit/bc041563cbef5249b5e573c9fb0b1fa3deae3266)
- https://github.com/ImageMagick/ImageMagick/issues/9053 [`d5b044d`](https://github.com/ImageMagick/ImageMagick6/commit/d5b044d11d871a57388fec86a76c0aae88b58e6f)
- Added a check for empty profiles. [`bc7aa0d`](https://github.com/ImageMagick/ImageMagick6/commit/bc7aa0d90328b34aff5812026090d71f4ac89ea2)
- Added new security option that can be used to limit the number of profiles an image can have (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-xvqp-rcj6-3h2q) [`7acbf6a`](https://github.com/ImageMagick/ImageMagick6/commit/7acbf6afd57c447581aeeed424c9ae2757b8aa0b)
- Also use the policy check. [`ce13897`](https://github.com/ImageMagick/ImageMagick6/commit/ce1389705a7b80322f4eefd7d9776bd65f2bb332)
- Set the minimum limit to 1. [`df3c0b7`](https://github.com/ImageMagick/ImageMagick6/commit/df3c0b72b4e643e90a5a6e0642c6be42855e9fe6)
- Correct the return value. [`0b09216`](https://github.com/ImageMagick/ImageMagick6/commit/0b092160dabec1619755a948165dd4c6ee89c71b)
- Check the number of profiles that will be added against the security policy. [`b1ce9cc`](https://github.com/ImageMagick/ImageMagick6/commit/b1ce9cc6f26d2658d5a3ff737767834cf309373e)
- protect against too many profiles [`4424024`](https://github.com/ImageMagick/ImageMagick6/commit/44240241501f1a975ab855726228d49ef7d73d7e)
- Added new method to sanitize filenames and use that for https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-2pc3-3339-3qc9. [`223d63a`](https://github.com/ImageMagick/ImageMagick6/commit/223d63a3752f0b9961def17f91dff186f99862a0)
- Backport GHSA-2vwg-3g4g-qprm. [`c34476c`](https://github.com/ImageMagick/ImageMagick6/commit/c34476c0c789c31a7bff7765a5a7569cbde33eb1)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-q66g-3m63-78mh [`712e523`](https://github.com/ImageMagick/ImageMagick6/commit/712e523e7f746d35c963b78555e1c24364a9426e)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-p58q-7cv7-7w3m [`5436efb`](https://github.com/ImageMagick/ImageMagick6/commit/5436efbcf718652ffbeca639b31a9ab37fcc86ff)
- https://github.com/ImageMagick/ImageMagick/issues/9059 [`ff3f7b1`](https://github.com/ImageMagick/ImageMagick6/commit/ff3f7b1399f7fed70d5facb9eb73debeae8b3e89)
- eliminate compile exception [`c84f484`](https://github.com/ImageMagick/ImageMagick6/commit/c84f48498c55c166ea376828af037e7b4f68385c)
- Additional patches for GHSA-2vwg-3g4g-qprm. [`36fafd8`](https://github.com/ImageMagick/ImageMagick6/commit/36fafd8d099d815e2fd2c3c80398458403066169)
- Build fix. [`1180eb8`](https://github.com/ImageMagick/ImageMagick6/commit/1180eb83b8825c8d0ade7f78786b1f9180b71960)
- improve UI/UX [`408ce7f`](https://github.com/ImageMagick/ImageMagick6/commit/408ce7f1720cff598c6bee4579c41850a316cd53)
- revert [`f1e67cf`](https://github.com/ImageMagick/ImageMagick6/commit/f1e67cfb8f3000385689121ba0b2595a85f56511)
- check that columns || rows is not zero [`dd2b072`](https://github.com/ImageMagick/ImageMagick6/commit/dd2b0729f6839218474e91ab08bed8ecd33ebabe)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-m2p5-qpx9-5mx6 [`bff52ba`](https://github.com/ImageMagick/ImageMagick6/commit/bff52bae5761ae3dd602312db3a502d6ac074ee6)
- not needed [`0f243a4`](https://github.com/ImageMagick/ImageMagick6/commit/0f243a40fe0565728535bf68c46fe38151f39068)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-67p3-xhc7-g797 [`df5a446`](https://github.com/ImageMagick/ImageMagick6/commit/df5a4461a2e5d3fa12d290c5c89f9aa369ba95f1)
- https://github.com/ImageMagick/ImageMagick/issues/9069 [`0bfb95a`](https://github.com/ImageMagick/ImageMagick6/commit/0bfb95a7ed4cf14db0f1f025e4dc9b11536db375)
- https://github.com/ImageMagick/ImageMagick/issues/9068 [`ca4887b`](https://github.com/ImageMagick/ImageMagick6/commit/ca4887bf5007efdeaa51a99df82aaf85045cc30e)
- eliminate compiler warning [`36a46a8`](https://github.com/ImageMagick/ImageMagick6/commit/36a46a8400b29e31f0a4ab398e5cd9773b6e9a72)
- https://github.com/ImageMagick/ImageMagick6/issues/481 [`d78bbaf`](https://github.com/ImageMagick/ImageMagick6/commit/d78bbafb05f091f315af8a8700b99e21c7ba144c)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-hg5r-hf2p-g9xq [`3841b35`](https://github.com/ImageMagick/ImageMagick6/commit/3841b35e18b4c0d0a867bfe9f5a96ddfc6abd86f)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5jwm-r7f4-4m53 [`1fbc05e`](https://github.com/ImageMagick/ImageMagick6/commit/1fbc05e20e1fef96729c081eebb2debdb0e126bf)
- Match both slash- and backslash-separated paths and patterns during lexical and canonical path-policy evaluation on Windows (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-hpjv-7vmp-f58w) [`fc85e19`](https://github.com/ImageMagick/ImageMagick6/commit/fc85e19679104a44709ca7cad3d0f586860899d5)
- Updated configure. [`1828086`](https://github.com/ImageMagick/ImageMagick6/commit/1828086870dc1e8d76aae1609aa851c3b04f3a7f)
- Updated the dependencies. [`5ee522a`](https://github.com/ImageMagick/ImageMagick6/commit/5ee522a182693567ce4af8209e23545a2158206e)
- set TCP no delay socket option [`8f60193`](https://github.com/ImageMagick/ImageMagick6/commit/8f601933795293c9cfe81a6dd03e9652dc2d4e7e)
- https://github.com/ImageMagick/ImageMagick/issues/9077 [`bfab619`](https://github.com/ImageMagick/ImageMagick6/commit/bfab6197bf0f4a16d79e9f75bf2368faed77dd30)
- https://github.com/ImageMagick/ImageMagick/pull/9062 [`5855890`](https://github.com/ImageMagick/ImageMagick6/commit/58558900e9147db9ffb23bb80d41a7b6a2e03856)
- Apply fixes from https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pj4h-g4pf-66v3. [`7f05f3a`](https://github.com/ImageMagick/ImageMagick6/commit/7f05f3ae141c57be95aa5b87a19ad8c62ea3552e)
- Also build PerlMagick in the main build. [`17f14a0`](https://github.com/ImageMagick/ImageMagick6/commit/17f14a0697dea3520099eeb8e25e94ec6e9fd5f2)
- Explicitly enable perl [`38d7dc5`](https://github.com/ImageMagick/ImageMagick6/commit/38d7dc5a4da6554aa848a3eb9c14c82aeda2c591)
- Revert changes and build PerlMagick in the daily build. [`065f298`](https://github.com/ImageMagick/ImageMagick6/commit/065f298cde8692fe528abf18430c566ec64311cf)
- Fixed PerlMagick unit tests. [`741e2fd`](https://github.com/ImageMagick/ImageMagick6/commit/741e2fd600a848f15c8f73dcaa864450337c5f7d)
- Backport changes of https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5v9f-r478-x7vx. [`a52bacc`](https://github.com/ImageMagick/ImageMagick6/commit/a52bacc188ea6019729c09393bd430df7e196e02)
- Also create a StrictReadInlineImage implementation (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-h9f8-qmvx-p39m) [`42a75bb`](https://github.com/ImageMagick/ImageMagick6/commit/42a75bb8b9fbfcfcd5cdf1f12632d86dd0263a67)
- more conservative coder depth [`a902628`](https://github.com/ImageMagick/ImageMagick6/commit/a9026281af0d0794f9e033fc725d19f925736e22)
- Updated configure. [`f053637`](https://github.com/ImageMagick/ImageMagick6/commit/f05363704bb2837a3b61f8131c59f35bd9677bf9)
- Updated the dependencies. [`1720d74`](https://github.com/ImageMagick/ImageMagick6/commit/1720d743c056a57a67a96af42b821ad1b398744a)
- Switch to macos-15. [`77aa1f6`](https://github.com/ImageMagick/ImageMagick6/commit/77aa1f698c7dfbbcdeea007ee2a84a3088694485)
- release [`c1d0383`](https://github.com/ImageMagick/ImageMagick6/commit/c1d0383b7212ec8bf9c15a1c32b6f6620015239a)

## [6.9.13-59](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-58...6.9.13-59) - 2026-10-14

### Commits

- beta release [`f9e9aae`](https://github.com/ImageMagick/ImageMagick6/commit/f9e9aaed2d4b15ccbdc3d031f7956509b2d35cf2)
- https://github.com/ImageMagick/ImageMagick/issues/9011 [`a44e36f`](https://github.com/ImageMagick/ImageMagick6/commit/a44e36fa1cf16e45e719300609556a04f03245d3)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vmj6-qx38-9gf5 [`f811220`](https://github.com/ImageMagick/ImageMagick6/commit/f8112205a5f210c1115f1e83eb348215939d1903)
- Updated dependencies. [`6bbcbb8`](https://github.com/ImageMagick/ImageMagick6/commit/6bbcbb8658c1e608f4232a8590747243e748795e)
- release [`cc2f611`](https://github.com/ImageMagick/ImageMagick6/commit/cc2f611c8372568f3fc2c8deb5ed808075f20304)

## [6.9.13-58](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-57...6.9.13-58) - 2026-10-10

### Merged

- build(deps): bump msys2/setup-msys2 from 2.32.0 to 2.33.0 [`#471`](https://github.com/ImageMagick/ImageMagick6/pull/471)
- build(deps): bump the codeql-action group across 1 directory with 2 updates [`#470`](https://github.com/ImageMagick/ImageMagick6/pull/470)

### Commits

- beta release [`dc9efb1`](https://github.com/ImageMagick/ImageMagick6/commit/dc9efb14b8d05d29ad41be9e80eee3bdab1b568d)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6p6q-wfrv-ffhh [`26c5253`](https://github.com/ImageMagick/ImageMagick6/commit/26c52536a73ae1056f97de62823e1ce7cafb27dc)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-c2qq-jqw7-q4mx [`31c2db9`](https://github.com/ImageMagick/ImageMagick6/commit/31c2db9159943c15c55b6afa17c352f45f41652f)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-h9g3-4qvr-rx8h [`eaecac3`](https://github.com/ImageMagick/ImageMagick6/commit/eaecac328cab00a42e90c82f80c21ea35de02c98)
- block PDF [`80fba8d`](https://github.com/ImageMagick/ImageMagick6/commit/80fba8de9c05aaa5075dd608acbfb292cb08a145)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5jf2-9gcp-q234 [`29876f3`](https://github.com/ImageMagick/ImageMagick6/commit/29876f3e3febec4a9806ed5936a66f18971ce319)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vm77-q83h-5fhg [`bef5301`](https://github.com/ImageMagick/ImageMagick6/commit/bef53010bd10d8c00b85eb91d18f01c4382356d8)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8ghq-p369-g395 [`41bce65`](https://github.com/ImageMagick/ImageMagick6/commit/41bce657a379675706039b97dffc313806b39d23)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-mqmp-r5jh-jx7w [`c18c5d5`](https://github.com/ImageMagick/ImageMagick6/commit/c18c5d5fb7f1d87ddbe0a02e9d1207c89b24588c)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8w9c-hj38-8pf9 [`f4454af`](https://github.com/ImageMagick/ImageMagick6/commit/f4454af87ec1be4d6a7f4590c55c1accab779b92)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-v9q4-cm37-q2jm [`2516622`](https://github.com/ImageMagick/ImageMagick6/commit/25166220935dc564e7b98f418e3c417a70063a26)
- https://github.com/ImageMagick/ImageMagick/pull/8988 [`9e95f6c`](https://github.com/ImageMagick/ImageMagick6/commit/9e95f6c6dc2976429bac81868b758ed56aece341)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pwpf-8799-94cj [`9b4d4e0`](https://github.com/ImageMagick/ImageMagick6/commit/9b4d4e065a8518ad90d095ea1a91e6f19c008686)
- add pipes security policy [`c98dd9d`](https://github.com/ImageMagick/ImageMagick6/commit/c98dd9d2952ac5169e7bd65bef10f85533f4f31f)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-v5f5-4v9x-p3f2 [`09fe506`](https://github.com/ImageMagick/ImageMagick6/commit/09fe506ea85e6808e50d8902e2fcc13e5b8ffcdb)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-j657-rmv3-4m94 [`118209b`](https://github.com/ImageMagick/ImageMagick6/commit/118209bf0db6024e60a2aac498a6da0bd519aa7d)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qq8x-fq3x-43h4 [`99212a0`](https://github.com/ImageMagick/ImageMagick6/commit/99212a03987a09e7945ff379f06a4f33f673baa2)
- eliminate compiler exception [`632b6e8`](https://github.com/ImageMagick/ImageMagick6/commit/632b6e8cb5873c16c03ea4175eaacc2db93187a1)
- https://github.com/ImageMagick/ImageMagick/pull/8993 [`9381277`](https://github.com/ImageMagick/ImageMagick6/commit/9381277fca664a50dff5eb79e7503f87496f4df5)
- https://github.com/ImageMagick/ImageMagick/issues/8994 [`dfa45bb`](https://github.com/ImageMagick/ImageMagick6/commit/dfa45bb6447c3243b86c47ada9543066058fe101)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-2wwj-grp2-3fp5 [`7ff6df0`](https://github.com/ImageMagick/ImageMagick6/commit/7ff6df0766cf753b78ae1442e3e9051aec989aaa)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-79p5-w6jv-r997 [`eccaa11`](https://github.com/ImageMagick/ImageMagick6/commit/eccaa11abc699cd2096bbc9ff9a10db81fb76956)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vj7g-384h-64fv [`b9e6561`](https://github.com/ImageMagick/ImageMagick6/commit/b9e656143dde9e222cc8a0f2c67ac49b272c9081)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4wfv-467j-fqh9 [`04579d0`](https://github.com/ImageMagick/ImageMagick6/commit/04579d04ae3d53df87af858c5ee7a6e815794a51)
- cosmetic [`a45b7d7`](https://github.com/ImageMagick/ImageMagick6/commit/a45b7d7ed23ee76cfe2df3e300e302d8488b90c8)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-79p5-w6jv-r997 [`36e41d0`](https://github.com/ImageMagick/ImageMagick6/commit/36e41d09001b3650b26d4bce8afff5a2739a70e3)
- increase area limit [`441a5ce`](https://github.com/ImageMagick/ImageMagick6/commit/441a5cea722d445847466c093d9bfe1c57b2f3c3)
- clarify comments [`efa7193`](https://github.com/ImageMagick/ImageMagick6/commit/efa71938575bb78e8ee532582eb0da492d8d44d6)
- cosmetic [`33b8c31`](https://github.com/ImageMagick/ImageMagick6/commit/33b8c31689a062c46b9a132557114354412e2e0d)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-x258-xjqf-6j3f [`249ceda`](https://github.com/ImageMagick/ImageMagick6/commit/249ceda100c543c08fc4431246d9b07f83146425)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-fp46-842c-2v83 [`ebd672d`](https://github.com/ImageMagick/ImageMagick6/commit/ebd672d1966858eb21a5c31afcbc648642e74a14)
- Moved shared logic to a skip a doctype or comment inside xml-tree.c [`f974628`](https://github.com/ImageMagick/ImageMagick6/commit/f974628c5cdc3809830fef50d8e2b11799d02ec2)
- Improved skipping of comments and return a failure when comments or doctype are not terminated. [`22138b4`](https://github.com/ImageMagick/ImageMagick6/commit/22138b48dbea19ebeffc98572c44ac125942d737)
- Fix memory leak when policy parsing stops before append [`7773be3`](https://github.com/ImageMagick/ImageMagick6/commit/7773be36c571c2531bf5695eef6b5a04fddf4d38)
- Stop configuration parsing when an included file fails. [`0ccac1f`](https://github.com/ImageMagick/ImageMagick6/commit/0ccac1fefd335ae7f042d418cb6585181a8258fb)
- Deny authorization when policy configuration fails to load. [`e16617f`](https://github.com/ImageMagick/ImageMagick6/commit/e16617f6e3d55f656070a3fabed2c315fdf93c1b)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-rm4p-xqw3-f45f [`46d9729`](https://github.com/ImageMagick/ImageMagick6/commit/46d9729a1f9387ba779515b06a65ba78c8f5292a)
- https://github.com/ImageMagick/ImageMagick/pull/9006 [`8bdacbe`](https://github.com/ImageMagick/ImageMagick6/commit/8bdacbea8ed74511401e3a6ffbe18ccfe811277d)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-528x-2384-jmxp [`f6a6c3d`](https://github.com/ImageMagick/ImageMagick6/commit/f6a6c3db4f1822fecb9cd95c3f1b75840a1e0fdd)
- don't skip shell characters [`695e15f`](https://github.com/ImageMagick/ImageMagick6/commit/695e15f42cb6ce7f8cdd96a078028452851ec2ac)
- account for backticks [`5466925`](https://github.com/ImageMagick/ImageMagick6/commit/54669251a92e092dd00ee17e9888816e5c4c7d11)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-j2rp-5r6m-f7x8 [`636d571`](https://github.com/ImageMagick/ImageMagick6/commit/636d571ee6e7490ac72f3e9afc3997cc966c8ea7)
- https://github.com/ImageMagick/ImageMagick/issues/9009 [`b9889dc`](https://github.com/ImageMagick/ImageMagick6/commit/b9889dcb804a8c581b2eb845bb373af020acceb0)
- https://github.com/ImageMagick/ImageMagick/issues/9010 [`9d705eb`](https://github.com/ImageMagick/ImageMagick6/commit/9d705eb9f358d9b01cd9c2c3a7bb0d5a780d50cd)
- account for escape [`e87eaa8`](https://github.com/ImageMagick/ImageMagick6/commit/e87eaa8684cb67e0cbf689fb73b387e8fffeae10)
- https://github.com/ImageMagick/ImageMagick/issues/9008 [`f5bf0e2`](https://github.com/ImageMagick/ImageMagick6/commit/f5bf0e2860a00f4bc30d718d1dbd7a10e0ab64ea)
- Updated the dependencies. [`4e415aa`](https://github.com/ImageMagick/ImageMagick6/commit/4e415aa8371ff7294d991d447854e83e2c7ec6b6)
- set client name [`27fde62`](https://github.com/ImageMagick/ImageMagick6/commit/27fde62af1981d6435792ddf76412b2c186b70d5)
- release [`164cda3`](https://github.com/ImageMagick/ImageMagick6/commit/164cda3806739d3a42195b72c165b897a6f310d0)

## [6.9.13-57](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-56...6.9.13-57) - 2026-09-27

### Merged

- build(deps): bump the codeql-action group with 2 updates [`#469`](https://github.com/ImageMagick/ImageMagick6/pull/469)
- build(deps): bump the codeql-action group with 2 updates [`#467`](https://github.com/ImageMagick/ImageMagick6/pull/467)

### Commits

- beta release [`64ba2fd`](https://github.com/ImageMagick/ImageMagick6/commit/64ba2fdb6888825f294705d8123a43b469f5f9f3)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8xmr-6q99-c4x8ase [`a17cfd1`](https://github.com/ImageMagick/ImageMagick6/commit/a17cfd15af1038e3ef179016b41ad88e936b4487)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8x3v-wr32-qqh4 [`9ddc71a`](https://github.com/ImageMagick/ImageMagick6/commit/9ddc71abea5cbe7d18164fa0f0077a105cab514f)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-jjp4-3fwf-393j [`da6022b`](https://github.com/ImageMagick/ImageMagick6/commit/da6022b2efe6cce8a2fd8f9e51188a45a3b9d558)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-9f9w-84g3-vp2c [`0d2544e`](https://github.com/ImageMagick/ImageMagick6/commit/0d2544e641848462e8b469c06cde69d7d77c35c6)
- https://github.com/ImageMagick/ImageMagick/issues/8939 [`29ca2d3`](https://github.com/ImageMagick/ImageMagick6/commit/29ca2d3147283477521ce153381359abe4dc59a6)
- ... [`908188c`](https://github.com/ImageMagick/ImageMagick6/commit/908188c60b2242ee24c7a7ebedff5169e982755d)
- check for '&gt;' terminator on DOCTYPE [`f65b32d`](https://github.com/ImageMagick/ImageMagick6/commit/f65b32df377ec27560d620cc538c77fd6cd910b1)
- revert [`acc67a6`](https://github.com/ImageMagick/ImageMagick6/commit/acc67a6d411899ce8b47905241d71b3757b14286)
- improve DOCTYPE block [`7665ff5`](https://github.com/ImageMagick/ImageMagick6/commit/7665ff5142cf3f32d7ca7571bad1cc7870a01c2d)
- more robust DOCTYPE parser [`402ebc5`](https://github.com/ImageMagick/ImageMagick6/commit/402ebc5353e569234908962cbdf451531ff66a57)
- https://github.com/ImageMagick/ImageMagick6/issues/465 [`356841c`](https://github.com/ImageMagick/ImageMagick6/commit/356841c50308fc4cf7544b7143f8808b8361b73f)
- threads heuristic now based on pixel rather than row count [`6c337df`](https://github.com/ImageMagick/ImageMagick6/commit/6c337df98929c16bf0f29133d36aa7d48bac8bd4)
- Update README with ImageMagick 6 end-of-life notice [`31fccc0`](https://github.com/ImageMagick/ImageMagick6/commit/31fccc0c41aac9ba42bd8e453fe075fe2186548d)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-q6h4-6f2h-8hfq [`67e5476`](https://github.com/ImageMagick/ImageMagick6/commit/67e547668bf2f771c12d5ad0070e24e7bb8f2d6e)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-9p7q-63hw-mcr4 [`27e36ca`](https://github.com/ImageMagick/ImageMagick6/commit/27e36ca5cb446664bfc284d28d91fced8887b025)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-f983-243h-9x4r [`3875281`](https://github.com/ImageMagick/ImageMagick6/commit/3875281ca0c5aa67b2bf0454725abf177c706b3b)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-233r-2p53-wqf5 [`c9e9c3a`](https://github.com/ImageMagick/ImageMagick6/commit/c9e9c3a84945d698e8c4e849ec858dc914397181)
- eliminate compiler exception [`1d66807`](https://github.com/ImageMagick/ImageMagick6/commit/1d66807315ef48afca4d1979e0659da89c102f43)
- block file descriptor inheritance [`18c0975`](https://github.com/ImageMagick/ImageMagick6/commit/18c09758295c8480893d337560ef3091fb7e2824)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5j8x-vq8c-vrp9 [`a32215b`](https://github.com/ImageMagick/ImageMagick6/commit/a32215ba7a193f2bc896ba6ed4be4013cc06e22b)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-2fgx-26mg-j4f4 [`c238bc2`](https://github.com/ImageMagick/ImageMagick6/commit/c238bc29c1cfb54aeee97f469344ab0360e0e61f)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vxwm-jfjc-3r4x [`4c3be35`](https://github.com/ImageMagick/ImageMagick6/commit/4c3be350c32863de21aba16480876200a9950589)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-g6p6-3ggg-3w7j [`61024a2`](https://github.com/ImageMagick/ImageMagick6/commit/61024a2677a3c7973a2dd27170877d8e51419473)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-54hm-vrmh-75qj [`11d2af0`](https://github.com/ImageMagick/ImageMagick6/commit/11d2af00a948e9ca2919d9a8684d335a48484094)
- introduce GetShreadPasses() helper method [`91ff94f`](https://github.com/ImageMagick/ImageMagick6/commit/91ff94f16a9f91564244708d41e4ef9e07fa0152)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-9hqg-c52m-2h83 [`9f3556f`](https://github.com/ImageMagick/ImageMagick6/commit/9f3556f26436dcd17f463c4ed5fba4de3d9b1aea)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-m9c7-gf3j-hx6h [`82f7529`](https://github.com/ImageMagick/ImageMagick6/commit/82f752927a552cbba1213b1d023b85e76845774c)
- https://github.com/ImageMagick/ImageMagick/pull/8967 [`b5189f6`](https://github.com/ImageMagick/ImageMagick6/commit/b5189f6758a0ba89ed04c0447eacfa53f6375010)
- https://github.com/ImageMagick/ImageMagick/pull/8966 [`f1301cf`](https://github.com/ImageMagick/ImageMagick6/commit/f1301cf5a33103516b72933c086aaea7f7252f7b)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-j39j-wmxg-j8mv [`966e227`](https://github.com/ImageMagick/ImageMagick6/commit/966e227a1a8b520ea1652e2eb3ca78b08d3206f5)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-xxrx-rjp3-27rj [`acf5247`](https://github.com/ImageMagick/ImageMagick6/commit/acf52477cf05c5ff9c8315d44043589a5190a408)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-rvv7-5mh8-vcfc [`95dc0fd`](https://github.com/ImageMagick/ImageMagick6/commit/95dc0fd21a684bfac2bdb6fb6638c0ab271adbe5)
- revert [`fee3efe`](https://github.com/ImageMagick/ImageMagick6/commit/fee3efee628dc8d5b2bb679161c995ad0f6c66d9)
- Escape the title in the CIP encoder (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-3429-f84m-8qhw) [`30499e6`](https://github.com/ImageMagick/ImageMagick6/commit/30499e67801ee8a0e70817d28b861b8616d72555)
- continue after parsing DOCTYPE [`dde300f`](https://github.com/ImageMagick/ImageMagick6/commit/dde300f7456adef5368d11e2ae742fb0cf56172b)
- Corrected depth check to prevent a stack overflow (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-462x-739v-qvq2) [`c108239`](https://github.com/ImageMagick/ImageMagick6/commit/c10823904b251d07fe79346a7136b0af295d451b)
- https://github.com/ImageMagick/ImageMagick/issues/8969 [`06bd643`](https://github.com/ImageMagick/ImageMagick6/commit/06bd6432664b05e63e2195acc7642dbb019de258)
- https://github.com/ImageMagick/ImageMagick/issues/8968 [`2f1f3b8`](https://github.com/ImageMagick/ImageMagick6/commit/2f1f3b8990155a50dd2e9b411789c3971a823547)
- optimize exception checking [`11f8e02`](https://github.com/ImageMagick/ImageMagick6/commit/11f8e02f2e484961a91cb308d931a877356217e7)
- Updated configure. [`c74fcfc`](https://github.com/ImageMagick/ImageMagick6/commit/c74fcfc01d60120ba7d4ec4548b925b2c2bc22e1)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pmqj-84pr-qc7c [`d4f06dc`](https://github.com/ImageMagick/ImageMagick6/commit/d4f06dcca7ad99d639af85bc347ad9fdfdcec8e2)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-69jx-j2x2-g5w4 [`3e2075f`](https://github.com/ImageMagick/ImageMagick6/commit/3e2075fe4a148ce33e7d749a99898e55a6cad7b5)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-w288-jj5x-hhvp [`a568d69`](https://github.com/ImageMagick/ImageMagick6/commit/a568d698ffb3dd57134fef8e9b64b61f1154a1df)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-w68r-6fmr-cvg4 [`93aa075`](https://github.com/ImageMagick/ImageMagick6/commit/93aa075f0fa5a6ae6a83a63acc7c84283aa6d31b)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-hvwf-wmm6-hvc3 [`5534638`](https://github.com/ImageMagick/ImageMagick6/commit/55346382cebdf5c5fa6c544a7df7ae4910ffb090)
- revert [`1f2eaaf`](https://github.com/ImageMagick/ImageMagick6/commit/1f2eaaf83fc0f980bd453a150127c5eb55fdd880)
- check for vector recursion [`f9a72ad`](https://github.com/ImageMagick/ImageMagick6/commit/f9a72add3df736650d2102d7fc9a3c1c1bbb5c20)
- eliminate compiler warning [`05ee383`](https://github.com/ImageMagick/ImageMagick6/commit/05ee383a60498588ce24b1a6a96eb7d324de05e4)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-h499-883p-vph8 [`9c7c5f9`](https://github.com/ImageMagick/ImageMagick6/commit/9c7c5f9f5fcc9e23f0a8fda830cecfbb3310fbd9)
- Updated the dependencies. [`45439b3`](https://github.com/ImageMagick/ImageMagick6/commit/45439b3fd7ea3e12bfbb94269efe8af51cf78367)
- always check &gt;= max recursion depth [`d86bb3c`](https://github.com/ImageMagick/ImageMagick6/commit/d86bb3c1c0a488d78cca0230d7432fa87bfead80)
- eliminate compiler exception [`2cab82d`](https://github.com/ImageMagick/ImageMagick6/commit/2cab82d707d74862a21914dea4ac60157f48d402)
- return the image [`3e19e95`](https://github.com/ImageMagick/ImageMagick6/commit/3e19e9503de365379036dadcc97dbf935c7decdf)
- update coder depth [`f1ed5ea`](https://github.com/ImageMagick/ImageMagick6/commit/f1ed5ea9e6d71ed4bd52447d7ea7b6b3abab45f1)
- adapt to changes in the autotrace delegate library [`01c97b3`](https://github.com/ImageMagick/ImageMagick6/commit/01c97b329c1e52e87799cadaec9d28af798723c0)
- https://github.com/ImageMagick/ImageMagick/issues/8972 [`59d1d14`](https://github.com/ImageMagick/ImageMagick6/commit/59d1d140c00c3aed0910188677ed6589fdaa1900)
- clarify comments [`6c93b8e`](https://github.com/ImageMagick/ImageMagick6/commit/6c93b8e7ae8df483ab26d440b76ba8248ed35cc8)
- https://github.com/ImageMagick/ImageMagick/pull/8975 [`b4ab0de`](https://github.com/ImageMagick/ImageMagick6/commit/b4ab0de38dcb4be2f9668fd96e07b9d5433c4bfa)
- latest ImageMagick documentation update [`2c757ba`](https://github.com/ImageMagick/ImageMagick6/commit/2c757ba66c150158c4b094a5c86adee137a556c7)
- Updated the dependencies. [`158b390`](https://github.com/ImageMagick/ImageMagick6/commit/158b39030a4011a7112316da53394c660ceafb61)
- Removed unnecessary include to fix the Windows build. [`5d0646e`](https://github.com/ImageMagick/ImageMagick6/commit/5d0646ee42b71ca7545f8765dfd63db449e45281)
- check coder nesting [`8583bad`](https://github.com/ImageMagick/ImageMagick6/commit/8583bad90b0a110c523b930b7bb64afa7518e867)
- eliminate compiler warning [`2584893`](https://github.com/ImageMagick/ImageMagick6/commit/25848938c7d5e0158a002eddbd7cb008fc7a62fd)
- release [`5e22284`](https://github.com/ImageMagick/ImageMagick6/commit/5e22284eaf96976b6d3c7c7f45231a813e4cd774)

## [6.9.13-56](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-55...6.9.13-56) - 2026-09-03

### Merged

- build(deps): bump the codeql-action group with 2 updates [`#466`](https://github.com/ImageMagick/ImageMagick6/pull/466)
- build(deps): bump the codeql-action group with 2 updates [`#463`](https://github.com/ImageMagick/ImageMagick6/pull/463)

### Commits

- beta release [`70f9956`](https://github.com/ImageMagick/ImageMagick6/commit/70f9956d66b9fbacd3495a351ba67b987e7e5f1f)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4gg2-hfgh-6f5c [`1e91833`](https://github.com/ImageMagick/ImageMagick6/commit/1e91833e30a88c104276dcfbc01bb68ac4528514)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-r868-pmwh-fv2c [`ad178e4`](https://github.com/ImageMagick/ImageMagick6/commit/ad178e41fce2afa6be2b91fb4e7f41c4c5448117)
- eliminate compiler exception [`9625680`](https://github.com/ImageMagick/ImageMagick6/commit/9625680bf37338a2bc9c0614eadecbd8351241f2)
- Fixed the policy check for coders (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vcjj-32hg-qpx5) [`ac85c8e`](https://github.com/ImageMagick/ImageMagick6/commit/ac85c8e0a319b1eaf4c3d05d326605f5bae723d6)
- More fixes for https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vcjj-32hg-qpx5. [`c54667b`](https://github.com/ImageMagick/ImageMagick6/commit/c54667bfe605ebdc17c23cb70a26dbe00b338222)
- Corrected the call to CheckPrimitiveExtent to fix the use of uninitialized heap memory (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6xf5-c3jx-rp39) [`bfe0117`](https://github.com/ImageMagick/ImageMagick6/commit/bfe0117fd9742b3970383e000978d64e5e04372d)
- Moved EscapeParenthesis to the ghostscript-private.h header file. [`65370ae`](https://github.com/ImageMagick/ImageMagick6/commit/65370ae883ab22a182588da685073ce6d347d195)
- Escape the labels to prevent code injection (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5rg6-j44q-q892) [`8794897`](https://github.com/ImageMagick/ImageMagick6/commit/879489740daa44dd72e9405b26c845e8aa3d2f53)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qr53-hc3p-fc62 [`49560a1`](https://github.com/ImageMagick/ImageMagick6/commit/49560a1641f72a127e413b9861eca0997fde2b96)
- Added missing include. [`d1f0bf1`](https://github.com/ImageMagick/ImageMagick6/commit/d1f0bf164e3adbe78e9dce3d234cd14be455ed91)
- Whitespace. [`480164f`](https://github.com/ImageMagick/ImageMagick6/commit/480164fba4d14f002fcd864f8b3a8b600124780f)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-89wq-f8f6-2j2v [`4332e26`](https://github.com/ImageMagick/ImageMagick6/commit/4332e26659c849bf126aecb215482de1eed73308)
- Added missing null check to avoid a null pointer dereference (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-92rw-c5mw-27v4) [`3b124bb`](https://github.com/ImageMagick/ImageMagick6/commit/3b124bb81d3c53ec7d2b46f5ea04c00c4b07b9b3)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-3rjr-534c-8v67 [`3e0ff6b`](https://github.com/ImageMagick/ImageMagick6/commit/3e0ff6b63c37844732a4f79700bc58ac5370fa25)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-3rjr-534c-8v67 [`742ee22`](https://github.com/ImageMagick/ImageMagick6/commit/742ee222f6df8e7512755a8939b16b90a034a9a7)
- https://github.com/ImageMagick/ImageMagick/issues/8930 [`649b105`](https://github.com/ImageMagick/ImageMagick6/commit/649b1057bfc1b8bb172f49e21e797a9209dbf538)
- https://github.com/ImageMagick/ImageMagick/issues/8930 [`4399be9`](https://github.com/ImageMagick/ImageMagick6/commit/4399be94d44be9931c7059ba2e38ed66b850a50f)
- https://github.com/ImageMagick/ImageMagick/issues/8930 [`b1ef1bd`](https://github.com/ImageMagick/ImageMagick6/commit/b1ef1bd9cfbddd8b4a26dd3403a3d1f1452edc55)
- only create symbolic link if input file exists [`37453bf`](https://github.com/ImageMagick/ImageMagick6/commit/37453bf331b852b167646cd25d53a6f300fc0d01)
- More fixes for https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-89wq-f8f6-2j2v [`0d76834`](https://github.com/ImageMagick/ImageMagick6/commit/0d768346a13b63e4d791be4b798482abd1e050d5)
- Updated the dependencies. [`70b1450`](https://github.com/ImageMagick/ImageMagick6/commit/70b14503761508857cc4ec08f58dc1ec6bcb2d56)
- More fixes for https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5rg6-j44q-q892. [`d5750d7`](https://github.com/ImageMagick/ImageMagick6/commit/d5750d7309ef5a8cd561430d932a183e4168f484)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-jvjm-9f73-fhpq [`91f4ed7`](https://github.com/ImageMagick/ImageMagick6/commit/91f4ed74a1fd8326ade11a1153de110f22d89aa1)
- check &gt;= limit [`6776cbd`](https://github.com/ImageMagick/ImageMagick6/commit/6776cbdc6156e40a770e2522fbfd5b7f66451df6)
- extra check not needed [`4f5e616`](https://github.com/ImageMagick/ImageMagick6/commit/4f5e61617c7d66f1a94baa73254384dd9827a248)
- revert [`7a77ff9`](https://github.com/ImageMagick/ImageMagick6/commit/7a77ff973b3f55b10e609516df65dae1ddaf2cbc)
- Trim labels to prevent code injection (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-p6j5-2qwh-6486) [`350da10`](https://github.com/ImageMagick/ImageMagick6/commit/350da106fa180fcbc5704d5a89a47e9d0ec7470b)
- release [`2f16e94`](https://github.com/ImageMagick/ImageMagick6/commit/2f16e94c5ecb1256496a20d1ecdcaf53aeb1a4ce)

## [6.9.13-55](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-54...6.9.13-55) - 2026-08-23

### Merged

- build(deps): bump the codeql-action group with 2 updates [`#461`](https://github.com/ImageMagick/ImageMagick6/pull/461)
- build(deps): bump the codeql-action group with 2 updates [`#459`](https://github.com/ImageMagick/ImageMagick6/pull/459)
- build(deps): bump the codeql-action group with 2 updates [`#457`](https://github.com/ImageMagick/ImageMagick6/pull/457)
- build(deps): bump actions/attest from 4.2.1 to 4.2.2 [`#458`](https://github.com/ImageMagick/ImageMagick6/pull/458)
- build(deps): bump the codeql-action group with 2 updates [`#456`](https://github.com/ImageMagick/ImageMagick6/pull/456)
- build(deps): bump actions/attest from 4.2.0 to 4.2.1 [`#454`](https://github.com/ImageMagick/ImageMagick6/pull/454)
- build(deps): bump the codeql-action group across 1 directory with 2 updates [`#452`](https://github.com/ImageMagick/ImageMagick6/pull/452)

### Commits

- beta release [`07795d7`](https://github.com/ImageMagick/ImageMagick6/commit/07795d7d83f4e68755c8a1fe0dfa51bfb9cd879d)
- Patches for https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-99w9-hv66-rfv7. [`e7c22e0`](https://github.com/ImageMagick/ImageMagick6/commit/e7c22e0f547035d5d8890afcacf82f6a553005a8)
- https://github.com/ImageMagick/ImageMagick/issues/8893 [`7aa6970`](https://github.com/ImageMagick/ImageMagick6/commit/7aa6970fedc1ef4dd187c54f41a73771652698f9)
- eliminate compiler exception [`1334159`](https://github.com/ImageMagick/ImageMagick6/commit/13341599944b3867458bae38a76105c9cf4b0c4f)
- check for supported inline image formats [`999a695`](https://github.com/ImageMagick/ImageMagick6/commit/999a6953bd802e709185f8f6e9793aabae9ee8da)
- revert [`8f61c41`](https://github.com/ImageMagick/ImageMagick6/commit/8f61c41eecff0b3151dc18836e612e16c3f3f932)
- fix exception tag [`d755a06`](https://github.com/ImageMagick/ImageMagick6/commit/d755a06586776780ff9e3c992164db97dca20d31)
- revert [`f6a2af9`](https://github.com/ImageMagick/ImageMagick6/commit/f6a2af9b8f2ac1dbc13b27a2167a5a8b9b5eb185)
- correct exception tag [`f68fa10`](https://github.com/ImageMagick/ImageMagick6/commit/f68fa1024c48a16010b4dd80f4c8b47d3a1a2a99)
- deny inline implicit image formats [`d530947`](https://github.com/ImageMagick/ImageMagick6/commit/d5309478f8c189e94f19f75a43d04b97e6b16456)
- eliminate compiler exception [`e160e83`](https://github.com/ImageMagick/ImageMagick6/commit/e160e83fbbad8b8ccd2197c61e0116d5d7f02e87)
- revert [`14e72e5`](https://github.com/ImageMagick/ImageMagick6/commit/14e72e538fede78837b2c45e5eaeac546f99c7bc)
- refactor [`3d4f664`](https://github.com/ImageMagick/ImageMagick6/commit/3d4f66491b943d62885160cb426eefa41eb9e895)
- flip conditional [`45fbed7`](https://github.com/ImageMagick/ImageMagick6/commit/45fbed728a34f26b7f09346dae95615e5962de84)
- refactor [`2b6bda4`](https://github.com/ImageMagick/ImageMagick6/commit/2b6bda4c84fb30e53931b3709831da3b88b60d5e)
- get properties that might exceed 4096 characters [`4116a0b`](https://github.com/ImageMagick/ImageMagick6/commit/4116a0b3df57008831ebe1c128a6be4251658283)
- initialize buffer to null [`4a52f91`](https://github.com/ImageMagick/ImageMagick6/commit/4a52f91f056f5acabad1069520f645a7bdc5e06b)
- revert [`b70bcb2`](https://github.com/ImageMagick/ImageMagick6/commit/b70bcb29a9dd78dc90a7e62ec34859d8619f58af)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-wxw6-98rj-hjfr [`0ca5802`](https://github.com/ImageMagick/ImageMagick6/commit/0ca580238abba18910cfee0fcc3159621fec0dee)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-chf5-8rv9-gjqr [`e006a69`](https://github.com/ImageMagick/ImageMagick6/commit/e006a69e03f3aff34e9a7af90a0793ec6d879b48)
- Apply the fix for GHSA-7rgw-xg25-prjm. [`91cac2d`](https://github.com/ImageMagick/ImageMagick6/commit/91cac2dedb53f993ba8d9f04c072e9711c9f15b4)
- Updated configure. [`cf210ba`](https://github.com/ImageMagick/ImageMagick6/commit/cf210bab85210805fa7d5dc5537e6e5e4bcc4b98)
- latest autoconf/automake update [`3605af6`](https://github.com/ImageMagick/ImageMagick6/commit/3605af6c3de68572a7989adc5d311864f604f4bb)
- https://github.com/ImageMagick/ImageMagick/issues/8890 [`3f345bf`](https://github.com/ImageMagick/ImageMagick6/commit/3f345bfc902bae2ce691278342dd0415e564e6dc)
- Updated the dependencies. [`a08f960`](https://github.com/ImageMagick/ImageMagick6/commit/a08f960794a06fad1813a73703a9701748f98cdb)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-9x6f-98x9-rx6g [`0b47fb7`](https://github.com/ImageMagick/ImageMagick6/commit/0b47fb7e3d5650b2be88fd3a8c15096765970ce3)
- rename() does not work across partitions [`71065f9`](https://github.com/ImageMagick/ImageMagick6/commit/71065f981df17cdc1f07a6e01c21c87985809cec)
- explicitly checks for read() and write() errors [`d3c9b60`](https://github.com/ImageMagick/ImageMagick6/commit/d3c9b606e9f49d7104ada9cfb77e918db49051de)
- earlier check for authorized path [`792bbae`](https://github.com/ImageMagick/ImageMagick6/commit/792bbaeb75bb114127fa47b1475c471d52b7f186)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5m9j-96ff-j6qc [`ed44f0b`](https://github.com/ImageMagick/ImageMagick6/commit/ed44f0ba6e2ab57983a6d030c868d009514dc470)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-3j4w-pvxj-fpjc [`7d8e0eb`](https://github.com/ImageMagick/ImageMagick6/commit/7d8e0eb11804a5ce5322ea317dfd3557cded4e7b)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-x8g2-7r3w-h44p [`aa1b34e`](https://github.com/ImageMagick/ImageMagick6/commit/aa1b34e9941df71a2a722508e060a3d7dd675493)
- Updated the dependencies. [`1447299`](https://github.com/ImageMagick/ImageMagick6/commit/144729997de631fbec18357d432704ade37989cf)
- Correct the media type of the image that is added to the wand. [`a9ba81c`](https://github.com/ImageMagick/ImageMagick6/commit/a9ba81ca038bba84e1bc71c7fe08912be2aadeb4)
- Fixed double free in non cairo builds (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-f2r2-qw7g-3c8x) [`04a4c5b`](https://github.com/ImageMagick/ImageMagick6/commit/04a4c5b89c034cf2c93bb0a10044332d941b4fa5)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4mwf-mggw-29vp [`29f17f3`](https://github.com/ImageMagick/ImageMagick6/commit/29f17f3fe5008fc56f00c1fbc96adf46169db245)
- Don't throw a fatal exception when hitting a recursion depth (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-27m9-54jx-fgvq). [`6ba345f`](https://github.com/ImageMagick/ImageMagick6/commit/6ba345f88a14fcce35c723c231914ae054c4281a)
- Use AcquireCriticalMemory instead. [`8df34a5`](https://github.com/ImageMagick/ImageMagick6/commit/8df34a5f5ca066a9c2e63c244a0ffe88c4f4053c)
- Report errors or return null instead of exiting the process. [`b1af646`](https://github.com/ImageMagick/ImageMagick6/commit/b1af646261d214d0f53e615ab50ce71cc1738281)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4jv7-q6xw-6f4x [`d56cab9`](https://github.com/ImageMagick/ImageMagick6/commit/d56cab9f2253373e57c2e77809ab12abbbbdd680)
- https://github.com/ImageMagick/ImageMagick/issues/8918 [`80b90fe`](https://github.com/ImageMagick/ImageMagick6/commit/80b90fe8de777943ee4e401df364053dc7a83e86)
- use omp_set_max_active_levels on MSYS2 build instead [`58953b5`](https://github.com/ImageMagick/ImageMagick6/commit/58953b59e82f726acb8f6a0961df304ea0de258e)
- latest autoconf/automake updates [`44c58ac`](https://github.com/ImageMagick/ImageMagick6/commit/44c58acad71ea705703baf82744edd73e561b807)
- release [`96c8a2e`](https://github.com/ImageMagick/ImageMagick6/commit/96c8a2e0f7d85639d7232bf02632b2edca707df1)

## [6.9.13-54](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-53...6.9.13-54) - 2026-07-27

### Commits

- beta release [`d01e277`](https://github.com/ImageMagick/ImageMagick6/commit/d01e277161439cccf1a5af05930002f2521ce7f7)
- Updated the dependencies. [`45ed310`](https://github.com/ImageMagick/ImageMagick6/commit/45ed310af22f605b20f17f746d6dd2339a97bf78)
- Removed checks for values from tif_config.h that are not included, libtiff will report errors itself now. [`560f917`](https://github.com/ImageMagick/ImageMagick6/commit/560f9178ce59c8077ad0239e2eca643a8527fdc2)
- Added missing typecast. [`4f9d300`](https://github.com/ImageMagick/ImageMagick6/commit/4f9d300cc2ac0415ae60e3d10e374cf5a96e6a21)
- release [`be4df27`](https://github.com/ImageMagick/ImageMagick6/commit/be4df273c3b828a4566717817ff49490929a11d8)

## [6.9.13-53](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-52...6.9.13-53) - 2026-07-26

### Merged

- build(deps): bump actions/checkout from 7.0.0 to 7.0.1 [`#451`](https://github.com/ImageMagick/ImageMagick6/pull/451)
- build(deps): bump actions/attest from 4.1.1 to 4.2.0 [`#448`](https://github.com/ImageMagick/ImageMagick6/pull/448)
- build(deps): bump github/codeql-action/analyze from 4.37.0 to 4.37.1 [`#450`](https://github.com/ImageMagick/ImageMagick6/pull/450)
- build(deps): bump github/codeql-action/init from 4.37.0 to 4.37.1 [`#449`](https://github.com/ImageMagick/ImageMagick6/pull/449)
- build(deps): bump github/codeql-action/analyze from 4.36.3 to 4.37.0 [`#445`](https://github.com/ImageMagick/ImageMagick6/pull/445)
- build(deps): bump github/codeql-action/init from 4.36.3 to 4.37.0 [`#444`](https://github.com/ImageMagick/ImageMagick6/pull/444)
- build(deps): bump github/codeql-action/analyze from 4.36.2 to 4.36.3 [`#442`](https://github.com/ImageMagick/ImageMagick6/pull/442)
- build(deps): bump github/codeql-action/init from 4.36.2 to 4.36.3 [`#443`](https://github.com/ImageMagick/ImageMagick6/pull/443)

### Commits

- beta release [`943bdcb`](https://github.com/ImageMagick/ImageMagick6/commit/943bdcb7a538c8467be40b9f844f3366c401e9d9)
- normalize AE metric [`21bd3d7`](https://github.com/ImageMagick/ImageMagick6/commit/21bd3d7bd8f454b7434cdd61bd198e54346c2648)
- improve formatting [`618589f`](https://github.com/ImageMagick/ImageMagick6/commit/618589ff4b6472cedd90325bd6cec82c4c27f58d)
- time-of-check to time-of-use check [`49a9144`](https://github.com/ImageMagick/ImageMagick6/commit/49a9144e2c30c33caf34b5c732c786036ec97868)
- relinquish memory in the splay-tree [`e98bfd7`](https://github.com/ImageMagick/ImageMagick6/commit/e98bfd7b07f99f4ecb46debcd735f0f2e0acda5c)
- normalize AE metric [`26e2bb6`](https://github.com/ImageMagick/ImageMagick6/commit/26e2bb67510dd58ea7cbd1ce95d61575aa9dbb25)
- if path attributes fail relinquish memory [`dce4209`](https://github.com/ImageMagick/ImageMagick6/commit/dce42092f408bf481b456bf60b4337c2689ca45d)
- ensure file resource identify is valid [`8cf11cc`](https://github.com/ImageMagick/ImageMagick6/commit/8cf11cc9108745066df62bbc6b8f2e2a181b0903)
- include resource-private.h [`ff16bfc`](https://github.com/ImageMagick/ImageMagick6/commit/ff16bfc7498727e0f4f6e4668b533310868e2848)
- https://github.com/ImageMagick/ImageMagick6/issues/437 [`23e702e`](https://github.com/ImageMagick/ImageMagick6/commit/23e702eb584d8371f5aaefbb3e73f6f8e9fd83e8)
- Added patches for https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-82mp-vp5c-9pf7. [`f48a0e2`](https://github.com/ImageMagick/ImageMagick6/commit/f48a0e2bad74c4cd42624e95205c3befd64062d8)
- revert similarity image patch [`303c243`](https://github.com/ImageMagick/ImageMagick6/commit/303c2434e2ee19f23572a32a7160c1120d5f66ee)
- if compare:virtual-pixels is present and false then min bounds [`572fbb6`](https://github.com/ImageMagick/ImageMagick6/commit/572fbb651a49849d33fa381b4ae5f45feef953bd)
- include file mode when validating file identity [`0844480`](https://github.com/ImageMagick/ImageMagick6/commit/08444809afc24deb10e9580d5db493b64179ceb4)
- eliminate compiler exception [`664cfbd`](https://github.com/ImageMagick/ImageMagick6/commit/664cfbd103562c9924ac5723911b90a3459ffe9c)
- define POSIX file type and permission macros [`eebd65e`](https://github.com/ImageMagick/ImageMagick6/commit/eebd65ecbfbaf46a1525d0aa9ca6d94737de42ae)
- localize defines [`a2aa7c4`](https://github.com/ImageMagick/ImageMagick6/commit/a2aa7c4b91b5b9c445b401a5e5b5abcfc12d2e5b)
- define S_IWUSR [`a8dedf8`](https://github.com/ImageMagick/ImageMagick6/commit/a8dedf8efc94a7d89c277b19c895e25f6914c451)
- Check for the correct number of colors in the IsPaletteImage check. [`9c98b51`](https://github.com/ImageMagick/ImageMagick6/commit/9c98b5107ceda46a0e2173897f9d929c8ae3ceb6)
- latest ImageMagick documentation [`0da8493`](https://github.com/ImageMagick/ImageMagick6/commit/0da84933f82c265be1d2d94276d8225d685ba835)
- https://github.com/ImageMagick/ImageMagick/pull/8860 [`dc2f315`](https://github.com/ImageMagick/ImageMagick6/commit/dc2f31539524363b2f49cb95264ddee3994b6f1c)
- Restored icon. [`96a36e8`](https://github.com/ImageMagick/ImageMagick6/commit/96a36e8ea116373067f1dd557044455e16e1084a)
- Updated configure. [`5dc06aa`](https://github.com/ImageMagick/ImageMagick6/commit/5dc06aa231f0eb1fce33e67027ad62a489982d6b)
- Updated configure. [`fa84ad0`](https://github.com/ImageMagick/ImageMagick6/commit/fa84ad07e1666a7e1c7b6f776f67a2ecc706c05a)
- Correct archive name and use max compression for all archives. [`26f6277`](https://github.com/ImageMagick/ImageMagick6/commit/26f6277cb98803f03456c07818e2e2eef077750b)
- guarantee round-trip fidelity for IEEE‑754 doubles without printing spurious digits [`efbd5cb`](https://github.com/ImageMagick/ImageMagick6/commit/efbd5cb55e99178cc7173ecb7848f33e2f62a5d1)
- no longer inline the method to reduce the local stack size. [`be19a7b`](https://github.com/ImageMagick/ImageMagick6/commit/be19a7b0d330754e4c2b58811a5e200cc4c44ae3)
- introduce image:frames define [`9472a78`](https://github.com/ImageMagick/ImageMagick6/commit/9472a784b8967db92a0ef4be449592fd4366c67e)
- eliminate compiler warning [`5ff638c`](https://github.com/ImageMagick/ImageMagick6/commit/5ff638c4c3099c9805473b8160f10b15b56cf9ab)
- FILE_READ_ATTRIBUTES is preferred over GENERIC_READ [`ba0319e`](https://github.com/ImageMagick/ImageMagick6/commit/ba0319e3d5524905ca5ff8b7ee3cb066bd127800)
- prefer https [`73a251a`](https://github.com/ImageMagick/ImageMagick6/commit/73a251a49731bcdc7b2b2d3f0dd48a9c7ce059c3)
- Updated the dependencies. [`0c07ae3`](https://github.com/ImageMagick/ImageMagick6/commit/0c07ae376e1773c3af31006b496aca4a132bbf12)
- safe read/write [`7eb6ff3`](https://github.com/ImageMagick/ImageMagick6/commit/7eb6ff3a86b95dc51cd0c8e5ee9ef782fcaa9f47)
- use 1mb chunks [`1a91111`](https://github.com/ImageMagick/ImageMagick6/commit/1a91111deccc68e29ade7c6be2c5d34a309d0041)
- use parens in macro [`a926969`](https://github.com/ImageMagick/ImageMagick6/commit/a926969a6186e9b61ab324a01ca3b0a2b1093d48)
- eliminate compile warning [`22e2bd3`](https://github.com/ImageMagick/ImageMagick6/commit/22e2bd3fc29d01598e0f7d22929d2e97983e568e)
- https://github.com/ImageMagick/ImageMagick/issues/8436 [`1884fe4`](https://github.com/ImageMagick/ImageMagick6/commit/1884fe457c89bf0277c037114929866e30e3d091)
- avoid division by 0 [`4b00090`](https://github.com/ImageMagick/ImageMagick6/commit/4b00090a08b77e1c040f5bf730172a924be3912e)
- cosmetic [`d39b6b3`](https://github.com/ImageMagick/ImageMagick6/commit/d39b6b3fdd38553dd7087edf89ee5123b54578c8)
- revert [`d5e1707`](https://github.com/ImageMagick/ImageMagick6/commit/d5e17073129a212d746129fa7bff7c314c1f3214)
- permit floating point work factor [`58b276f`](https://github.com/ImageMagick/ImageMagick6/commit/58b276fceb46c3b594d95f1e9d793997ac2c541c)
- fix PDC metric [`fd3cb13`](https://github.com/ImageMagick/ImageMagick6/commit/fd3cb131b83985d04282bee44ef405d30ac678e9)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6rvv-36hw-5rgf [`6729ffd`](https://github.com/ImageMagick/ImageMagick6/commit/6729ffd68494337c537f6a7e63922ed0a7f59b58)
- winsock define [`fb06ceb`](https://github.com/ImageMagick/ImageMagick6/commit/fb06cebbf1eed1be46be1dcaa9ef602b905af425)
- set socket timeout [`9ba1c3c`](https://github.com/ImageMagick/ImageMagick6/commit/9ba1c3c2c95ac1ea038b6c8f2f4880473f336102)
- Group codeql-action in dependabot. [`9681ae3`](https://github.com/ImageMagick/ImageMagick6/commit/9681ae332edfb9a645583ab872374967ef9f7c3b)
- https://github.com/ImageMagick/ImageMagick/pull/8884 [`c54d5b2`](https://github.com/ImageMagick/ImageMagick6/commit/c54d5b21c5925ac0d9ac6bc6cc57d0b0690de353)
- normalize PDC metric [`67cf680`](https://github.com/ImageMagick/ImageMagick6/commit/67cf6803df25c0d6bc03cfcf5aef1c520308bba8)
- Updated the dependencies. [`e3a875e`](https://github.com/ImageMagick/ImageMagick6/commit/e3a875e8b8db5c71a65ad8cda6539697e823f83f)
- release [`d29cd35`](https://github.com/ImageMagick/ImageMagick6/commit/d29cd357bf448ed61f1d0d298ba69f3922bb0144)

## [6.9.13-52](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-51...6.9.13-52) - 2026-07-05

### Merged

- build(deps): bump actions/attest from 4.1.0 to 4.1.1 [`#440`](https://github.com/ImageMagick/ImageMagick6/pull/440)
- build(deps): bump actions/checkout from 6.0.3 to 7.0.0 [`#436`](https://github.com/ImageMagick/ImageMagick6/pull/436)

### Commits

- beta release [`ed0b8b5`](https://github.com/ImageMagick/ImageMagick6/commit/ed0b8b534e99c810346e4f729721152714dbf0dd)
- Get the token for the correct repository instead. [`8c6555d`](https://github.com/ImageMagick/ImageMagick6/commit/8c6555dac510214e8fd467366529564e3add3bd5)
- https://github.com/ImageMagick/ImageMagick/issues/8815 [`6f0a74d`](https://github.com/ImageMagick/ImageMagick6/commit/6f0a74d42a4c830855039cfd87eb88fa1dd74a74)
- https://github.com/ImageMagick/ImageMagick/issues/8816 [`cf4202e`](https://github.com/ImageMagick/ImageMagick6/commit/cf4202ef381b37de57a8598c92cc2e51e0583b20)
- remove quantization [`1ddb447`](https://github.com/ImageMagick/ImageMagick6/commit/1ddb447c5869939d84e38941dd71397ebe9075b8)
- https://github.com/ImageMagick/ImageMagick/issues/8815 [`9e2e475`](https://github.com/ImageMagick/ImageMagick6/commit/9e2e475dc33de9a5c9a91a98f544819dbf9c565f)
- correct allow coder logic [`880fe4e`](https://github.com/ImageMagick/ImageMagick6/commit/880fe4e1ce280e5000fffc64a0f8b654aa6f2540)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-xv2g-79vc-75qf [`6977554`](https://github.com/ImageMagick/ImageMagick6/commit/69775540e90337162dcecf31b08107c05f1688df)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-g568-j2hh-jr58 [`f989573`](https://github.com/ImageMagick/ImageMagick6/commit/f9895734e00bf0008a98d665b04c61abe17dc434)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-g568-j2hh-jr58 [`5a5c60e`](https://github.com/ImageMagick/ImageMagick6/commit/5a5c60eefb6eb1b9e4e6979aeb0a5210c80fd5e1)
- https://github.com/ImageMagick/ImageMagick/issues/8821 [`5f088ea`](https://github.com/ImageMagick/ImageMagick6/commit/5f088ea3d9e9d1de17f5cf670f9313fc207d4b28)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-cvxf-g9w2-7mcx [`df3ea85`](https://github.com/ImageMagick/ImageMagick6/commit/df3ea85999c2fa106a000c1b7d35b430c871308b)
- Also create an xz version of the source archive. [`0e76cb3`](https://github.com/ImageMagick/ImageMagick6/commit/0e76cb3f63b9322d33202295cdc985993027bd93)
- Corrected checks for when the distributed-cache is disabled (#438) [`7db6238`](https://github.com/ImageMagick/ImageMagick6/commit/7db6238f1d1603081418c972efe61ac7aaf2139e)
- Moved method inside define to silence warning. [`6320188`](https://github.com/ImageMagick/ImageMagick6/commit/632018848407dc0aa679f071a9f3bd4feb8201d5)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-h22j-f9xw-xjjm [`8018a5c`](https://github.com/ImageMagick/ImageMagick6/commit/8018a5c3214ca9bf11a86c2816833dee920b1340)
- check to see if registry value is non-null [`41179d0`](https://github.com/ImageMagick/ImageMagick6/commit/41179d092dbf17a735ff9892a1e44b6c270778bd)
- Specify the current ref as an argument for the clone in the Windows source job. [`6794b7c`](https://github.com/ImageMagick/ImageMagick6/commit/6794b7ca7a82272f275453bb1841cc8021c1b3cf)
- check for add overflow [`f797e95`](https://github.com/ImageMagick/ImageMagick6/commit/f797e95d036b67b8150e16663735aba5910f9167)
- check for possible add overflow [`6d478fe`](https://github.com/ImageMagick/ImageMagick6/commit/6d478fecd0546044e14c56b25bf6c78c3fb0addb)
- Disable job in pull request. [`77a9aee`](https://github.com/ImageMagick/ImageMagick6/commit/77a9aee2fd3324d413c5225e4f3abffe66fdcc71)
- Updated the dependencies. [`1d2f4d2`](https://github.com/ImageMagick/ImageMagick6/commit/1d2f4d206a54c41f13f1ea801371c7b993ce89d5)
- Updated the dependencies. [`4bf10bf`](https://github.com/ImageMagick/ImageMagick6/commit/4bf10bfdbcc064b7c21f8c2f2dba8cba115401be)
- policies are case sensitive [`f6a830e`](https://github.com/ImageMagick/ImageMagick6/commit/f6a830e42ee03595a9510b22d565895ab2982664)
- check for EOF [`9d6f0b3`](https://github.com/ImageMagick/ImageMagick6/commit/9d6f0b37c33195ae296a0946667532a600a4fc19)
- AE now produces expected results [`a991ec8`](https://github.com/ImageMagick/ImageMagick6/commit/a991ec83808abf5131656e6de973853b7e9bf6bf)
- output AE as an integer [`b254a79`](https://github.com/ImageMagick/ImageMagick6/commit/b254a799f692ead57ca699174a36cb81d73545be)
- sanity check [`96ffea8`](https://github.com/ImageMagick/ImageMagick6/commit/96ffea8176d6da57c8f07c4032cd26dd1239d179)
- delay image extent check [`c9cfe77`](https://github.com/ImageMagick/ImageMagick6/commit/c9cfe77201a1530848b5f448fdfa05fdf8f630b7)
- release [`abb2255`](https://github.com/ImageMagick/ImageMagick6/commit/abb2255cefc393ffc5722617dffd0e22f3c648e2)

## [6.9.13-51](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-50...6.9.13-51) - 2026-06-21

### Merged

- build(deps): bump msys2/setup-msys2 from 2.31.1 to 2.32.0 [`#435`](https://github.com/ImageMagick/ImageMagick6/pull/435)
- build(deps): bump github/codeql-action from 4.36.1 to 4.36.2 [`#434`](https://github.com/ImageMagick/ImageMagick6/pull/434)
- build(deps): bump github/codeql-action from 4.36.0 to 4.36.1 [`#433`](https://github.com/ImageMagick/ImageMagick6/pull/433)
- build(deps): bump actions/checkout from 6.0.2 to 6.0.3 [`#432`](https://github.com/ImageMagick/ImageMagick6/pull/432)

### Commits

- beta release [`1ca779e`](https://github.com/ImageMagick/ImageMagick6/commit/1ca779ea5a47abadb604bc25f9e43a1031b619f5)
- addresses security adversaries [`47cf979`](https://github.com/ImageMagick/ImageMagick6/commit/47cf9792e3be1df42c63125c55870918403d10a8)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-hv63-qgj6-7gh7 [`c203079`](https://github.com/ImageMagick/ImageMagick6/commit/c2030791d2cfe08214c755b305f2948d2aab1f00)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-3564-h588-56gr [`21ff81f`](https://github.com/ImageMagick/ImageMagick6/commit/21ff81fa3843db8b0babe77a8b6baaa4f6e7726f)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-99w9-hv66-rfv7 [`353e260`](https://github.com/ImageMagick/ImageMagick6/commit/353e2604d1983b6d8ec4c04f4f38bbd4668ba0e1)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-h7f2-f9cc-h2gv [`875bd89`](https://github.com/ImageMagick/ImageMagick6/commit/875bd8912b3b54a58e09c14085cf2b14a478a86b)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-r628-69v2-2f9c [`ca6c9da`](https://github.com/ImageMagick/ImageMagick6/commit/ca6c9da425880fde937da41d59666dedf5e719e1)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-m596-67p7-69wh [`3c574f9`](https://github.com/ImageMagick/ImageMagick6/commit/3c574f9ba5387f5f11669fdb4d4e8febc199dca3)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-h58x-r7f7-rh84 [`e4b68bf`](https://github.com/ImageMagick/ImageMagick6/commit/e4b68bfb6a9541a9c3a4af81a21bf0c253661083)
- Changed permissions and a title. [`5dd9947`](https://github.com/ImageMagick/ImageMagick6/commit/5dd9947ade0a84187a71b13928778a08e7c36bc5)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pjxj-pchx-4c3m [`833156b`](https://github.com/ImageMagick/ImageMagick6/commit/833156b68d4ed83ef84eb1a5936575947b574e7c)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-h5r4-w88w-7ccr [`3f0595f`](https://github.com/ImageMagick/ImageMagick6/commit/3f0595f0778201326163253bfdc8bce9a4bbadf6)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-c8r2-mc3p-4f8j [`6aee53f`](https://github.com/ImageMagick/ImageMagick6/commit/6aee53fdae5c70020abe2a7f92d55ec8071d32ef)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vgh5-r42g-4j44 [`6336c4f`](https://github.com/ImageMagick/ImageMagick6/commit/6336c4f1ce6dd97cdbaa471eaa4e2fa8fa58ca1c)
- fix false positive [`6c42dd3`](https://github.com/ImageMagick/ImageMagick6/commit/6c42dd3c8dd9bc4c0a3258c7e5992a0dea59faef)
- Use the App to update the website instead of a PAT [`6040fd0`](https://github.com/ImageMagick/ImageMagick6/commit/6040fd076a8891684cd3f6fa445967981804a788)
- exif thumnail namespace convention [`5777262`](https://github.com/ImageMagick/ImageMagick6/commit/57772620fa8bb8c60e362d4f13ed79effa65348b)
- conform to namespace convention [`695cb77`](https://github.com/ImageMagick/ImageMagick6/commit/695cb775314acbe10b84a816b2563c664bf2f9a0)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8g53-9m3c-69xg [`ad68aca`](https://github.com/ImageMagick/ImageMagick6/commit/ad68aca5cd33e199f6cd3048da2ae62e76f05b74)
- https://github.com/ImageMagick/ImageMagick/discussions/8716#discussioncomment-17226843 [`2b14646`](https://github.com/ImageMagick/ImageMagick6/commit/2b146464f84a70d5657b85d30b4051c388e966d7)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6jwg-7q3p-5fqm [`eed471c`](https://github.com/ImageMagick/ImageMagick6/commit/eed471c1286aa27c076348b453b35a2e962967bc)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qvxh-prvr-85w2 [`0091f38`](https://github.com/ImageMagick/ImageMagick6/commit/0091f38a106601893c77c2d298708048cd2930f5)
- cosmetic [`9925d23`](https://github.com/ImageMagick/ImageMagick6/commit/9925d234506a3d61d8ef7bb66d28c62644a953ec)
- support ThrowPolicyException() convenience define [`e8fe046`](https://github.com/ImageMagick/ImageMagick6/commit/e8fe046ceab46269d67ac78059948cc38c3caf01)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-ff5c-8x9r-8qcw [`fba7768`](https://github.com/ImageMagick/ImageMagick6/commit/fba7768a5fe69b795a87e3f2f65b0225a4bcc38e)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-79f6-phvj-fcxf [`7100df4`](https://github.com/ImageMagick/ImageMagick6/commit/7100df401270f2b867d0144f59605b7e84aefe1b)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pvf6-h68q-qh7g [`203ca83`](https://github.com/ImageMagick/ImageMagick6/commit/203ca83e69a335a59ddb2d34f4119dcb03590e03)
- detect DNG masquerading as a TIFF [`9e54212`](https://github.com/ImageMagick/ImageMagick6/commit/9e54212ee12de1a55516f065e24efc357dc5d832)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-2qmq-5wc5-mv8f [`d60a7df`](https://github.com/ImageMagick/ImageMagick6/commit/d60a7dfe4c5e5efdd5f427623fed0cf2e8170fe8)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qcmw-qmh5-v9xp [`5f86797`](https://github.com/ImageMagick/ImageMagick6/commit/5f867973170e6f30464e402583a0ebf5a8416ead)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-cvm9-xf3r-5jc7 [`439cf2a`](https://github.com/ImageMagick/ImageMagick6/commit/439cf2acd234fd3e281fdc18adebf9242f0f2aa8)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4gjm-g5ff-2g6r [`9375d7b`](https://github.com/ImageMagick/ImageMagick6/commit/9375d7b210032bd0fc9563ade4629ca71ce161d2)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-9xw9-2xcf-6jjg [`58604fc`](https://github.com/ImageMagick/ImageMagick6/commit/58604fc75aefbef0d097b559f6c203a846c2888e)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-2xwj-pc9c-h6j9#advisory-comment-229677 [`96012ef`](https://github.com/ImageMagick/ImageMagick6/commit/96012ef6e70db3eae08a6e202c765055d2395a57)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-3pqj-prwm-c34w#advisory-comment-229681 [`0159f91`](https://github.com/ImageMagick/ImageMagick6/commit/0159f9197aa6d874ab687685a25b64f40e294705)
- revert [`d9bc2c6`](https://github.com/ImageMagick/ImageMagick6/commit/d9bc2c607eb9604e957b0777bb66b567bccf6e17)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-3pqj-prwm-c34w [`9b1eb68`](https://github.com/ImageMagick/ImageMagick6/commit/9b1eb6842740986e9b9bc482c692ea15311d7984)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-rvhp-75f6-9jqh [`1f57c1b`](https://github.com/ImageMagick/ImageMagick6/commit/1f57c1bdfc1d5e71e4cbd464cca0a569f7fd0733)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-wx47-rm3x-jx6p [`aa50186`](https://github.com/ImageMagick/ImageMagick6/commit/aa501868594acba70147a2175601b028abd49335)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-969w-22qc-6gmv [`fe8f7ba`](https://github.com/ImageMagick/ImageMagick6/commit/fe8f7bae5ff50524a64f6f46271f66a576f47cac)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-mx48-2qq3-23hf [`46d1c3a`](https://github.com/ImageMagick/ImageMagick6/commit/46d1c3a7d0d91bf8323deb0b29246e7e52db6778)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-56m6-8q75-f2rw [`55c4e16`](https://github.com/ImageMagick/ImageMagick6/commit/55c4e16cbfdabb0241752b215a0ffbf9d653e2a1)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qhmf-7fc4-8q3h [`f102ddc`](https://github.com/ImageMagick/ImageMagick6/commit/f102ddccceb30b38dd01f9d77025f51c9a5cc272)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-hc76-7mpc-qjqh [`46945c7`](https://github.com/ImageMagick/ImageMagick6/commit/46945c7d0cc881ca3c6d845dbcb5e8b0e10dbb88)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-hc76-7mpc-qjqh [`1f3fc94`](https://github.com/ImageMagick/ImageMagick6/commit/1f3fc94aab3067bc21644f1b85962e4fea9b47f6)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-c4v7-w88g-m6c4 [`d241c85`](https://github.com/ImageMagick/ImageMagick6/commit/d241c85d93e4684f84201bd08f4aad80eac44f4a)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qh5g-q395-cx4j [`e1d94d9`](https://github.com/ImageMagick/ImageMagick6/commit/e1d94d92d985f8c0bb648ddbcd70ba3362a84674)
- no longer volatile [`73f2130`](https://github.com/ImageMagick/ImageMagick6/commit/73f213058cbde8fd4a60e19312b58a8db766c83a)
- Improve the check for https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-9xw9-2xcf-6jjg [`cf53631`](https://github.com/ImageMagick/ImageMagick6/commit/cf536312679a2580f384a6a4d1e6859b664ccaa5)
- revert [`78cb6b3`](https://github.com/ImageMagick/ImageMagick6/commit/78cb6b35fb51d7c16fea312b95c48f31459502c5)
- Corrected patch. [`5bab40a`](https://github.com/ImageMagick/ImageMagick6/commit/5bab40ad73e25b0be92e2e9c0a5de01c783f12ec)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vghg-5jrg-2398 [`ffc96e2`](https://github.com/ImageMagick/ImageMagick6/commit/ffc96e2a4cdc2fcbb9e0f18f082be52e1b4ca012)
- export IsRightsAuthorizedByName() [`de17642`](https://github.com/ImageMagick/ImageMagick6/commit/de1764246e8610a72c74427b6e0da49e0d070c5d)
- bump library current [`677fd83`](https://github.com/ImageMagick/ImageMagick6/commit/677fd832c9672e688339e28d95a13fe8b5087e70)
- eliminate compiler exception [`30b8662`](https://github.com/ImageMagick/ImageMagick6/commit/30b8662294aa1d45d20881a38544f087bdff052e)
- https://github.com/ImageMagick/ImageMagick/pull/8793 [`d84ab75`](https://github.com/ImageMagick/ImageMagick6/commit/d84ab755cec40017ad37edf6b227e032027afb68)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-v3j6-27vc-7pw2 [`5fbcfe7`](https://github.com/ImageMagick/ImageMagick6/commit/5fbcfe76fd8be554e30ec1d8723c00ae8b68f470)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-jxqv-9g3j-9jh6 [`b2f6e25`](https://github.com/ImageMagick/ImageMagick6/commit/b2f6e2555e3488de489db26b5677af04d66c941b)
- cosmetic [`cc7e4b3`](https://github.com/ImageMagick/ImageMagick6/commit/cc7e4b32aedb038bfff8b76d0be87817e86861e1)
- remove legacy snprintf() dead code [`c4b1a95`](https://github.com/ImageMagick/ImageMagick6/commit/c4b1a955d4c13ee49304d3786bfde5325097be76)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-rvhp-75f6-9jqh [`a3201b8`](https://github.com/ImageMagick/ImageMagick6/commit/a3201b8c08ad271458bafbd91f7eb4e9976e7399)
- fix stroke-dasharray [`29bba25`](https://github.com/ImageMagick/ImageMagick6/commit/29bba25b036abf7709470b760209d19387d7e4dd)
- fix stroke-dasharray [`79fc4f1`](https://github.com/ImageMagick/ImageMagick6/commit/79fc4f107c3f494749f9a0be62bedecaed19ab38)
- https://github.com/ImageMagick/ImageMagick/issues/8803 [`52f1b73`](https://github.com/ImageMagick/ImageMagick6/commit/52f1b731c3f5c3eb4808bdaa88eb86c38e0b3a92)
- use different epsilon for log() [`452bd8c`](https://github.com/ImageMagick/ImageMagick6/commit/452bd8ce33ff2d6fd2f1622caa761c1aa6d3c684)
- less branches [`985f111`](https://github.com/ImageMagick/ImageMagick6/commit/985f1119a958624bd97ce3e69f73754ffd6a32e3)
- Added steps in the release workflow to update the changelog on the site. [`8dbc369`](https://github.com/ImageMagick/ImageMagick6/commit/8dbc369f8b992794363cb23cd93d300ba64d4bd2)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-365g-65p5-w84r [`d13ed23`](https://github.com/ImageMagick/ImageMagick6/commit/d13ed2399495593aec43a9f42fec46b818d8d2e7)
- eliminate compiler exception [`3f5d27c`](https://github.com/ImageMagick/ImageMagick6/commit/3f5d27c18e200b9aab3aa429ca24571a026573f9)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-76q6-2p6h-xjqr [`d0aa5c9`](https://github.com/ImageMagick/ImageMagick6/commit/d0aa5c9e09e0cf5e400309ca76ae886a980b0555)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-99w2-r42q-g85v [`65e2e48`](https://github.com/ImageMagick/ImageMagick6/commit/65e2e48cf50463ccd61f94d7f2dfd684aab6e501)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-75mw-9cc9-fqx9 [`f3cfe26`](https://github.com/ImageMagick/ImageMagick6/commit/f3cfe26918a8659f8e36fada8df8648dbf01ef5d)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-9ch6-2c6r-55q4 [`c3a739d`](https://github.com/ImageMagick/ImageMagick6/commit/c3a739dc4b3b800c8d8f5b32f1a9d95721b32528)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-9ch6-2c6r-55q4 [`5ec86fa`](https://github.com/ImageMagick/ImageMagick6/commit/5ec86fae017d4157a6967d353116da4c863de078)
- introducing StrictReadImage() private method [`2b1df51`](https://github.com/ImageMagick/ImageMagick6/commit/2b1df5167d1a19c6709b3bf06dd55df0f776ee55)
- compute the composite pHash channel [`81d0615`](https://github.com/ImageMagick/ImageMagick6/commit/81d06152a91ca5654ed03267c0c5e008d2a492c8)
- https://github.com/ImageMagick/ImageMagick/issues/8802 [`f038608`](https://github.com/ImageMagick/ImageMagick6/commit/f03860808b96475c334b16779a247f8f44ad26f0)
- https://github.com/ImageMagick/ImageMagick/pull/8798 [`4142925`](https://github.com/ImageMagick/ImageMagick6/commit/414292560cfb287b9e5d096641cddba116b247c1)
- revert [`81cebe4`](https://github.com/ImageMagick/ImageMagick6/commit/81cebe43586d3899e41698cd781dd96def7881fc)
- Added extra checks when acquiring the values of a kernel (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-f5m7-cqgw-8hm7) [`b3a93f5`](https://github.com/ImageMagick/ImageMagick6/commit/b3a93f501011a8882ec4962dd6db9f0a71e6f050)
- https://github.com/ImageMagick/ImageMagick/pull/8812 [`8c316dd`](https://github.com/ImageMagick/ImageMagick6/commit/8c316ddc335465814649c610ad624d0028f9eb91)
- Updated the dependencies. [`8099828`](https://github.com/ImageMagick/ImageMagick6/commit/8099828f0fe56986d0673c11bdb8dd7de2298b87)
- Use RelinquishAlignedMemory because the memory was allocated with AcquireAlignedMemory. [`412dbc7`](https://github.com/ImageMagick/ImageMagick6/commit/412dbc7052773a94d409eba73b42d31d93cccba7)
- quantize hash image depth [`50c40ce`](https://github.com/ImageMagick/ImageMagick6/commit/50c40ce66f406e545c3da33c84d20f370d3b5ce4)
- release [`c1e211d`](https://github.com/ImageMagick/ImageMagick6/commit/c1e211d2b25a62f45692de857491f5054fc00f84)

## [6.9.13-50](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-49...6.9.13-50) - 2026-06-05

### Merged

- build(deps): bump github/codeql-action from 4.35.5 to 4.36.0 [`#431`](https://github.com/ImageMagick/ImageMagick6/pull/431)

### Commits

- trigger a release build [`d4da462`](https://github.com/ImageMagick/ImageMagick6/commit/d4da46250ff5592fb93f91abe23601758ea83b58)
- beta release [`1392356`](https://github.com/ImageMagick/ImageMagick6/commit/13923568ce7adb6513aeff93fa0523fa42744300)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-q62c-h75r-2xhc [`3396cbf`](https://github.com/ImageMagick/ImageMagick6/commit/3396cbf4049c4576814b45bb6094ac3ad5493115)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-g22q-f7gc-5jhr [`b44b0a2`](https://github.com/ImageMagick/ImageMagick6/commit/b44b0a2443451ca8350513ca0f61b8d8846c87cd)
- https://github.com/ImageMagick/ImageMagick/issues/8774 [`0354184`](https://github.com/ImageMagick/ImageMagick6/commit/0354184eef8068f461ad7201c85b61f42faaba76)
- eliminate compiler exception [`d4f10b1`](https://github.com/ImageMagick/ImageMagick6/commit/d4f10b10e9c7b5ee52bfc2a29ceae966134b89ee)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-px7q-ggqj-hcf2 [`1ce3a45`](https://github.com/ImageMagick/ImageMagick6/commit/1ce3a45eb58a3dda8b2cd77fb758a7fdbeabfea7)
- cosmetic [`b6283b1`](https://github.com/ImageMagick/ImageMagick6/commit/b6283b1765e93f81664aa17301d4ab68a64f3ba4)
- reset primitive offset [`8ddc987`](https://github.com/ImageMagick/ImageMagick6/commit/8ddc98701fd6822e0973a6c5f3a6d1f40810fa18)
- check if pinged images have a size that has zero columns or rows [`292c968`](https://github.com/ImageMagick/ImageMagick6/commit/292c9684af6003eb2a9d35d823a55a01c7d23626)
- eliminate compiler warning [`32bff71`](https://github.com/ImageMagick/ImageMagick6/commit/32bff71b5230fadd831e5cf1d430c54da1ab20aa)
- fix rare exception message leak [`e79985e`](https://github.com/ImageMagick/ImageMagick6/commit/e79985e54ec0c6db7d37771aa2681581cf6fba39)
- use absolute values for PHASH logs [`7b92796`](https://github.com/ImageMagick/ImageMagick6/commit/7b9279604b7d704d83d38b12339a7c1aab3854e8)
- phrase correction [`b55620b`](https://github.com/ImageMagick/ImageMagick6/commit/b55620bc6bddde16bf4af343dfabbb3b2692b259)
- prevent reading explicit image filenames [`cf4abb1`](https://github.com/ImageMagick/ImageMagick6/commit/cf4abb1e636931ad232be2ce53250ab3158aa730)
- 2nd attempt to scale pHash [`6ba316b`](https://github.com/ImageMagick/ImageMagick6/commit/6ba316b778c493b3cfb3d1fd4e1e011d5691f8a8)
- change sign [`1e7d70e`](https://github.com/ImageMagick/ImageMagick6/commit/1e7d70ee358f5298899fef0013c30555fdd82481)
- revert [`440771e`](https://github.com/ImageMagick/ImageMagick6/commit/440771e8bcb235a614b56cfab04e328cf31b6b5b)
- normalize channel independently [`827336e`](https://github.com/ImageMagick/ImageMagick6/commit/827336e1a878ba4f0d74acaeb025decb20ee707d)
- Put the version in the release notes. [`9f39452`](https://github.com/ImageMagick/ImageMagick6/commit/9f39452c8148373ee5c8feb0a34225518889190c)
- Updated the Windows dependencies and configure. [`4b61c36`](https://github.com/ImageMagick/ImageMagick6/commit/4b61c36634fb39a4a135075efbd892eff452b92c)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-p9rq-q46c-g4x6 [`3492c2e`](https://github.com/ImageMagick/ImageMagick6/commit/3492c2ef45160d0fdfe34724fa6bce07583d3ec1)
- Added extra checks for the width and height. [`68333e8`](https://github.com/ImageMagick/ImageMagick6/commit/68333e8e2a3946817c97864e3fa5a640a62af66b)
- https://github.com/ImageMagick/ImageMagick/issues/8766 [`6ef5795`](https://github.com/ImageMagick/ImageMagick6/commit/6ef5795c45b9c7f2e0916bc72ddd55bc041ec564)
- Added workflow that can be used to publish a release. [`a3a1f49`](https://github.com/ImageMagick/ImageMagick6/commit/a3a1f491742106878b790b4c862a56f413da6f22)
- https://github.com/ImageMagick/ImageMagick/issues/8766 [`d861653`](https://github.com/ImageMagick/ImageMagick6/commit/d861653ac31d409836d62020b7f3ef993d733087)
- validate GPS bytes [`9b5260b`](https://github.com/ImageMagick/ImageMagick6/commit/9b5260bb95020a8c6faa97955cf1dcbe69a0e04b)
- validate polynomial arguments [`5c13aa7`](https://github.com/ImageMagick/ImageMagick6/commit/5c13aa7f71289f601c231c749a1772e7146d35f5)
- support SetQuantumExtent() private method [`68360b4`](https://github.com/ImageMagick/ImageMagick6/commit/68360b4224b41a82935bc077b69da4d19955a050)
- need to export so coders can leverage SetQuantumExtent() [`1246ee3`](https://github.com/ImageMagick/ImageMagick6/commit/1246ee3f310c0f23cf03ee69e0e826b12667f2aa)
- Use an app instead to publish the release. [`bdb0e79`](https://github.com/ImageMagick/ImageMagick6/commit/bdb0e79371746a23c77c3b476bf5637774a90f10)
- Changed order. [`f4551b0`](https://github.com/ImageMagick/ImageMagick6/commit/f4551b0b8046e398dfdd9f16c6762f7cf6bad832)
- release [`4e1f5f5`](https://github.com/ImageMagick/ImageMagick6/commit/4e1f5f5096992ab806a8e38297e24e1d37760c43)

## [6.9.13-49](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-48...6.9.13-49) - 2026-05-26

### Merged

- build(deps): bump github/codeql-action from 4.35.4 to 4.35.5 [`#428`](https://github.com/ImageMagick/ImageMagick6/pull/428)

### Commits

- beta release [`31d6632`](https://github.com/ImageMagick/ImageMagick6/commit/31d6632e83f896b94e782ee325715f3ad3b6bd82)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vgh5-r42g-4j44 [`5952b6a`](https://github.com/ImageMagick/ImageMagick6/commit/5952b6a46788522a599579cdd8af35ade1c91b89)
- revert [`234186a`](https://github.com/ImageMagick/ImageMagick6/commit/234186aefcee32c6061e88f1ee83b0c0977b56fc)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6mwj-rp89-6j5j [`f1d3757`](https://github.com/ImageMagick/ImageMagick6/commit/f1d37578fc0e0aca3d6b65d696f05ad7546c8dab)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5v62-8fq6-cp9m [`1a59a4f`](https://github.com/ImageMagick/ImageMagick6/commit/1a59a4f31acca06f90a1f83424ef991a60f76b61)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-h36c-3666-h489 [`6015385`](https://github.com/ImageMagick/ImageMagick6/commit/60153856299c66689e3620b8347c0cc32c807d95)
- https://github.com/ImageMagick/ImageMagick/issues/8745 [`de32b6b`](https://github.com/ImageMagick/ImageMagick6/commit/de32b6b5000aaf4e21e4f3baf75b581b4cfe0779)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-gm48-c7f2-v67p [`a2aa44c`](https://github.com/ImageMagick/ImageMagick6/commit/a2aa44ce71f0950522a104bbd4daa7b8a0b6709c)
- restore [`72ad5f7`](https://github.com/ImageMagick/ImageMagick6/commit/72ad5f790fe9b09cece8c39e29ec7146cbd1f8d2)
- fix possible memory leak [`51b07c3`](https://github.com/ImageMagick/ImageMagick6/commit/51b07c399c8606f862e1c0287ffeb6e5a22e5378)
- construct full path from directory + basename [`bb25cda`](https://github.com/ImageMagick/ImageMagick6/commit/bb25cdad63ea6c80e72e8c20eb9118662dfb80e4)
- optimized [`19da71d`](https://github.com/ImageMagick/ImageMagick6/commit/19da71df1bcfeb55ee18dc03fa811982f5b08ca1)
- provision paths on demand [`7dc774b`](https://github.com/ImageMagick/ImageMagick6/commit/7dc774bdbff34c50690178a8b358a36511551e30)
- cosmetic [`bacd509`](https://github.com/ImageMagick/ImageMagick6/commit/bacd509e779816c7b7cd0f78179b1c0f195f7cf6)
- initialize client data before setjmp [`488480b`](https://github.com/ImageMagick/ImageMagick6/commit/488480bcd5794e3374b0214ac0e29bf55d5b9310)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-xcjm-wqff-m669 [`ac84db0`](https://github.com/ImageMagick/ImageMagick6/commit/ac84db0cfd4891c0474b7bfdd3c1d016aa57216a)
- add include statement [`acabd5c`](https://github.com/ImageMagick/ImageMagick6/commit/acabd5c288156cac136e4e8845ebdba93de5a7ec)
- potential heap overflow per spartancodex [`d6abd69`](https://github.com/ImageMagick/ImageMagick6/commit/d6abd69b86c587c70afa1ca6388d3a8ca3b041f3)
- increase factor [`7d9be5d`](https://github.com/ImageMagick/ImageMagick6/commit/7d9be5d14d8468fa0a626eb104221652504eaf2a)
- increase increment [`9781d8e`](https://github.com/ImageMagick/ImageMagick6/commit/9781d8e5e8381d6bc121633510a8bd3f6f9eddf6)
- adjust heap check measurement [`6f55c68`](https://github.com/ImageMagick/ImageMagick6/commit/6f55c68956456855b6c7b3c4d3be66d7b70bde3e)
- check for maximum image size limit [`bada0c5`](https://github.com/ImageMagick/ImageMagick6/commit/bada0c54263f2ff82c2dc86182eb9f536bf2960d)
- make that max [`9f98dd9`](https://github.com/ImageMagick/ImageMagick6/commit/9f98dd96b592438cdc1befcb4b21bb2d3cf0e72d)
- revert [`d4d2d49`](https://github.com/ImageMagick/ImageMagick6/commit/d4d2d4917d72a47f166debe0bee0c7e865726a0f)
- eliminate compiler warning [`dc0f52b`](https://github.com/ImageMagick/ImageMagick6/commit/dc0f52bf87b8b7ee616e19c6de98d6744e5fd3a7)
- remove extraneous heap check [`5b51b07`](https://github.com/ImageMagick/ImageMagick6/commit/5b51b078168df6015454f418cdce525a5172b5c9)
- directly iterate over the policy linked-list [`64c6ee0`](https://github.com/ImageMagick/ImageMagick6/commit/64c6ee0bfa7dafc49e4c0571e39fa18cf4c8a6d1)
- Updated the Windows dependencies. [`cdc1ca3`](https://github.com/ImageMagick/ImageMagick6/commit/cdc1ca35b1515e911439a81cd4da99c6b1efa46a)
- Use Visual Studio 2026 in the Windows build. [`099620c`](https://github.com/ImageMagick/ImageMagick6/commit/099620c8425d3ac63aa278878a1f23f506aa2374)
- Updated configure. [`8c9f3e8`](https://github.com/ImageMagick/ImageMagick6/commit/8c9f3e867072b0b1ea159f6d4bdc9b5390d17570)
- Added extra checks to prevent an overflow on 32-bit systems (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4v89-6mgq-6rgc) [`662a166`](https://github.com/ImageMagick/ImageMagick6/commit/662a1667d115a65b22a3792755431fc9c1f31d89)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vhrh-72hq-w8m7 [`c590530`](https://github.com/ImageMagick/ImageMagick6/commit/c590530d406e7628e6f1a8d0e7429b592bfadce8)
- Added missing check for returning an image with zero columns or rows (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8pj9-6897-74xc) [`14faf35`](https://github.com/ImageMagick/ImageMagick6/commit/14faf35495e9191f54bc63df44383a76f5cf16d9)
- https://github.com/ImageMagick/ImageMagick/issues/8753 [`f61e1be`](https://github.com/ImageMagick/ImageMagick6/commit/f61e1be9fc4d11a7935aade0922706ebb76ebad6)
- release [`de9dca8`](https://github.com/ImageMagick/ImageMagick6/commit/de9dca86ef52fbeff3dc716698f4efe0c1dcfefc)

## [6.9.13-48](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-47...6.9.13-48) - 2026-05-17

### Merged

- build(deps): bump github/codeql-action from 4.35.3 to 4.35.4 [`#426`](https://github.com/ImageMagick/ImageMagick6/pull/426)

### Commits

- lastest autoconf/automake updates [`4c05e20`](https://github.com/ImageMagick/ImageMagick6/commit/4c05e20014584a3e32b14d032d3c108e69651050)
- beta release [`917a750`](https://github.com/ImageMagick/ImageMagick6/commit/917a7508ec5e1d5b65bb18055655db5d671b27e1)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-3rvp-mpr5-qjm9 [`8655228`](https://github.com/ImageMagick/ImageMagick6/commit/865522863e52bd86f72e3db18a9da4c9835eb2fa)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-36wm-hprc-mcf5 [`4095aa6`](https://github.com/ImageMagick/ImageMagick6/commit/4095aa6144646ec6f04d254f050d7cbb04af293f)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-jcqp-6r6f-3mfx [`61adf32`](https://github.com/ImageMagick/ImageMagick6/commit/61adf32771284186f2fbaea220062226123ac394)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-7gg8-qqx7-92g5 [`466237e`](https://github.com/ImageMagick/ImageMagick6/commit/466237e1116b46abde8af0f1794b42f1110e04b5)
- encourage security policy testing after any configuration change [`fbcbb4c`](https://github.com/ImageMagick/ImageMagick6/commit/fbcbb4c4d27b40dd8ae7a9897f7fa33ace94c7ff)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-533m-3wf6-c33v [`7d68aec`](https://github.com/ImageMagick/ImageMagick6/commit/7d68aec1d02aaaeb513a1778e9702fa0d9ba9dcd)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-88wq-x9gc-45h8 [`600d802`](https://github.com/ImageMagick/ImageMagick6/commit/600d8020619eae3e4b4cd719413a681310510533)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5r4x-w6p5-222q [`5ad5fdc`](https://github.com/ImageMagick/ImageMagick6/commit/5ad5fdcc45871bdeeca414a883acb880532accce)
- revert list length check [`894ea67`](https://github.com/ImageMagick/ImageMagick6/commit/894ea675985f78c8532b249442de3e3de89030db)
- security policy is generated [`a3ba712`](https://github.com/ImageMagick/ImageMagick6/commit/a3ba712f3310b856197f2dd044342d42984a7ceb)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-xf64-q5rg-85g5 [`6efd2e9`](https://github.com/ImageMagick/ImageMagick6/commit/6efd2e9277e6e6f5a8171d6c67bc93f1ff1f3eb8)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4g75-9r48-jf92 [`0cde942`](https://github.com/ImageMagick/ImageMagick6/commit/0cde9421b635a66a42a6f23f995fbd9a325965cb)
- Corrected typo. [`e341b9f`](https://github.com/ImageMagick/ImageMagick6/commit/e341b9f19c161ea95955aa65efe309c436efec6b)
- Set the status to make sure we exit earlier. [`d006aff`](https://github.com/ImageMagick/ImageMagick6/commit/d006affc18994abc3873dc5f44da5d1f810f62f7)
- Check the image extent before decoding the webp image and improved the error handling. [`549e78d`](https://github.com/ImageMagick/ImageMagick6/commit/549e78daaf8aaa5a929e309771945c2ab99f5089)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4g75-9r48-jf92 [`6b1e965`](https://github.com/ImageMagick/ImageMagick6/commit/6b1e965f94eaf73f9ed459f86d87254e72c87156)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6gxq-f64p-5w6f [`53d44cd`](https://github.com/ImageMagick/ImageMagick6/commit/53d44cdc62772f00e2a0676e8468b555f1aae6be)
- Updated the Windows dependencies. [`64a0b10`](https://github.com/ImageMagick/ImageMagick6/commit/64a0b10ad82d16fb5dabc64a473cf86b3da91d87)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6gxq-f64p-5w6f [`81589e7`](https://github.com/ImageMagick/ImageMagick6/commit/81589e7209b72bb84442380ff53109f61d41902d)
- eliminate compiler warning [`6641077`](https://github.com/ImageMagick/ImageMagick6/commit/6641077dde5779787cfdac260ca2cb1a31c2cc0e)
- eliminate compiler warning [`b9ae211`](https://github.com/ImageMagick/ImageMagick6/commit/b9ae211aff66c38674fc6fb7380fb226a8c37c03)
- eliminate compiler warning [`94ca449`](https://github.com/ImageMagick/ImageMagick6/commit/94ca449a9e83b01e38c1ea9786f247ebace50b30)
- eliminate compiler warning [`1fe905a`](https://github.com/ImageMagick/ImageMagick6/commit/1fe905aa5563bd69b2335500a3812d6ee1a54b07)
- need to validate DPC pixel cache on read [`2ca8778`](https://github.com/ImageMagick/ImageMagick6/commit/2ca87784a434899067b8408e5f8a7f0165a8f884)
- fixes per minor coder review [`ae60a16`](https://github.com/ImageMagick/ImageMagick6/commit/ae60a1684131af7baf4e954d87942d8a47ab79da)
- eliminate compiler error [`6acbca2`](https://github.com/ImageMagick/ImageMagick6/commit/6acbca24406a7ffaff6437b8062f9a228fd741f6)
- eliminate compiler warning [`e17acf9`](https://github.com/ImageMagick/ImageMagick6/commit/e17acf9ff97405188e1897a9399ddcc51abcaa20)
- elminiate compiler warning [`4ee5bae`](https://github.com/ImageMagick/ImageMagick6/commit/4ee5bae0c23952529bddc7ee930d82464a65dfa8)
- eliminate compile warning [`c96055a`](https://github.com/ImageMagick/ImageMagick6/commit/c96055a50950838decf97e00c49de38e290e7e07)
- release [`4b4deff`](https://github.com/ImageMagick/ImageMagick6/commit/4b4deff096a37cca1d4e648e609b440fdf50072b)

## [6.9.13-47](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-46...6.9.13-47) - 2026-05-12

### Merged

- build(deps): bump github/codeql-action from 4.35.2 to 4.35.3 [`#424`](https://github.com/ImageMagick/ImageMagick6/pull/424)
- build(deps): bump actions/upload-artifact from 7.0.0 to 7.0.1 [`#414`](https://github.com/ImageMagick/ImageMagick6/pull/414)
- build(deps): bump msys2/setup-msys2 from 2.31.0 to 2.31.1 [`#421`](https://github.com/ImageMagick/ImageMagick6/pull/421)
- build(deps): bump github/codeql-action from 4.35.1 to 4.35.2 [`#418`](https://github.com/ImageMagick/ImageMagick6/pull/418)

### Commits

- beta release [`cbb8c6b`](https://github.com/ImageMagick/ImageMagick6/commit/cbb8c6b8c9c9aaf7b12614fed205aceffceca238)
- relinquish policies on early exit [`f88a836`](https://github.com/ImageMagick/ImageMagick6/commit/f88a8368cdd37c5ee5f33145f12c8ae7b7d30351)
- eliminate compiler warning [`a9da9fe`](https://github.com/ImageMagick/ImageMagick6/commit/a9da9fe653478e19cca8b7bfa2d6fb59241bf0cd)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-85r7-8qr6-54gh [`62c207c`](https://github.com/ImageMagick/ImageMagick6/commit/62c207cd6aefeef4bf139fe6ab5c97e00c904f41)
- https://github.com/ImageMagick/ImageMagick6/issues/420 [`a86cd0f`](https://github.com/ImageMagick/ImageMagick6/commit/a86cd0fbc863b1ddb24ffa9168f68baebf02baa4)
- eliminate compiler warning [`e7a4b30`](https://github.com/ImageMagick/ImageMagick6/commit/e7a4b309d550c4f215685ac8e4ff480c4a6d8b48)
- https://github.com/ImageMagick/ImageMagick/issues/8687 [`6557c8c`](https://github.com/ImageMagick/ImageMagick6/commit/6557c8c594345ee84390890b40106765183009c9)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-7wff-wpr6-vmhm [`4bbc9cf`](https://github.com/ImageMagick/ImageMagick6/commit/4bbc9cf334ec0c136d4aa8c28afab17120cc954c)
- extent was computed in bytes; now in element count [`6a8bdf0`](https://github.com/ImageMagick/ImageMagick6/commit/6a8bdf0d47e2442cb30452ead4b40948928350dd)
- eliminate compiler warning [`1bbc474`](https://github.com/ImageMagick/ImageMagick6/commit/1bbc474ba8f8537fb034ad5271507ed4bfe63057)
- https://github.com/ImageMagick/ImageMagick/issues/8690 [`d574cad`](https://github.com/ImageMagick/ImageMagick6/commit/d574cad57857a39b06cb23611391f33c93d9eb3a)
- eliminate compiler warning [`a2cc3d7`](https://github.com/ImageMagick/ImageMagick6/commit/a2cc3d728783926e5f397c7887cbc0b4d49ccc5e)
- Removed unmaintained vms files. [`281a47c`](https://github.com/ImageMagick/ImageMagick6/commit/281a47c7c0b9ba06c137e0869a767230861bc462)
- Also add a source archive to the release. [`95e86fd`](https://github.com/ImageMagick/ImageMagick6/commit/95e86fd25ca5085d17163215794ea08a8fa43c0c)
- Corrected indentation. [`4d1ebb3`](https://github.com/ImageMagick/ImageMagick6/commit/4d1ebb3002fb3c32abf1c6b6de1484a03cefa9a1)
- Generate SLSA provenance and add it as a release artifact. [`f829403`](https://github.com/ImageMagick/ImageMagick6/commit/f82940344eee73cd18a735fd94d4f8de4085765a)
- https://github.com/ImageMagick/ImageMagick6/issues/420 [`8173c21`](https://github.com/ImageMagick/ImageMagick6/commit/8173c210fc1ea0221150be44459878acd56391cc)
- initialize primitive type [`ea0deb4`](https://github.com/ImageMagick/ImageMagick6/commit/ea0deb4867740c4afc305a0ff9af491bcc91638e)
- Another fix to check for the 32-bit overflow. [`809174c`](https://github.com/ImageMagick/ImageMagick6/commit/809174c1cabf2fdf70df06764def569b23f2a0c2)
- https://github.com/ImageMagick/ImageMagick/issues/8712 [`14a7b0c`](https://github.com/ImageMagick/ImageMagick6/commit/14a7b0cc6414ec0ab359426d9a2f4f5360d530ad)
- free primitive info text if allocation fails [`d26cbd0`](https://github.com/ImageMagick/ImageMagick6/commit/d26cbd0fbb6027d724bc517a56c07d07719b5160)
- slightly more robust overflow check [`de5f9ea`](https://github.com/ImageMagick/ImageMagick6/commit/de5f9ea0ac4ee4b7d31f4b3d0d40dbdc3652d4fd)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-rw3g-wvj6-3p7w [`097cd7e`](https://github.com/ImageMagick/ImageMagick6/commit/097cd7e57ddb795e226c4257e96d3be3aee96421)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-jqq5-8px3-9m6m [`b95030b`](https://github.com/ImageMagick/ImageMagick6/commit/b95030b1a7fc345a5e87dd7f586212a1c2644eb9)
- optimized CheckPrimitiveExtent() method [`fee4892`](https://github.com/ImageMagick/ImageMagick6/commit/fee489246e3b62bff1a946b6d4ef32e81ead4799)
- Set a limit to the kernel order to avoid an overflow resulting in a divide by zero (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vf33-6r7x-66xx) [`7a48e0b`](https://github.com/ImageMagick/ImageMagick6/commit/7a48e0b3107608c7d87a172473cfd5294bc9e81f)
- eliminate compiler warning [`8063851`](https://github.com/ImageMagick/ImageMagick6/commit/8063851f2b0adad74f0b51253edace9bb11f6713)
- eliminate compiler warning [`7431d69`](https://github.com/ImageMagick/ImageMagick6/commit/7431d699e9ebcbb5012fb95e8f0a76e6b21c243f)
- eliminate compiler warning [`d5f1055`](https://github.com/ImageMagick/ImageMagick6/commit/d5f105524212a041f178def4571ac4618107b60e)
- eliminate compiler exception [`3d9fbba`](https://github.com/ImageMagick/ImageMagick6/commit/3d9fbba59081018f6eb9e70e8f597e1929395ac0)
- Added missing check for the list length limit in the PSD decoder (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-cwpj-h54c-xjpx) [`de0f3f1`](https://github.com/ImageMagick/ImageMagick6/commit/de0f3f1ee15c783d139135e93cff212ee37e89af)
- Added early exits when reading all the images would hit the list length limit. [`cdedef6`](https://github.com/ImageMagick/ImageMagick6/commit/cdedef601074ca5b4bbb681e2ec08e21d207de9b)
- Changed the release workflow to automatically update the website after a release. [`018a079`](https://github.com/ImageMagick/ImageMagick6/commit/018a079318b1912d634bf333715a9b4f161931c1)
- stroke-antialiasing is not a valid SVG element [`b3461b9`](https://github.com/ImageMagick/ImageMagick6/commit/b3461b93ff08c685c4c0d872138fb57f9309dcef)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-cr6r-hmj8-pr7r [`1b962d3`](https://github.com/ImageMagick/ImageMagick6/commit/1b962d30cc7ad94d18c5f24c8dbc6d48f534b99d)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-hg5x-pmmv-4q7g [`4662ea8`](https://github.com/ImageMagick/ImageMagick6/commit/4662ea8ac35032010e9f6b1274099f77d48ef041)
- https://github.com/ImageMagick/ImageMagick/pull/8724 [`a07d538`](https://github.com/ImageMagick/ImageMagick6/commit/a07d5389c5c96bd9970af86eefa231895af5e87e)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pfvh-m9xv-8966 [`7736b7c`](https://github.com/ImageMagick/ImageMagick6/commit/7736b7c458d0c694e26023ad4bd3436fc2f951ff)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-g5mf-wqq5-vwg6 [`11ac03e`](https://github.com/ImageMagick/ImageMagick6/commit/11ac03e5485a94a8c1ef06e79e8d77ded1d18d46)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-g5mf-wqq5-vwg6 [`3d57d37`](https://github.com/ImageMagick/ImageMagick6/commit/3d57d37907857d19b026760c47f1ac9c8c091c0d)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-gj92-pwm7-jcmp [`dc45708`](https://github.com/ImageMagick/ImageMagick6/commit/dc45708280447cf3e035a880d04e33ef3fb09520)
- release [`5655ebc`](https://github.com/ImageMagick/ImageMagick6/commit/5655ebcda4d1c933b10288a756c8735facacb22c)

## [6.9.13-46](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-45...6.9.13-46) - 2026-04-21

### Commits

- release [`4ca9438`](https://github.com/ImageMagick/ImageMagick6/commit/4ca94382e849a3c618200c6475ddaa019861d446)

## [6.9.13-45](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-44...6.9.13-45) - 2026-04-21

### Commits

- beta release [`a648a75`](https://github.com/ImageMagick/ImageMagick6/commit/a648a751bda02dfc99b18a5b3a4d5ec3ac60f360)
- eliminate deprecated omp_set_nested() [`5ab02b6`](https://github.com/ImageMagick/ImageMagick6/commit/5ab02b680b9efc260ef9820cb4b2858afcb10448)
- latest autoconf/automake update [`b230ab1`](https://github.com/ImageMagick/ImageMagick6/commit/b230ab11b3ba2861cfd53bbe45529565f1313e83)
- eliminate compiler warning [`064bc8e`](https://github.com/ImageMagick/ImageMagick6/commit/064bc8ef4cc376c8503a28bd318bffe29c187f5d)
- eliminate compiler warning [`5a8dd51`](https://github.com/ImageMagick/ImageMagick6/commit/5a8dd5102556761dc3121ae56fc6007537758617)
- partial patch for https://github.com/ImageMagick/ImageMagick/issues/8674 [`46ac003`](https://github.com/ImageMagick/ImageMagick6/commit/46ac0037cf66095d208761d9f3bbd2e06a44d643)
- support MSYS2 [`c2e1b9f`](https://github.com/ImageMagick/ImageMagick6/commit/c2e1b9f7024ca96ad651048a423ce779089793f5)
- support MSYS2 [`3324457`](https://github.com/ImageMagick/ImageMagick6/commit/33244570747030a870d98f4c43db72ed4118a9de)
- Simplify windows (sym)link check and moved it to nt-base where the rest of the methods are. [`0767cf2`](https://github.com/ImageMagick/ImageMagick6/commit/0767cf2347aea9a5b005087fa4e98a0c97ac8452)
- Fix missing volatile on quantum_info in WriteOnePNGImage [`e0f57dd`](https://github.com/ImageMagick/ImageMagick6/commit/e0f57ddcc5b03b209d0fe72ee3353a633fbb0ec7)
- Updated the Windows dependencies. [`aa8ccdb`](https://github.com/ImageMagick/ImageMagick6/commit/aa8ccdbcc5a0f8a2fb0aae61feb48cb7f11b9b02)
- support namespace::pattern when querying policy rights [`ef753f9`](https://github.com/ImageMagick/ImageMagick6/commit/ef753f9562a0ae25f9dc6963c59bb5836d3cad91)
- cosmetic [`2eb6606`](https://github.com/ImageMagick/ImageMagick6/commit/2eb660671d6887ad4ea2bf2c0a675ae1de6a1f44)
- eliminate compiler warning [`86f7d15`](https://github.com/ImageMagick/ImageMagick6/commit/86f7d1560c24a423d6379a65f694262999dbba29)
- mention symlink system policy [`f4518b5`](https://github.com/ImageMagick/ImageMagick6/commit/f4518b57c773fd7ed0ca5245947eb9417968eb4a)
- Make sure we close the blob. [`ff717c6`](https://github.com/ImageMagick/ImageMagick6/commit/ff717c6dca62ec3d84e45bfce79c7d0ba1db36b1)
- https://github.com/ImageMagick/ImageMagick/issues/8674 [`e349483`](https://github.com/ImageMagick/ImageMagick6/commit/e349483d6ae246950cbe05d0fb7fbe11cde7174a)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-7mxf-ff4f-jj7p [`2b4a06c`](https://github.com/ImageMagick/ImageMagick6/commit/2b4a06cdb9b5b4b8e51247be8b38ea4cbfdfb07c)
- release icon directory [`f82f17e`](https://github.com/ImageMagick/ImageMagick6/commit/f82f17e813b8d1d3988883b3c79b7384e4a1103c)
- check that we have enough coordinates for a round line cap [`7d6c198`](https://github.com/ImageMagick/ImageMagick6/commit/7d6c198b0037cb066b9051a29f91bad5946c27b4)
- update exception message [`3fce5ff`](https://github.com/ImageMagick/ImageMagick6/commit/3fce5ff546372f3b390e27a0d9e1007c883d67b8)
- evaluate each requested right independently and combine them [`cd604d3`](https://github.com/ImageMagick/ImageMagick6/commit/cd604d3ebf37daecc645d18ffadefc8de6148795)
- do not call ThrowFatalException() [`67aa9cf`](https://github.com/ImageMagick/ImageMagick6/commit/67aa9cf4176ae7829d1586163814b7d0cdc97e30)
- eliminate compiler warning [`aa57e3e`](https://github.com/ImageMagick/ImageMagick6/commit/aa57e3e14d7d6345d7ca75734206f2a06b1e917b)
- cosmetic [`5c2391f`](https://github.com/ImageMagick/ImageMagick6/commit/5c2391f1d0916ddc6d7f42374885abf8eabf4499)
- check for 1 linecap point [`566f3c5`](https://github.com/ImageMagick/ImageMagick6/commit/566f3c562458e39a4662aa41f6d5f7dfde35244d)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-v67w-737x-v2c9 [`b6c01a5`](https://github.com/ImageMagick/ImageMagick6/commit/b6c01a5a23f1e350ebe2db78c7cc326db2e320c9)
- Updated the Windows dependencies. [`6b9db13`](https://github.com/ImageMagick/ImageMagick6/commit/6b9db133cb121d6423733290f7637faa19e72b53)
- support PDC compare metric [`0842bbe`](https://github.com/ImageMagick/ImageMagick6/commit/0842bbea9fffb5c3c521e9c58817e01532d49013)
- release [`286d043`](https://github.com/ImageMagick/ImageMagick6/commit/286d0432238173327f7c594e30bbc5b0ea988f64)

## [6.9.13-44](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-43...6.9.13-44) - 2026-04-12

### Merged

- build(deps): bump ImageMagick/code-signing-action from 1.0.0 to 1.0.1 [`#412`](https://github.com/ImageMagick/ImageMagick6/pull/412)
- build(deps): bump github/codeql-action from 4.32.6 to 4.35.1 [`#411`](https://github.com/ImageMagick/ImageMagick6/pull/411)
- build(deps): bump msys2/setup-msys2 from 2.30.0 to 2.31.0 [`#410`](https://github.com/ImageMagick/ImageMagick6/pull/410)
- Bump actions/download-artifact from 8.0.0 to 8.0.1 [`#409`](https://github.com/ImageMagick/ImageMagick6/pull/409)

### Commits

- beta release [`bfdc9dd`](https://github.com/ImageMagick/ImageMagick6/commit/bfdc9dd50295650be9af4862843781df9898c8dc)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-x9h5-r9v2-vcww [`53db956`](https://github.com/ImageMagick/ImageMagick6/commit/53db9565c648e71733a5c2cc2a4e8e8a4347d9cd)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-fwvm-ggf6-2p4x [`4a8819a`](https://github.com/ImageMagick/ImageMagick6/commit/4a8819a0e1c2768d592cb6e8584cadecf9cf536e)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pcvx-ph33-r5vv [`140fc7b`](https://github.com/ImageMagick/ImageMagick6/commit/140fc7b01fa7d870b3bc8453fb7adccfb7c1e202)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-cr67-pvmx-2pp2 [`d398a4b`](https://github.com/ImageMagick/ImageMagick6/commit/d398a4b5290a9729e2e5bf36b4d2b2fb71c9d8bb)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-q8h3-jv9v-57qx [`cb02de6`](https://github.com/ImageMagick/ImageMagick6/commit/cb02de6a5b527edc51982408ad719d76c6699d78)
- sync image pixels before writing [`d04dd8a`](https://github.com/ImageMagick/ImageMagick6/commit/d04dd8abd489f70b73beafaa335b19fcb48eeaa5)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-26qp-ffjh-2x4v [`4b265a7`](https://github.com/ImageMagick/ImageMagick6/commit/4b265a742949437a55e344a3ff694281af266190)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-98cp-rj9f-6v5g [`54a9115`](https://github.com/ImageMagick/ImageMagick6/commit/54a91150a5a02c524c6af0b56b22ed0f200a248f)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-cr67-pvmx-2pp2 [`149326d`](https://github.com/ImageMagick/ImageMagick6/commit/149326dd993e8833e42e35d21bacaa0c98e11c34)
- Restored check that was removed by accident in the GHSA-pcvx-ph33-r5vv patch. [`8d73954`](https://github.com/ImageMagick/ImageMagick6/commit/8d73954bf7e13a352e71a32cf7d18905577f17e8)
- check pixel sync return status [`98153ba`](https://github.com/ImageMagick/ImageMagick6/commit/98153baf2e6cc16a0613c3c49a355fcb6313decb)
- the filename must be at least MagickPathExtent characters [`0317ede`](https://github.com/ImageMagick/ImageMagick6/commit/0317ede9ac8c75a8ddb3f67d59d4d48725a40662)
- file pattern is write only [`b0c644b`](https://github.com/ImageMagick/ImageMagick6/commit/b0c644b2846390601721011b0d6efba4178bc976)
- Run dependabot daily instead. [`e0aa13a`](https://github.com/ImageMagick/ImageMagick6/commit/e0aa13adf94d495d6812094d063821689a13618b)
- Corrected version check. [`52c0199`](https://github.com/ImageMagick/ImageMagick6/commit/52c01994906768fa44e8a102f4d0208e7311698d)
- Corrected the name of the policy. [`f595bec`](https://github.com/ImageMagick/ImageMagick6/commit/f595bec1bb68cd9646aeb39180b09f72074a3981)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pmpg-6pww-fg6q [`60b4e60`](https://github.com/ImageMagick/ImageMagick6/commit/60b4e60841b429d719c59144e2505c8b0135367d)
- reset VID filename [`6e6909c`](https://github.com/ImageMagick/ImageMagick6/commit/6e6909cd16f91b061c16e39cf4ec1e4fbaf4fc72)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-x928-4434-crqj [`28ed1c9`](https://github.com/ImageMagick/ImageMagick6/commit/28ed1c9993fe437a44c00bee2ee20d58f7e0204c)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pwg5-6jfc-crvh [`4c782c7`](https://github.com/ImageMagick/ImageMagick6/commit/4c782c770894fc19029d4408a4de37cc491c7c25)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-2442-cq27-vf6x [`ba641c3`](https://github.com/ImageMagick/ImageMagick6/commit/ba641c3c3d5ac6f3b1a59eeba0dad5d42f87dd79)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-r83h-crwp-3vm7 [`ccf3cff`](https://github.com/ImageMagick/ImageMagick6/commit/ccf3cffe819616b39374594a7b5389fc2d49260d)
- eliminate compiler warning [`1453e19`](https://github.com/ImageMagick/ImageMagick6/commit/1453e19a68a64f58208495ea02dd7fd17fd90896)
- eliminate compiler warning [`c4c66aa`](https://github.com/ImageMagick/ImageMagick6/commit/c4c66aa66ffed48321e287584cf336d8230db3d7)
- release [`9da424b`](https://github.com/ImageMagick/ImageMagick6/commit/9da424baef0c23b1b05678b2c31102e35313adc5)

## [6.9.13-43](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-42...6.9.13-43) - 2026-03-22

### Merged

- Bump github/codeql-action from 4.32.2 to 4.32.6 [`#403`](https://github.com/ImageMagick/ImageMagick6/pull/403)

### Commits

- beta release [`18b864a`](https://github.com/ImageMagick/ImageMagick6/commit/18b864a9e3b507318e6d9b7def91308776e592d7)
- cosmetic [`f022160`](https://github.com/ImageMagick/ImageMagick6/commit/f022160dc0fcf3c421b9d6098139e492ff271e91)
- Back port fix for https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5ggv-92r5-cp4p [`f33c585`](https://github.com/ImageMagick/ImageMagick6/commit/f33c585ed9da768e8e1a88d40302dc7b3480a934)
- https://github.com/ImageMagick/ImageMagick/issues/8624 [`0173f0a`](https://github.com/ImageMagick/ImageMagick6/commit/0173f0a975796b8cc3256ba337540fcedc2f1a47)
- https://github.com/ImageMagick/ImageMagick/issues/8630 [`0155663`](https://github.com/ImageMagick/ImageMagick6/commit/015566340014d298179fe88f457244b238bdc11b)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-9r56-3gjq-hqf7 [`1adc49f`](https://github.com/ImageMagick/ImageMagick6/commit/1adc49fac3041620abe11fcb06524d33d9dbd035)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8793-7xv6-82cf [`3ed2120`](https://github.com/ImageMagick/ImageMagick6/commit/3ed2120f70ee9ff0c6cac2375e5821c52c381b4c)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-mw3m-pqr2-qv7c [`143f95c`](https://github.com/ImageMagick/ImageMagick6/commit/143f95c6e3fe53d5dd83ac0b036136cdf2a54ae0)
- tweak MINGW conditional compile [`f4df2b9`](https://github.com/ImageMagick/ImageMagick6/commit/f4df2b9a0cfc8c373f971f6f16cafb524926d765)
- https://github.com/ImageMagick/ImageMagick/issues/8632 [`05ecddf`](https://github.com/ImageMagick/ImageMagick6/commit/05ecddfa75778a42404c4df2a32a2e4d1a89439e)
- https://github.com/ImageMagick/ImageMagick/discussions/6914 [`13ab787`](https://github.com/ImageMagick/ImageMagick6/commit/13ab78783793bf57d8182285ea602693c75841dd)
- support "open" on Mac OS X [`5d851e8`](https://github.com/ImageMagick/ImageMagick6/commit/5d851e8c46e2517bbfc0936a77412b6766f26769)
- Updated configure. [`4fa4d29`](https://github.com/ImageMagick/ImageMagick6/commit/4fa4d295fc196a9c60747319797b0fdc1976a2d7)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-mw3m-pqr2-qv7c [`3bdfa6a`](https://github.com/ImageMagick/ImageMagick6/commit/3bdfa6a73a6c0ba5f2d0986cd2a1892c37f796f3)
- sync pixels before writing if ping is enabled [`53d5f61`](https://github.com/ImageMagick/ImageMagick6/commit/53d5f618eb369d4756dfd5d4beb05e7f3f3b2fcf)
- sync pixels [`0990955`](https://github.com/ImageMagick/ImageMagick6/commit/09909551f96a419904106052274de3582b884bcc)
- https://github.com/ImageMagick/ImageMagick/issues/8630 [`fe48470`](https://github.com/ImageMagick/ImageMagick6/commit/fe484703209b16b5f394c558d539c51091c04ec8)
- https://github.com/ImageMagick/ImageMagick/issues/8630 [`6070fb5`](https://github.com/ImageMagick/ImageMagick6/commit/6070fb539870581280fb71385e11d4e56d3f0773)
- Updated the Windows dependencies. [`376fc0b`](https://github.com/ImageMagick/ImageMagick6/commit/376fc0baa90eaf9577fa4bb2a4e85fbc8c91a4d8)
- sync pixels within JPEG coder [`beb308c`](https://github.com/ImageMagick/ImageMagick6/commit/beb308c6b413b08011cc8321d0f4245fab948a9b)
- release [`0c99e02`](https://github.com/ImageMagick/ImageMagick6/commit/0c99e02008d52f118627c51bb97538ecf0c2a01d)

## [6.9.13-42](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-41...6.9.13-42) - 2026-03-15

### Merged

- Bump actions/download-artifact from 7 to 8 [`#401`](https://github.com/ImageMagick/ImageMagick6/pull/401)
- Bump actions/upload-artifact from 6 to 7 [`#400`](https://github.com/ImageMagick/ImageMagick6/pull/400)

### Commits

- beta release [`92c0cab`](https://github.com/ImageMagick/ImageMagick6/commit/92c0cab91568a2f83ec50a1e7ecd56f276858d11)
- Add cast to unsigned char helper method to check for out of band data [`a9973ce`](https://github.com/ImageMagick/ImageMagick6/commit/a9973cec2ebb2fd9a82b45976bc7cf8f062e4a0f)
- eliminate compiler warning [`ca1e751`](https://github.com/ImageMagick/ImageMagick6/commit/ca1e751c9765ebd80ac312fb175c840064df3a41)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-rwgm-46rq-f86h [`f76e4a6`](https://github.com/ImageMagick/ImageMagick6/commit/f76e4a602f5f82f8c29f3611797b4adfec0b0064)
- https://github.com/ImageMagick/ImageMagick/issues/8609 [`bc0bfdd`](https://github.com/ImageMagick/ImageMagick6/commit/bc0bfdd32575cfc7cc80bf27656aff8f5db17595)
- eliminate compiler warnings [`2201912`](https://github.com/ImageMagick/ImageMagick6/commit/22019128113db9eaa601fd9bd700d99025496a5d)
- Updated the Windows dependencies. [`749f74e`](https://github.com/ImageMagick/ImageMagick6/commit/749f74eb4f69e228ede68044411292993dd887f5)
- https://github.com/ImageMagick/ImageMagick/discussions/8608 [`bf17cc2`](https://github.com/ImageMagick/ImageMagick6/commit/bf17cc2f58323ba7eea5af82b2cdf2b8a50384d9)
- Pin all actions. [`3e13fcb`](https://github.com/ImageMagick/ImageMagick6/commit/3e13fcbfa01b6155f8f048d5b3cbe83af1c7342e)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-354p-2qx7-jg9g [`a04a9a5`](https://github.com/ImageMagick/ImageMagick6/commit/a04a9a514c70c9533ccb9f6ff80102a1b9a6445b)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-354p-2qx7-jg9g [`e6b8021`](https://github.com/ImageMagick/ImageMagick6/commit/e6b8021aac5024b7bc2627b191fef4654e8ae0ff)
- Corrected check for overflow of resource requests. [`b8a983f`](https://github.com/ImageMagick/ImageMagick6/commit/b8a983f9f694d51e606be4f1226881249900c476)
- cosmetic [`6a660e6`](https://github.com/ImageMagick/ImageMagick6/commit/6a660e6e06ee68977b96972d0a3f33ddb9e9aceb)
- https://github.com/ImageMagick/ImageMagick/discussions/8603 [`66e303b`](https://github.com/ImageMagick/ImageMagick6/commit/66e303bb7a61322c962c7cd864f4d89a1647add0)
- https://github.com/ImageMagick/ImageMagick/discussions/5807 [`998cdc0`](https://github.com/ImageMagick/ImageMagick6/commit/998cdc0387cef25d38709984bdde0125b83f867a)
- sanitize clip path name [`0c43ba5`](https://github.com/ImageMagick/ImageMagick6/commit/0c43ba5585c1655d31f2febcca3ba10cafc5ab47)
- use descriptive quote, CMD_QUOTE [`0a013c7`](https://github.com/ImageMagick/ImageMagick6/commit/0a013c789144065a57e089bc4d9e9b2b474a96ed)
- correct kernel width casting [`73cf30f`](https://github.com/ImageMagick/ImageMagick6/commit/73cf30f3364a328a222f4f923d6a1173eac1971d)
- shell quoting [`b3ae3de`](https://github.com/ImageMagick/ImageMagick6/commit/b3ae3dedfe01da80e2acf03f25fd5823b290ceae)
- release [`8a3befa`](https://github.com/ImageMagick/ImageMagick6/commit/8a3befa95b3dc39dd692739d6a8e7cd9fcff9491)

## [6.9.13-41](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-40...6.9.13-41) - 2026-03-08

### Merged

- coders/stegano.c: destroy watermark image prior to throwing exception [`#398`](https://github.com/ImageMagick/ImageMagick6/pull/398)

### Commits

- beta release [`88b6495`](https://github.com/ImageMagick/ImageMagick6/commit/88b649563ceac77d3e6d9ab18f73f63ef27a8731)
- jumbo security patch [`6a602fb`](https://github.com/ImageMagick/ImageMagick6/commit/6a602fb36f181a0089848344a3b0d79fc6155a2b)
- cosmetic [`89f9edb`](https://github.com/ImageMagick/ImageMagick6/commit/89f9edb242b202626b2cab5c4988122b85ac906a)
- eliminate compiler warning [`3f15e69`](https://github.com/ImageMagick/ImageMagick6/commit/3f15e69116e35eafe6e317837b7fd26806ba6f41)
- eliminate compiler warning [`df35b3f`](https://github.com/ImageMagick/ImageMagick6/commit/df35b3f2f022bbd27416115ab650cf46c91b43fa)
- eliminate compile warning [`55d3e98`](https://github.com/ImageMagick/ImageMagick6/commit/55d3e98e93c6617d9a68a1a82fc265ffe540b800)
- check for write overflow [`4392c71`](https://github.com/ImageMagick/ImageMagick6/commit/4392c718dd34657ddf756a0470494c1f4f4e0088)
- if only Windows properly support POSIX [`f424732`](https://github.com/ImageMagick/ImageMagick6/commit/f4247329e31b865f6167a21e3174dcf73565aca7)
- revert [`7470bbe`](https://github.com/ImageMagick/ImageMagick6/commit/7470bbe674a221a6b89285113eb82d946dde2412)
- mode is S_MODE [`a0f64c4`](https://github.com/ImageMagick/ImageMagick6/commit/a0f64c48b351b702b624855ddc24e976030405dd)
- Updated the Windows dependencies. [`8effffe`](https://github.com/ImageMagick/ImageMagick6/commit/8effffe4bf0b9c8cc566e9268a57d1efb894bb02)
- Added checks for overflows. [`bf6c45a`](https://github.com/ImageMagick/ImageMagick6/commit/bf6c45aa495827f9db503d36a5e998a4e2610b6a)
- Added checks to avoid possible stack corruption (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-932h-jw47-73jm) [`f6cd30e`](https://github.com/ImageMagick/ImageMagick6/commit/f6cd30e0493635eb0b8a4e3dd93c1ac14a35a7e9)
- https://github.com/ImageMagick/ImageMagick/pull/8583 [`f5fd4ef`](https://github.com/ImageMagick/ImageMagick6/commit/f5fd4efa98d4dc3950a52bb18962628404153705)
- https://github.com/ImageMagick/ImageMagick/issues/8584 [`4a261a5`](https://github.com/ImageMagick/ImageMagick6/commit/4a261a56aed44414aceff74a55584fd04aa2fda1)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qpg4-j99f-8xcg [`42e5a37`](https://github.com/ImageMagick/ImageMagick6/commit/42e5a37eeb60ca4fdede5060c0aa60802c2dc701)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-rx45-gh58-4hw3 [`d3c5d6c`](https://github.com/ImageMagick/ImageMagick6/commit/d3c5d6c8b8af459ae70db8337c416027dc4775bd)
- https://github.com/ImageMagick/ImageMagick/pull/8573 [`c54e9b3`](https://github.com/ImageMagick/ImageMagick6/commit/c54e9b365118972f939b0efcdd5087e106eb8945)
- eliminate compiler warning [`2e7b5ed`](https://github.com/ImageMagick/ImageMagick6/commit/2e7b5ed6cd6ce8e36bb4aa5f5faa7102948ff139)
- https://github.com/ImageMagick/ImageMagick/pull/8588 [`b8ff497`](https://github.com/ImageMagick/ImageMagick6/commit/b8ff497aef5e0290d1412488a033144bf1679eaa)
- https://github.com/ImageMagick/ImageMagick/pull/8587 [`aed67ca`](https://github.com/ImageMagick/ImageMagick6/commit/aed67ca926ebc53c562a5776a14d3ddb433d891e)
- Simplify code. [`a819965`](https://github.com/ImageMagick/ImageMagick6/commit/a81996583082551b95496f325ede2450b4970212)
- Removed unnecessary null checks. [`236cd0b`](https://github.com/ImageMagick/ImageMagick6/commit/236cd0b83bd812cad3f294f622c7490ca876250b)
- Added extra check. [`b13562f`](https://github.com/ImageMagick/ImageMagick6/commit/b13562f805d36de13c7c66c5fca6a6505495aae1)
- Use default methods to check overflows. [`b3a7f4d`](https://github.com/ImageMagick/ImageMagick6/commit/b3a7f4d44c6656794bfa1ee0bfbe1f5692ca8d82)
- Apply patches from ImageMagick 7. [`0ba0cde`](https://github.com/ImageMagick/ImageMagick6/commit/0ba0cde7ce04d59b9835609bc0e90c1f4000e707)
- Corrected the overflow check that can cause issues on 32-bit systems (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-56jp-jfqg-f8f4) [`fa85920`](https://github.com/ImageMagick/ImageMagick6/commit/fa85920aa28ee1887cc3c5d7d5272b3650d3b168)
- Updated action that signs the binaries. [`fde7dfe`](https://github.com/ImageMagick/ImageMagick6/commit/fde7dfeb0c702124ef0abd120797224ea8e7bbad)
- Set status to false to make sure the rest of the content is no longer parsed. [`f089279`](https://github.com/ImageMagick/ImageMagick6/commit/f089279cf9cb5bbc0532078aa3aaf7d7625307d1)
- Added extra check to prevent overflow that could result in a heap over-write (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qmw5-2p58-xvrc) [`3875619`](https://github.com/ImageMagick/ImageMagick6/commit/3875619331d2c7c74a80d34665cbc06e6ed4359a)
- Use properties instead of a global splaytree to solve a rare race condition. [`919fb70`](https://github.com/ImageMagick/ImageMagick6/commit/919fb703dbdfbc50b4699dde3c46cb03111f65ae)
- Added extra check to prevent out of bounds write when color reduction fails (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-49hx-7656-jpg3) [`812ff3e`](https://github.com/ImageMagick/ImageMagick6/commit/812ff3ef91967d367aa7a087a31b94f3b2a267ee)
- Added missing call to SetImageExtent. [`3e14e0b`](https://github.com/ImageMagick/ImageMagick6/commit/3e14e0bc4b5e18fb3cd8a7a299bd60e6bafca035)
- release [`565c4bb`](https://github.com/ImageMagick/ImageMagick6/commit/565c4bbe2950345e5d03a109db7bd7d833c55208)

## [6.9.13-40](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-39...6.9.13-40) - 2026-02-22

### Commits

- release [`1a7a027`](https://github.com/ImageMagick/ImageMagick6/commit/1a7a0276812cfdaac05cf88b811091ba2ff957f9)

## [6.9.13-39](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-38...6.9.13-39) - 2026-02-22

### Commits

- beta release [`9d48f42`](https://github.com/ImageMagick/ImageMagick6/commit/9d48f422ac13519c37425bbb74773e2d47b8f3bb)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pqgj-2p96-rx85 [`75904c3`](https://github.com/ImageMagick/ImageMagick6/commit/75904c39049ec0b8d81eb7131bb05c0b23ad3189)
- https://github.com/ImageMagick/ImageMagick/issues/8538 [`56c9250`](https://github.com/ImageMagick/ImageMagick6/commit/56c925098ff08658072677cefef336e85a5f1992)
- https://github.com/ImageMagick/ImageMagick/issues/8537 [`ded6ab0`](https://github.com/ImageMagick/ImageMagick6/commit/ded6ab081c0b7b0fe36b87e5b150c314dec44042)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-wg3g-gvx5-2pmv [`c47b28f`](https://github.com/ImageMagick/ImageMagick6/commit/c47b28f700fc454e4f7c16e197a55149120697ea)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-wg3g-gvx5-2pmv [`151dcb4`](https://github.com/ImageMagick/ImageMagick6/commit/151dcb4f0246d1285cbd756a1f32797894ad5da5)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-273h-m46v-96q4 [`f4976eb`](https://github.com/ImageMagick/ImageMagick6/commit/f4976eb8efe87009eec7cb12f62a3abd1cef4881)
- https://github.com/ImageMagick/ImageMagick/discussions/8540 [`0d4358f`](https://github.com/ImageMagick/ImageMagick6/commit/0d4358f27ade2f08c6a8b126485086b2e8dd6135)
- No longer allow mutations on the first image of the list (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-jv4p-gjwq-9r2j [`95db8ba`](https://github.com/ImageMagick/ImageMagick6/commit/95db8ba0f445a798e823a86acdebe97de73de449)
- Fixed out of bounds read in multiple coders that read raw pixel data (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-jv4p-gjwq-9r2j) [`44b3140`](https://github.com/ImageMagick/ImageMagick6/commit/44b3140f3414ebc02c5fa8b80551f7d33950a87a)
- Added overflow checks. [`b98076b`](https://github.com/ImageMagick/ImageMagick6/commit/b98076b787062455af79b82154fb61200f1e90cc)
- Initialize the pixels with empty values to prevent possible heap information disclosure (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-96pc-27rx-pr36) [`38872ec`](https://github.com/ImageMagick/ImageMagick6/commit/38872ec2a70084813883ea152f18497911823c18)
- Updated the Windows dependencies. [`0aa40f2`](https://github.com/ImageMagick/ImageMagick6/commit/0aa40f225172f4e5b80df8ee929626388f754694)
- Run checks before accessing the image (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-fwqw-2x5x-w566). [`e5d3ca6`](https://github.com/ImageMagick/ImageMagick6/commit/e5d3ca6dfb76dccb5bdf73c74135e0fde2f9d0b7)
- Minor change to improve the readability. [`4a07625`](https://github.com/ImageMagick/ImageMagick6/commit/4a0762540eeff0e1f2e58966cb07797a323ad73e)
- More changes to improve the readability. [`621b8d8`](https://github.com/ImageMagick/ImageMagick6/commit/621b8d831aa2922c6237cde35f86df78807494dc)
- Corrected loop initialization to prevent out of bounds read (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-wrhr-rf8j-r842) [`5204a16`](https://github.com/ImageMagick/ImageMagick6/commit/5204a166fd2463905025378303c7e3715163d0e7)
- block fd: filenames in security policies [`2c2f87d`](https://github.com/ImageMagick/ImageMagick6/commit/2c2f87de5330cd895fab9ea6228577b30acd1c7a)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-xg29-8ghv-v4x [`dc8a545`](https://github.com/ImageMagick/ImageMagick6/commit/dc8a545552416daa42b6b641d25582efae1139b0)
- jumbo security patch: addresses memory leak, stack overflow, out-of-bounds, integer overflow, OOB read [`b4c3761`](https://github.com/ImageMagick/ImageMagick6/commit/b4c37614b6da7695cb4f5b3c6e326a37bdf2b1a9)
- fix compiler exception [`f684b06`](https://github.com/ImageMagick/ImageMagick6/commit/f684b06dd8ff5f85165742c4cfb0dcf68f0c39df)
- fix compiler exception [`61f78d1`](https://github.com/ImageMagick/ImageMagick6/commit/61f78d14649459c05a60d9da5b84578f13e73758)
- fix compiler exception [`1755e09`](https://github.com/ImageMagick/ImageMagick6/commit/1755e0989415926735c36e00864a835d5d945704)
- fix compiler exception [`23d4ac6`](https://github.com/ImageMagick/ImageMagick6/commit/23d4ac68cb2b4dc4df7cb74dd507c16c7c2edc09)
- fix compiler exception [`2711149`](https://github.com/ImageMagick/ImageMagick6/commit/271114985c9a1a4479c2f4bdadf468daaa2d4af0)
- fix compiler exception [`bb0759e`](https://github.com/ImageMagick/ImageMagick6/commit/bb0759e33ad5fe2d4a349a287937d9a3a40a08f5)
- fix compiler exception [`963cd07`](https://github.com/ImageMagick/ImageMagick6/commit/963cd0771923f4aabfe9047eab0752d88829bcdd)
- block SVG image format [`d5525c2`](https://github.com/ImageMagick/ImageMagick6/commit/d5525c2781e3bd9ea3c0466fccb436b5d791e24e)
- prevent infinite recursion [`a9cfd9d`](https://github.com/ImageMagick/ImageMagick6/commit/a9cfd9de02ff12bc9b180e1acfbcee9c1cd599f9)
- utilize a global Splay tree to guard against recursion [`9795300`](https://github.com/ImageMagick/ImageMagick6/commit/9795300c611926fc895dd4e02a34ce185d8ed651)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-543g-8grm-9cw6 [`44c687d`](https://github.com/ImageMagick/ImageMagick6/commit/44c687dee38eb1a8053facb4a33dfa1e255875ea)
- ... [`8d939cc`](https://github.com/ImageMagick/ImageMagick6/commit/8d939cc6a89a68a22054cf151ec9a6a89f81ff72)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-xg29-8ghv-v4xr [`9dd1ce6`](https://github.com/ImageMagick/ImageMagick6/commit/9dd1ce6d8c1f66971cef275fb31cc079b9f4e186)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-p863-5fgm-rgq4 [`93a38e3`](https://github.com/ImageMagick/ImageMagick6/commit/93a38e3a7bfb7a492409275321eca94df7cd03a7)
- https://github.com/ImageMagick/ImageMagick/issues/8552 [`4c78305`](https://github.com/ImageMagick/ImageMagick6/commit/4c78305165c97451b1e1534727c5aa8da31f3be3)
- fix potential memory leak [`d85fa46`](https://github.com/ImageMagick/ImageMagick6/commit/d85fa466cc281d8b11e466d7b34420ad3069bab3)
- prevent a possible integer overflow [`0fb76f7`](https://github.com/ImageMagick/ImageMagick6/commit/0fb76f7cf61cd4fe7ed4c9042c2f6ee5870e6dba)
- https://github.com/ImageMagick/ImageMagick/issues/8553 [`9d2c692`](https://github.com/ImageMagick/ImageMagick6/commit/9d2c692d2271b2933654b4fc2892316b68d4c64b)
- https://github.com/ImageMagick/ImageMagick/issues/8555 [`3e8b933`](https://github.com/ImageMagick/ImageMagick6/commit/3e8b933dc3dab1ce898757e1d37cd5a4663e0b39)
- Corrected check for symlink. [`8b61d5e`](https://github.com/ImageMagick/ImageMagick6/commit/8b61d5e7448791fa6c26e6992043f1682b0585a5)
- Added missing null check. [`46cd618`](https://github.com/ImageMagick/ImageMagick6/commit/46cd6189b5532363426f6e32b87c3d7012b4773e)
- Set the count during the loop to make sure RelinquishIconDirectory frees the correct number of icons. [`df23f06`](https://github.com/ImageMagick/ImageMagick6/commit/df23f0696708ef182611e9d3fda67f5b9da75a87)
- https://github.com/ImageMagick/ImageMagick/issues/8556 [`370cdbd`](https://github.com/ImageMagick/ImageMagick6/commit/370cdbdfd5ede94c2136d4cf20fe1aab21e38388)
- eliminate compiler warning [`07bcf96`](https://github.com/ImageMagick/ImageMagick6/commit/07bcf96a17da0ef15dc61119dfad8e2ca6a9ea6d)
- protect against relative paths [`af5be57`](https://github.com/ImageMagick/ImageMagick6/commit/af5be57c6efe5b24ef7255bd9c7833198808173f)
- correct glob expression [`84c3fbd`](https://github.com/ImageMagick/ImageMagick6/commit/84c3fbdceaf371cdcf2e2fa6687eeb9dcaaafd8b)
- clarify path policy [`7255c80`](https://github.com/ImageMagick/ImageMagick6/commit/7255c804cc410273cd48a3bd89c501744618ddd3)
- Added missing calls to DestroyImageInfo. [`98c2bb3`](https://github.com/ImageMagick/ImageMagick6/commit/98c2bb328e58a89e9dfe8cd5fed2a8a1bdc66402)
- https://github.com/ImageMagick/ImageMagick/issues/8557 [`139277a`](https://github.com/ImageMagick/ImageMagick6/commit/139277a18ac5789af4884def93f41299655bcfaa)
- Moved all windows implementations in utility-private to nt-base-private. [`b0ae527`](https://github.com/ImageMagick/ImageMagick6/commit/b0ae527eb18bf039e6ec2c799a4b147a049abd31)
- Use CreateWidePath instead. [`82a579b`](https://github.com/ImageMagick/ImageMagick6/commit/82a579bf1e4f37d3714e4add4c975ca24d7bde11)
- Corrected method name. [`bd0fc7c`](https://github.com/ImageMagick/ImageMagick6/commit/bd0fc7c14565bb94f599bb1dc4615fa61b602cd9)
- Improved the NTRealPathWide implementation. [`8d93e68`](https://github.com/ImageMagick/ImageMagick6/commit/8d93e684b8dd0d98a68f0999f5215d16331274fa)
- Added comment about the limitations of realpath. [`07d2168`](https://github.com/ImageMagick/ImageMagick6/commit/07d2168b0fa494763b21b4d67d903f176a738402)
- Silence warning. [`3227e4e`](https://github.com/ImageMagick/ImageMagick6/commit/3227e4e1c4dbc39db944a509a048fe336712ec4c)
- Fix for our MSYS2 build. [`46f6f8f`](https://github.com/ImageMagick/ImageMagick6/commit/46f6f8fe2e1519010be2d26805ecd27b0ec06444)
- Patches to use the same logic as ImageMagick 7. [`cda2a0c`](https://github.com/ImageMagick/ImageMagick6/commit/cda2a0c7439cfa21d6ddd3ccab5b1ff9ad72cdd1)
- Fixed out of bound read with negative pixel index (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vpxv-r9pg-7gpr) [`66d3a64`](https://github.com/ImageMagick/ImageMagick6/commit/66d3a6497eb89b3ce2a7b86cc23be6d69bce9220)
- Prevent memory leak in early exits (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-g2pr-qxjg-7r2w) [`29aeed7`](https://github.com/ImageMagick/ImageMagick6/commit/29aeed740553ed4e5c544e101ac468be55a919ff)
- Fixed NULL pointer dereference in ReadSFWImage (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-p33r-fqw2-rqmm) [`b2b4f01`](https://github.com/ImageMagick/ImageMagick6/commit/b2b4f0107ba3a4427f1b5ded803c1d2cc77f2a89)
- Added extra check to prevent out of bounds heap write on 32-bit systems (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6j5f-24fw-pqp4) [`5e28bb2`](https://github.com/ImageMagick/ImageMagick6/commit/5e28bb254210580ac12234cc9ba4ae57c193129c)
- Fixed possible memory leak (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-3q5f-gmjc-38r8) [`073e3e3`](https://github.com/ImageMagick/ImageMagick6/commit/073e3e31bb8f3646db365994cf618e998853bef7)
- Disable multithreading when reading svg and msl files because of the splay tree. [`cd1e49f`](https://github.com/ImageMagick/ImageMagick6/commit/cd1e49faa37a769ab1848fb5b0db4f1d1d814f04)
- https://github.com/ImageMagick/ImageMagick/pull/8561 [`9489fe2`](https://github.com/ImageMagick/ImageMagick6/commit/9489fe2db127f13ef8b1b473ac4cb408ca14ea3b)
- latest automake/autoconf updates [`bc22bce`](https://github.com/ImageMagick/ImageMagick6/commit/bc22bce643f8d91b98fe83ccf3b463b650f9a40d)
- Fixed possible memory leak in multiple coders that write raw pixel data (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-wfx3-6g53-9fgc) [`eeab391`](https://github.com/ImageMagick/ImageMagick6/commit/eeab39181be971c1b5871dbb82a3d2a666454772)
- Properly escape strings when creating an MVG file in the internal SVG decoder (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-xpg8-7m6m-jf56) [`4b7a043`](https://github.com/ImageMagick/ImageMagick6/commit/4b7a043eb0fdf233ea9ecf237bcb009c16a354cd)
- set cache type to undefined if cache resources are exhausted [`67778a6`](https://github.com/ImageMagick/ImageMagick6/commit/67778a697216aa2bfc2ccfd2f0282c04c7b4872e)
- revert and correct documentation instead [`ff5a452`](https://github.com/ImageMagick/ImageMagick6/commit/ff5a45243618c0a247a952fb2656f9519f5b1735)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-7355-pwx2-pm84 [`7fc7208`](https://github.com/ImageMagick/ImageMagick6/commit/7fc7208f8f3073d768b8b1658fd6ecda1ef6e1c5)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-x2j6-6h5m-gjg4 [`f2fcfa6`](https://github.com/ImageMagick/ImageMagick6/commit/f2fcfa658af74122ab7f13ec05f240cac58705a5)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-mqfc-82jx-3mr2 [`9934068`](https://github.com/ImageMagick/ImageMagick6/commit/99340686966580c06a1599e247dc41fb59a430c8)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-782x-jh29-9mf7 [`d2e9906`](https://github.com/ImageMagick/ImageMagick6/commit/d2e99064d65f5955f39d92e4b208089409118683)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-42p5-62qq-mmh7 [`a842cd8`](https://github.com/ImageMagick/ImageMagick6/commit/a842cd896a19744b5577b6113990faaae14569b0)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-v7g2-m8c5-mf84 [`d186398`](https://github.com/ImageMagick/ImageMagick6/commit/d186398f2c2f06692dc18eaf781042368c6659a5)
- Moved allocation to fix possible memory leak when at recursion depth. [`883070b`](https://github.com/ImageMagick/ImageMagick6/commit/883070b1c9ea41386fe21deb84160348fa5672b6)
- Fixed out of bound read with negative pixel index (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vpxv-r9pg-7gpr) [`abfbcfe`](https://github.com/ImageMagick/ImageMagick6/commit/abfbcfe8e7884deb3560c74569c96ee4b068f3a6)
- https://github.com/ImageMagick/ImageMagick/issues/8562 [`7d7ae82`](https://github.com/ImageMagick/ImageMagick6/commit/7d7ae8257d93e60e1ecfb71b5f6c549c2a7f0f4e)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-x2j6-6h5m-gjg4 [`aaeca95`](https://github.com/ImageMagick/ImageMagick6/commit/aaeca951dafa3653560f57ff8b2754eb1db4a04a)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-xxw5-m53x-j38c [`0d0ecfc`](https://github.com/ImageMagick/ImageMagick6/commit/0d0ecfc0d620359c4c0335a6e6c23d84e89cd31f)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-xxw5-m53x-j38c#advisory-comment-159495 [`c5b4a1c`](https://github.com/ImageMagick/ImageMagick6/commit/c5b4a1c6ff347f66346cbec499f3e881da21faf3)
- Ignore the return value differently. [`3b10084`](https://github.com/ImageMagick/ImageMagick6/commit/3b10084e54abaf6d52ba253de5df840952e58813)
- Corrected type to avoid an overflow (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-r99p-5442-q2x2) [`958ca38`](https://github.com/ImageMagick/ImageMagick6/commit/958ca384aa84ca48fbe3af07bb8d1708ab4d6143)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-fpvf-frm6-625q [`0e32800`](https://github.com/ImageMagick/ImageMagick6/commit/0e328007d2eeefb9ae24bc3f4442b1a2469d772e)
- Removed unused return value. [`a2e8525`](https://github.com/ImageMagick/ImageMagick6/commit/a2e8525a93d0ce8221465aaf47d2bfa74c5ee718)
- Fixed possible infinite loop (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-v994-63cg-9wj3) [`c20c915`](https://github.com/ImageMagick/ImageMagick6/commit/c20c915e2fea200b6210b4759a6f83bba077ed78)
- Updated the Windows dependencies. [`5de7f32`](https://github.com/ImageMagick/ImageMagick6/commit/5de7f32907af4dc3f6ef085f30921d3b614c2d42)
- cosmetic [`45cd5ab`](https://github.com/ImageMagick/ImageMagick6/commit/45cd5ab33c9c0429ff657dffff90980321e94820)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-gwr3-x37h-h84v [`8b47529`](https://github.com/ImageMagick/ImageMagick6/commit/8b47529f22404853d22205583087add01ea9fae8)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-mh5h-j6mf-5vr6 [`1b0c8b3`](https://github.com/ImageMagick/ImageMagick6/commit/1b0c8b3af4e1d4ec1dcd1d76e28625619553f93b)
- avoid deadly embrace for recursive MSL/SVG [`2859794`](https://github.com/ImageMagick/ImageMagick6/commit/2859794d012126cfb5471629bacc26f4eb081af7)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-h4rj-wc46-x92p [`087db43`](https://github.com/ImageMagick/ImageMagick6/commit/087db4373d8febeeaeb302ea0c6590e794e8b51d)
- base recursion detection based on thread id [`74e89a3`](https://github.com/ImageMagick/ImageMagick6/commit/74e89a3dad41f89dfa74399c0b087d3ee4e81f90)
- standards‑compliant thread id string [`c487241`](https://github.com/ImageMagick/ImageMagick6/commit/c48724163b63c16dc232f45635fa3e2b15351fe7)
- eliminate compiler warning [`61aa62c`](https://github.com/ImageMagick/ImageMagick6/commit/61aa62cce7967e25b95dad5986bd73dddde73c34)
- Escape more strings when creating an MVG file in the internal SVG decoder (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-xpg8-7m6m-jf56) [`b4a7adf`](https://github.com/ImageMagick/ImageMagick6/commit/b4a7adf48e723ab73d2337ada34ee0fee7337250)
- Refactored code to improve the readability. [`b789bae`](https://github.com/ImageMagick/ImageMagick6/commit/b789bae43d7ad9549fabb25abadf8546b7dfb041)
- Only disable multi threading for the RSVG decoder. [`cf4ca85`](https://github.com/ImageMagick/ImageMagick6/commit/cf4ca85e2277b4c13b169603ef91d1506d790e41)
- private method name change [`bcdee0c`](https://github.com/ImageMagick/ImageMagick6/commit/bcdee0c00e3a7d930dc688a98d6ccedfbf11f1c3)
- https://github.com/ImageMagick/ImageMagick/pull/8569 [`9123799`](https://github.com/ImageMagick/ImageMagick6/commit/9123799ee317714735e4f6968d9e887ed9a1c9b6)
- https://github.com/ImageMagick/ImageMagick/issues/8567 [`57b9b7e`](https://github.com/ImageMagick/ImageMagick6/commit/57b9b7ec84d60f71726b842a48da4b70de370273)
- correct compiler exception [`411e27b`](https://github.com/ImageMagick/ImageMagick6/commit/411e27b9f1fa32c9d43b5244455dd8127c7b3597)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-w8mw-frc6-r7m8 [`b34591e`](https://github.com/ImageMagick/ImageMagick6/commit/b34591e9067df9cd6fe73b71b1f0d20b3c2bbbc0)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-7r58-28vv-qj5p [`a236c5b`](https://github.com/ImageMagick/ImageMagick6/commit/a236c5b719e8ec4f94c549018bb8d110b5ba2a52)
- add TEXT as a protected module [`cce6d5c`](https://github.com/ImageMagick/ImageMagick6/commit/cce6d5c5246e9b32bfe9d4a1665c76037932d69b)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qpgx-jfcq-r59f [`59edeec`](https://github.com/ImageMagick/ImageMagick6/commit/59edeec2b2adf2ca37454d622f3bca2a61893146)
- protect against glob deep recursion [`8cfdd4f`](https://github.com/ImageMagick/ImageMagick6/commit/8cfdd4fdbda455881686298f0906389d09091876)
- assign critical memory [`41d24aa`](https://github.com/ImageMagick/ImageMagick6/commit/41d24aacd081f35ddc4aee34b870160955460db7)
- Write after we have checked if the realloc failed (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-3j4x-rwrx-xxj9) [`06a0867`](https://github.com/ImageMagick/ImageMagick6/commit/06a0867c1f5076b85577b6b1cf87af901f6d6a84)
- latest automake/autoconf updates [`33ea6fe`](https://github.com/ImageMagick/ImageMagick6/commit/33ea6fec0574cd138862c1f55f6d900ab12daa4b)
- Removed unnecessary typecast. [`57c2b40`](https://github.com/ImageMagick/ImageMagick6/commit/57c2b408c93dba4bc697d9d215cfeed0065ce4b6)
- Also escape &gt; [`661f4e6`](https://github.com/ImageMagick/ImageMagick6/commit/661f4e6dd17f35a3fbdc3686009c64400043bbde)
- Properly escape the strings that are written as raw html (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-rw6c-xp26-225v) [`7284564`](https://github.com/ImageMagick/ImageMagick6/commit/7284564901441ddb04dadaad306e9f0fb527d71f)
- Corrected possible use after free when allocation fails (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-2gq3-ww97-wfjm) [`94062bd`](https://github.com/ImageMagick/ImageMagick6/commit/94062bdf70dacc9714f2ff46a5920ceac63836cf)
- Use a consistent check. [`80beb23`](https://github.com/ImageMagick/ImageMagick6/commit/80beb2379a7cb655a7fc525303afffb80a19c113)
- Updated the Windows dependencies. [`bf920b9`](https://github.com/ImageMagick/ImageMagick6/commit/bf920b9571dd25ada0421ac950abf89d3991ed7b)
- partial TOCTOU patch: https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-493f-jh8w-qhx3 [`540a412`](https://github.com/ImageMagick/ImageMagick6/commit/540a4126f39a0b09ae68ccd43ae6de21092b4b3a)
- change close() to close_utf8() [`55d61be`](https://github.com/ImageMagick/ImageMagick6/commit/55d61bebae65403c3c4e1cb44c3d99f3345ee733)
- Revert the last two patches, we will do this at a later moment. [`39ec3e2`](https://github.com/ImageMagick/ImageMagick6/commit/39ec3e2e9fdd778523cdc2bd6bc7b5fdfbc64e02)
- Updated the code signing action. [`06aeb9b`](https://github.com/ImageMagick/ImageMagick6/commit/06aeb9b2fc40a3661964ede1d22b45e550b18d42)
- Use the full path instead. [`8a60dd9`](https://github.com/ImageMagick/ImageMagick6/commit/8a60dd994374258581dbef28e054c84b1fcc0320)
- Updated configure. [`ae85b4b`](https://github.com/ImageMagick/ImageMagick6/commit/ae85b4b6f241be04caa449e8a24f5102e425107e)
- Updated the version of the code signing action. [`a18eb54`](https://github.com/ImageMagick/ImageMagick6/commit/a18eb54763d81e4ad4e543a9092d186ef0f0e643)
- Updated configure. [`05e5eb0`](https://github.com/ImageMagick/ImageMagick6/commit/05e5eb0484494943f91f03adb3854f174ce4d97f)
- release [`f4b7844`](https://github.com/ImageMagick/ImageMagick6/commit/f4b7844b1cc56ca9b1dd31ec171c03d26afbdf7f)

## [6.9.13-38](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-37...6.9.13-38) - 2026-01-19

### Commits

- beta release [`ea08ad7`](https://github.com/ImageMagick/ImageMagick6/commit/ea08ad76eda78bd3d5cf3691dc32a872af747c2a)
- Check if the aspect ratio is a known ratio when density_unit is set to zero and otherwise read it as an undefined density in the jpeg coder (https://github.com/ImageMagick/ImageMagick/issues/8496) [`5c7fecc`](https://github.com/ImageMagick/ImageMagick6/commit/5c7fecc30ccd821bdd3300b534383b123d0731e4)
- Corrected setting the opacity (#285) [`bf6f4f6`](https://github.com/ImageMagick/ImageMagick6/commit/bf6f4f678b5895fc3258842f996c6d24ddc77535)
- tune security policies [`3b6a5f9`](https://github.com/ImageMagick/ImageMagick6/commit/3b6a5f9dfe576fdc34a5ac5ef0636314eb8352a3)
- Updated the Windows dependencies and configure. [`33c2ab5`](https://github.com/ImageMagick/ImageMagick6/commit/33c2ab552bc2d757d97c3ef25e56140f0b61990c)
- Disabled trim_trailing_whitespace in .c because this breaks the marker between methods. [`4ff527c`](https://github.com/ImageMagick/ImageMagick6/commit/4ff527c2a96d714a49f689a16d9735ced88ca30c)
- Added more file extensions to the editorconfig. [`6725f6e`](https://github.com/ImageMagick/ImageMagick6/commit/6725f6ef4ace0219be0a76bcf0829cc18b781cfe)
- Trim trailing whitespace. [`9da03ac`](https://github.com/ImageMagick/ImageMagick6/commit/9da03ac7b8a74c888571ea3aec611e63f07e0b95)
- Use the new license url. [`e8b8e83`](https://github.com/ImageMagick/ImageMagick6/commit/e8b8e8331fd26b07225602235b1222aa6c6c7d7a)
- Improved overflow checks and added missing memset. [`1825571`](https://github.com/ImageMagick/ImageMagick6/commit/1825571f1d736aefd6b476acb3a2c920b22db5ac)
- Moved permissions block in the workflows. [`558354e`](https://github.com/ImageMagick/ImageMagick6/commit/558354e0d207aee3eac89614cfb7530844ec460d)
- Added memset to fix a possible invalid free. [`23ee7d8`](https://github.com/ImageMagick/ImageMagick6/commit/23ee7d84a0cd705331add47f9683660d20df5c3c)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5vx3-wx4q-6cj8 [`0e40237`](https://github.com/ImageMagick/ImageMagick6/commit/0e4023775c8859d2b802e8b459a27b599ca8403a)
- MSL: Stack overflow via infinite recursion in ProcessMSLScript [`fe2970b`](https://github.com/ImageMagick/ImageMagick6/commit/fe2970bbbe02c6fe875cc2b269390a3165d57706)
- https://github.com/ImageMagick/ImageMagick/issues/8523 [`7a6b30c`](https://github.com/ImageMagick/ImageMagick6/commit/7a6b30c08c87d6e0783fed5bb7f4f243680364e1)
- signed/unsigned mismatch [`2a81774`](https://github.com/ImageMagick/ImageMagick6/commit/2a81774f0811183d4a8e49c29da09d32c15de3d8)
- Updated the Windows dependencies. [`280059a`](https://github.com/ImageMagick/ImageMagick6/commit/280059aa3b87b42404c345e9ff54da9dd1a4f51a)
- Changed version check because a new version of libraw has been released. [`9adc0fb`](https://github.com/ImageMagick/ImageMagick6/commit/9adc0fb52cdaceac9824d99b82af2a2f7e5e7881)
- https://github.com/ImageMagick/ImageMagick/issues/8528 [`6947a76`](https://github.com/ImageMagick/ImageMagick6/commit/6947a76df714fcc8f0924e3f6eefc728eebd45da)
- Added overflow checks to prevent an out of bounds write [`536512a`](https://github.com/ImageMagick/ImageMagick6/commit/536512a2c60cd6e8c21c1256c2ee4da48d903e0c)
- release [`b5245c9`](https://github.com/ImageMagick/ImageMagick6/commit/b5245c9cfc4a60ea0d2121ffd93e4e4f6ac20544)

## [6.9.13-37](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-36...6.9.13-37) - 2025-12-28

### Merged

- Bump msys2/setup-msys2 from 2.29.0 to 2.30.0 [`#389`](https://github.com/ImageMagick/ImageMagick6/pull/389)
- Bump actions/download-artifact from 6 to 7 [`#390`](https://github.com/ImageMagick/ImageMagick6/pull/390)
- Bump actions/upload-artifact from 5 to 6 [`#391`](https://github.com/ImageMagick/ImageMagick6/pull/391)

### Commits

- Use macos-14 instead of macos-13 for the MacOS build. [`7b8c2eb`](https://github.com/ImageMagick/ImageMagick6/commit/7b8c2eb4faf487526e16f2829edabbcfbbd04555)
- Removed unused method. [`dcbd0c5`](https://github.com/ImageMagick/ImageMagick6/commit/dcbd0c581886f96757e81510736a079ba8f93d84)
- Removed another unused method. [`c3cdc70`](https://github.com/ImageMagick/ImageMagick6/commit/c3cdc701c9ea9109997121ae00969d91c05d4bfe)
- Fixes for the MacOS build. [`3251327`](https://github.com/ImageMagick/ImageMagick6/commit/3251327a2929708fdb0d31ac44137d8a5b17739f)
- Another fix for the MacOS build. [`a65b61b`](https://github.com/ImageMagick/ImageMagick6/commit/a65b61bb0531ec5f33e1dfbf20d5254d7597fd77)
- beta release [`56dbefe`](https://github.com/ImageMagick/ImageMagick6/commit/56dbefe7c349324087123f9fdfa80d157d4a4fba)
- https://github.com/ImageMagick/ImageMagick/pull/8488 [`914d892`](https://github.com/ImageMagick/ImageMagick6/commit/914d8924b52280eacc72695cc373e834293c2bf5)
- https://github.com/ImageMagick/ImageMagick/issues/8487 [`288812a`](https://github.com/ImageMagick/ImageMagick6/commit/288812a4cf832f2ed97fd5077377c9211efb721b)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-p27m-hp98-6637 [`693c849`](https://github.com/ImageMagick/ImageMagick6/commit/693c8497290ea0c7cac75d3068ea4fa70d7d507e)
- Fixed memory leak that happens when we hit a list limit and fixed possible null reference. [`cc619a5`](https://github.com/ImageMagick/ImageMagick6/commit/cc619a57064ae220ef52d0d902fe74094fe43c48)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-7rvh-xqp3-pr8j [`5655e26`](https://github.com/ImageMagick/ImageMagick6/commit/5655e26ee9032a208ad9add1fde2877205d5e540)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-hrh7-j8q2-4qcw [`c46bc2a`](https://github.com/ImageMagick/ImageMagick6/commit/c46bc2a29d0712499173c6ffda1d38d7dc8861f5)
- release [`38488f9`](https://github.com/ImageMagick/ImageMagick6/commit/38488f9e65f9ad65b51d087dca9f421e7befee2a)

## [6.9.13-36](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-35...6.9.13-36) - 2025-12-14

### Commits

- beta release [`fab0592`](https://github.com/ImageMagick/ImageMagick6/commit/fab0592b552267bfe15184e3c39534a565760af7)
- release [`d9ae5cd`](https://github.com/ImageMagick/ImageMagick6/commit/d9ae5cde0e229f6d1294b68709fd2cd90e9c1f50)

## [6.9.13-35](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-34...6.9.13-35) - 2025-12-07

### Merged

- Bump actions/checkout from 5 to 6 [`#388`](https://github.com/ImageMagick/ImageMagick6/pull/388)

### Commits

- beta release [`b749132`](https://github.com/ImageMagick/ImageMagick6/commit/b7491323fbd687eb8f2f13924939c8eb1d4d2fc4)
- Added extra check to make sure we don't read after an empty string. [`3af9a95`](https://github.com/ImageMagick/ImageMagick6/commit/3af9a95d319a496a067ef8eaa95a2d9191e40f9a)
- Added extra check to avoid an overflow on 32-bit machines (GHSA-6hjr-v6g4-3fm8) [`7779f1f`](https://github.com/ImageMagick/ImageMagick6/commit/7779f1ff772dfabe545c67fb2f3bfa8f7a845a2d)
- Use HeapOverflowSanityCheckGetSize to make it more clear what is happening. [`4e87854`](https://github.com/ImageMagick/ImageMagick6/commit/4e8785417ff5f3608bc501edebbf9f407bee11bc)
- Updated the Windows dependencies and configure. [`bf98aad`](https://github.com/ImageMagick/ImageMagick6/commit/bf98aad753d61c6d8383351e24506f4225a4876a)
- release [`367d0d5`](https://github.com/ImageMagick/ImageMagick6/commit/367d0d50f54c40303fdbeb6fa56144bb5a5afaf7)

## [6.9.13-34](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-33...6.9.13-34) - 2025-11-30

### Merged

- Fix memory corrution in ClonePixelWands [`#384`](https://github.com/ImageMagick/ImageMagick6/pull/384)

### Commits

- beta release [`4843c34`](https://github.com/ImageMagick/ImageMagick6/commit/4843c34f29ac1531dd65134c4ade702d8c66fd4e)
- https://github.com/ImageMagick/ImageMagick/issues/8410:wq [`35c90a9`](https://github.com/ImageMagick/ImageMagick6/commit/35c90a9e259ad72bfc6951019e2f261404aad0d1)
- Bumped versions of download and upload artifacts actions. [`cd5f9db`](https://github.com/ImageMagick/ImageMagick6/commit/cd5f9db19d52fe62002772fd08593cb12c0e25b6)
- https://github.com/ImageMagick/ImageMagick/issues/8416 [`7acaf6c`](https://github.com/ImageMagick/ImageMagick6/commit/7acaf6cee433fd0a5bbe0ae62f61ed3d75335e48)
- Minor refactor. [`b5b57c9`](https://github.com/ImageMagick/ImageMagick6/commit/b5b57c9759d112f610a20468ecb1b069e6366ac9)
- Fix possible memory leak. [`d8782c7`](https://github.com/ImageMagick/ImageMagick6/commit/d8782c7890868322ff1e10bfb83be864da2f3305)
- Changed indentation. [`0649c78`](https://github.com/ImageMagick/ImageMagick6/commit/0649c78d5c56af84fdaa9b726358ac5dd6c77131)
- Pin actions [`6182a97`](https://github.com/ImageMagick/ImageMagick6/commit/6182a97d975bef97ee92fb9056a2cbaf2d8bfc75)
- Use environment variables for values from other steps instead. [`5899295`](https://github.com/ImageMagick/ImageMagick6/commit/589929593fa5d8f1081b62d3a6d8837bec192a2e)
- No longer persist credentials on checkout. [`0f7198e`](https://github.com/ImageMagick/ImageMagick6/commit/0f7198eb4c2127f2e40eada11b156a7384aa7d22)
- Also disable persist credentials on other checkouts. [`b14574c`](https://github.com/ImageMagick/ImageMagick6/commit/b14574c714b7a08a87a03e08668df3b877b4caf8)
- Added cooldown for dependabot. [`a993d5d`](https://github.com/ImageMagick/ImageMagick6/commit/a993d5d51ee45851d98410fe44a405560319c737)
- Removed duplicate eof check. [`dfe1ba8`](https://github.com/ImageMagick/ImageMagick6/commit/dfe1ba81dd2be4448f7d5ff7179888e779fd4142)
- Updated the Windows dependencies and configure. [`b2dc2df`](https://github.com/ImageMagick/ImageMagick6/commit/b2dc2dfc45b1a785d9a8fec4bd79b8a6d38f309e)
- cosmetic [`a6cc262`](https://github.com/ImageMagick/ImageMagick6/commit/a6cc262216b7f27e8e773890ec64b70c3abdb79e)
- latest autoconf/automake updates [`465cfc9`](https://github.com/ImageMagick/ImageMagick6/commit/465cfc96588fa19aa8cd065d4a57af6cddca41b7)
- Updated the Windows dependencies. [`44fc5cf`](https://github.com/ImageMagick/ImageMagick6/commit/44fc5cfef4e701076eccb5f0a0bc3cac193076b2)
- Correct incorrect free (GHSA-q3hc-j9x5-mp9m) [`7d4c27f`](https://github.com/ImageMagick/ImageMagick6/commit/7d4c27fd4cb2a716a9c1d3346a5e79a692cfe6d8)
- Removed incorrect format specifier. [`aed7b30`](https://github.com/ImageMagick/ImageMagick6/commit/aed7b30ec2a5ec6eedfcb84a1e8d0a043d47f85b)
- Correct parsing of the density [`485c42c`](https://github.com/ImageMagick/ImageMagick6/commit/485c42c6009214f7979c0125fc35212e22dff378)
- Added custom end of file check to the pnm encoder to allow a missing final newline [`b7f3b3b`](https://github.com/ImageMagick/ImageMagick6/commit/b7f3b3bbd74e22e9f552476bef246fb5c2e661d4)
- Use the colorspace when writing images that have a color map in the pnm coder [`eabda19`](https://github.com/ImageMagick/ImageMagick6/commit/eabda195c5fd14efb27f58da7c98694bcbf8e347)
- enable coder policy for MVG "write" rights [`e4f6cea`](https://github.com/ImageMagick/ImageMagick6/commit/e4f6cea714966d479feb4317283630fa062220b8)
- Disabling a module will now also disable all the coders in that module. [`1d452bb`](https://github.com/ImageMagick/ImageMagick6/commit/1d452bb3b5b0e4b0287a5826e8cb49ffcf504c1b)
- Updated the Windows dependencies. [`eea1aa7`](https://github.com/ImageMagick/ImageMagick6/commit/eea1aa78341a7f8c6e34d9c195742f4102322c2d)
- release [`64f1f75`](https://github.com/ImageMagick/ImageMagick6/commit/64f1f756f16437857523903ec0fb075f29169274)

## [6.9.13-33](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-32...6.9.13-33) - 2025-10-26

### Commits

- beta release [`ffc9d2a`](https://github.com/ImageMagick/ImageMagick6/commit/ffc9d2a5daca0800a87c7d0e78c0819125e74c3b)
- optimize cast methods [`638ef47`](https://github.com/ImageMagick/ImageMagick6/commit/638ef47e90fe7de9717cf96018a271bf256ad080)
- Updated the Windows dependencies. [`84fc593`](https://github.com/ImageMagick/ImageMagick6/commit/84fc59307fbfb49d2218978604c48133bf25278e)
- https://github.com/ImageMagick/ImageMagick6/pull/343#issuecomment-3438433150 [`f2fb638`](https://github.com/ImageMagick/ImageMagick6/commit/f2fb6382f9af39512aab65edac0378c3fad8093f)
- release [`d93d2ef`](https://github.com/ImageMagick/ImageMagick6/commit/d93d2efccc949c0b3914b92e4c3d2130b9ddd120)

## [6.9.13-32](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-31...6.9.13-32) - 2025-10-14

### Merged

- Bump github/codeql-action from 3 to 4 [`#381`](https://github.com/ImageMagick/ImageMagick6/pull/381)

### Commits

- release [`e0c34a2`](https://github.com/ImageMagick/ImageMagick6/commit/e0c34a2f8c8bf60cc3a4602ae1f5e21be4ce71b4)

## [6.9.13-31](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-30...6.9.13-31) - 2025-10-12

### Commits

- beta release [`e6cd82b`](https://github.com/ImageMagick/ImageMagick6/commit/e6cd82b93cdbe276e7d19097efa94c36446d5c76)
- Updated the Windows dependencies. [`4bd2706`](https://github.com/ImageMagick/ImageMagick6/commit/4bd2706d9e30e5451431b3c3df5b585b02444fc5)
- Removed typecast to silence warning. [`1a57a6c`](https://github.com/ImageMagick/ImageMagick6/commit/1a57a6c28fb45f2c8efb0a61c8a4cabcb904611c)
- Updated the Windows dependencies and configure. [`3e238e5`](https://github.com/ImageMagick/ImageMagick6/commit/3e238e517f871a19d872101ebfca20a8c5911952)
- Added extra check to resolve issue on 32-bit systems (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-9pp9-cfwx-54rm) [`456771f`](https://github.com/ImageMagick/ImageMagick6/commit/456771fae8baa9558a1421ec8d522e6937d9b2d7)

## [6.9.13-30](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-29...6.9.13-30) - 2025-10-06

### Commits

- beta release [`72ec0ad`](https://github.com/ImageMagick/ImageMagick6/commit/72ec0ad5695c78f42d5d5f2337e1348cf41caa3e)
- Updated configure. [`08bfaa7`](https://github.com/ImageMagick/ImageMagick6/commit/08bfaa783db44e4f43acae34646ff28ba274a598)
- Link the runtime in the static portable windows build. [`f7c8adc`](https://github.com/ImageMagick/ImageMagick6/commit/f7c8adc2f3871427ba6c220bce31442742104c6e)
- Download the correct version of the dependencies for the portable build. [`acf9080`](https://github.com/ImageMagick/ImageMagick6/commit/acf90805d54072958447e6feb02a2b6d81294e38)
- Fix issue where the size of a line is extended to 70 characters when writing a PBM image. [`5a51528`](https://github.com/ImageMagick/ImageMagick6/commit/5a51528d1507b05c32244683aa9edbf78da8b0c1)
- promote photometric tag to required [`0b6ca3f`](https://github.com/ImageMagick/ImageMagick6/commit/0b6ca3f80d92b92d7060d8560374cd4325fd96ff)
- check raw profile length [`2c5a1fc`](https://github.com/ImageMagick/ImageMagick6/commit/2c5a1fcc2155bf92efcd954112bd1350354c7cfd)
- Lower permissions of the workflows. [`b41241b`](https://github.com/ImageMagick/ImageMagick6/commit/b41241be9abb0fc96269b72d4fb9aeb9f9bdb04a)
- Also check GitHub actions with CodeQL and some other minor tweaks. [`2989c5e`](https://github.com/ImageMagick/ImageMagick6/commit/2989c5ee2a2a69e8c6f507afbefe0fcbc950dfb5)
- Corrected permissions. [`272660b`](https://github.com/ImageMagick/ImageMagick6/commit/272660bef5e331e8f1628fd70d04259cde1d1947)
- The SECURITY.md has moved to https://github.com/ImageMagick/.github. [`be79037`](https://github.com/ImageMagick/ImageMagick6/commit/be790374e3f185e5227c28d535f4faf6a8adcf86)
- Updated configure and the dependencies for the Windows build. [`b4f5c05`](https://github.com/ImageMagick/ImageMagick6/commit/b4f5c05e73e9be5114ae5d4741ebf4f36c624949)
- latest documentation [`adad85c`](https://github.com/ImageMagick/ImageMagick6/commit/adad85c7c53232904dff2eadac82ac95a9ab3b13)
- latest autoconf/automake updates [`fe5fe1e`](https://github.com/ImageMagick/ImageMagick6/commit/fe5fe1e4ab70fb3303962ec9eeef76cda9d1d092)
- Renamed workflow. [`d7cc1f7`](https://github.com/ImageMagick/ImageMagick6/commit/d7cc1f75c60cec8c4135d3b8a5ed30820c60d4d3)
- Changed workflow to publish a release with all our release artifacts. [`b706c11`](https://github.com/ImageMagick/ImageMagick6/commit/b706c11ab8e8c168b83c167cfb273e4a895cfe5e)
- https://github.com/ImageMagick/ImageMagick/issues/8375 [`b3dece0`](https://github.com/ImageMagick/ImageMagick6/commit/b3dece098066ceafe4c472e5b93e2fbc5b9840cd)
- https://github.com/ImageMagick/ImageMagick/issues/8375 [`dc360ce`](https://github.com/ImageMagick/ImageMagick6/commit/dc360ceee13ebc5de530cdc4d1479abcb4433b97)
- https://github.com/ImageMagick/ImageMagick/issues/8375#issuecomment-3369175313 [`482fc77`](https://github.com/ImageMagick/ImageMagick6/commit/482fc77c1c54265539dce51253b33c78f1d6c68c)
- https://github.com/ImageMagick/ImageMagick/issues/8384 [`dac67e8`](https://github.com/ImageMagick/ImageMagick6/commit/dac67e8728e3b6441a50946e2436da44028d3d34)
- release [`cedeebc`](https://github.com/ImageMagick/ImageMagick6/commit/cedeebca94c6c4237940bc82a62cd8006e81ac9d)

## [6.9.13-29](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-28...6.9.13-29) - 2025-08-30

### Commits

- beta release [`12b8a33`](https://github.com/ImageMagick/ImageMagick6/commit/12b8a33af67931b1be75afcbb3c6502d03af562e)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-23hg-53q6-hqfg [`ab1bb3d`](https://github.com/ImageMagick/ImageMagick6/commit/ab1bb3d8ed06d0ed6aa5038b6a74aebf53af9ccf)
- leverage SetBlobExtent() [`316b849`](https://github.com/ImageMagick/ImageMagick6/commit/316b8493a8ba04c1f2ccb6d73b566bd48f20c1e7)
- include loadavg.h header [`9978471`](https://github.com/ImageMagick/ImageMagick6/commit/9978471f91add329bb18373868c51ef5885c47f7)
- close blob so we can reopen it again [`3b60eac`](https://github.com/ImageMagick/ImageMagick6/commit/3b60eacbd859cb6f9dfda7d3a1472dc3e77835c4)
- Use a different repository for the build binaries. [`6ddfe72`](https://github.com/ImageMagick/ImageMagick6/commit/6ddfe720468edb02511020f91bbc3e96466df8d7)
- Updated the Windows dependencies. [`96e2545`](https://github.com/ImageMagick/ImageMagick6/commit/96e25452323352c2a071ca4ad5d44ca9d6724f57)
- release [`68e480b`](https://github.com/ImageMagick/ImageMagick6/commit/68e480b7dba968ae13e2359cc880b24cce5be331)

## [6.9.13-28](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-27...6.9.13-28) - 2025-08-24

### Merged

- Bump actions/checkout from 4 to 5 [`#379`](https://github.com/ImageMagick/ImageMagick6/pull/379)

### Commits

- beta release [`cb718e8`](https://github.com/ImageMagick/ImageMagick6/commit/cb718e800c2dc6b7b7bdab0b618ce302d7001db0)
- Updated configure. [`de0f5c2`](https://github.com/ImageMagick/ImageMagick6/commit/de0f5c252e982ace72f2421472bf0580ccc36f16)
- Added checks for invalid with or height to ThumbnailImage (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-fh55-q5pj-pxgw) [`5fddcf9`](https://github.com/ImageMagick/ImageMagick6/commit/5fddcf974342d8e5e02f604bc2297c038e3d4196)
- https://github.com/ImageMagick/ImageMagick/issues/8301 [`c4daed2`](https://github.com/ImageMagick/ImageMagick6/commit/c4daed27a8eefbd8f2c39f9d999ff71c7b336255)
- Corrected getting the screenshot on Windows when the screen is scaled larger than 100%. [`a52e2f2`](https://github.com/ImageMagick/ImageMagick6/commit/a52e2f2a1e7787d4dac3aac3ac729b102b97ae9c)
- latest documentation update [`a150273`](https://github.com/ImageMagick/ImageMagick6/commit/a150273d153f72d88fd2eb94ac0f7c9ca0b7561a)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-9ccg-6pjw-x645 [`731ce3a`](https://github.com/ImageMagick/ImageMagick6/commit/731ce3a7aa7fabebaa322711c04ce5f5cf22edf4)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-fh55-q5pj-pxgw [`3482953`](https://github.com/ImageMagick/ImageMagick6/commit/3482953ef0af1e538cb776162a8d278141e0b9a0)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-9ccg-6pjw-x645 [`d789bdf`](https://github.com/ImageMagick/ImageMagick6/commit/d789bdf7aabb955b88fbc95653aa9dbf6c5d259f)
- https://github.com/ImageMagick/ImageMagick/issues/8306 [`0f56f1c`](https://github.com/ImageMagick/ImageMagick6/commit/0f56f1cf4d787f25083d3206e3f5cac97e18881d)
- Updated the Windows dependencies. [`a63f218`](https://github.com/ImageMagick/ImageMagick6/commit/a63f21822bece7c0fba394e64bd089a7d35cf652)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-mxvv-97wh-cfmm [`e49c68c`](https://github.com/ImageMagick/ImageMagick6/commit/e49c68c88eed6e68145480a471650daa9ed87217)
- https://gist.github.com/mescuwa/9197f4317a69559cdf87d0bfab6fa473 [`98b5af3`](https://github.com/ImageMagick/ImageMagick6/commit/98b5af39db1a18153abf0b2ad604dc112de94fba)
- ... [`62a5b76`](https://github.com/ImageMagick/ImageMagick6/commit/62a5b762f0dd5e4ffa780ba162f4a2db3acbd028)
- release [`2fe4a10`](https://github.com/ImageMagick/ImageMagick6/commit/2fe4a1049f469029878b05426cbbf652a94006f8)

## [6.9.13-27](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-26...6.9.13-27) - 2025-08-11

### Merged

- Bump actions/download-artifact from 4 to 5 [`#377`](https://github.com/ImageMagick/ImageMagick6/pull/377)

### Commits

- beta release [`16ea12a`](https://github.com/ImageMagick/ImageMagick6/commit/16ea12adca0284c61620ef7cb79d447eecff808d)
- Use the pre-build binaries of the dependencies in the Windows build. [`3681811`](https://github.com/ImageMagick/ImageMagick6/commit/368181142a36d138bb1b3cac904059a211121193)
- Moved files to the correct folder. [`df4a707`](https://github.com/ImageMagick/ImageMagick6/commit/df4a707a11d9cc5c890c84850d22330ac6490cdc)
- Corrected name of the solution file. [`be785db`](https://github.com/ImageMagick/ImageMagick6/commit/be785db753886461f7fbaccff24fd3d23b2cfd25)
- Corrected argument. [`3610405`](https://github.com/ImageMagick/ImageMagick6/commit/3610405acf9748dacbbe202526db26b5a9a449a1)
- Moved PKGBUILD file for the MSYS2 build to this project. [`36b2d30`](https://github.com/ImageMagick/ImageMagick6/commit/36b2d3042b98ede3415b6ddde832b6864fa4ed14)
- Also run test on the main build. [`a5fb4c0`](https://github.com/ImageMagick/ImageMagick6/commit/a5fb4c049a770ebad581435c770f9bb2908ca50a)
- Run autoreconf in the main Linux build. [`dcdc6d5`](https://github.com/ImageMagick/ImageMagick6/commit/dcdc6d55767364bd5aff09dc8a7f76b705c32515)
- Added missing check for MAGICKCORE_FREETYPE_DELEGATE. [`3ec7a6e`](https://github.com/ImageMagick/ImageMagick6/commit/3ec7a6eacdf037e1252b52154bc3ee7106260abf)
- Also set the CXX compiler in the Linux build. [`e2784cb`](https://github.com/ImageMagick/ImageMagick6/commit/e2784cb6df0b86533794813ffc59907b13c58469)
- Use the pre-build dependencies in the daily build. [`1c970ed`](https://github.com/ImageMagick/ImageMagick6/commit/1c970ed484427e1ba03c758096ec4f42806f74e9)
- eliminate compiler warning [`51066ad`](https://github.com/ImageMagick/ImageMagick6/commit/51066adca4a21de42184f01aaa9bf2d6818e695d)
- eliminate clang compiler warning [`dfc4e64`](https://github.com/ImageMagick/ImageMagick6/commit/dfc4e6420052a480e3cbccf5a273a94429970f9e)
- Run codeql-analysis pipeline when the file is updated. [`50498e4`](https://github.com/ImageMagick/ImageMagick6/commit/50498e46ea1daddedfe751349e23495925740c75)
- Install missing dependencies and added security-events permission in the codeql-analysis pipeline. [`2050830`](https://github.com/ImageMagick/ImageMagick6/commit/2050830f33b9ebfc4dbf8b669861e390d25abe08)
- Use the pre-build dependencies in the Windows release build. [`5d375de`](https://github.com/ImageMagick/ImageMagick6/commit/5d375de892b003b2316ff23562360e9d8bbec618)
- Updated version of configure. [`d569a4b`](https://github.com/ImageMagick/ImageMagick6/commit/d569a4ba5772240cfe99c1d8cbf3a13ef34a495d)
- Restored download of the ChangeLog. [`c9dc920`](https://github.com/ImageMagick/ImageMagick6/commit/c9dc92078d2b814625266699a964156d1fa1a74e)
- https://github.com/ImageMagick/ImageMagick/issues/8261 [`1242136`](https://github.com/ImageMagick/ImageMagick6/commit/1242136dfdbb2549bacdaddb9b8a5e75fe043789)
- eliminate compiler exception [`2a68d68`](https://github.com/ImageMagick/ImageMagick6/commit/2a68d6873954b05d4fad678dc8ff811416915c48)
- don't forget the end filename segment [`29e72ed`](https://github.com/ImageMagick/ImageMagick6/commit/29e72edc9d3a4e87c4d6d102a8e2a7e0e9054ee4)
- move boundary checks [`c70a18c`](https://github.com/ImageMagick/ImageMagick6/commit/c70a18c3ac9579e25255fe0279bf81878a403b66)
- Corrected check in build. [`be36ce3`](https://github.com/ImageMagick/ImageMagick6/commit/be36ce38a49f0840e873a128329ab64f2425fd90)
- account for epsilon when comparing fuzz [`6af80d8`](https://github.com/ImageMagick/ImageMagick6/commit/6af80d80774884216ec6f854226cc8d835fe257c)
- account for epsilon for fuzz comparison [`4764bd3`](https://github.com/ImageMagick/ImageMagick6/commit/4764bd346b5ae93af3bb990ffe6cb1e1ff8bd8c7)
- robust significant error detection based on fuzz [`5a57486`](https://github.com/ImageMagick/ImageMagick6/commit/5a57486b22ac02b0817e774f4e400ca7ab5e9f06)
- Always remove the downloaded files.zip file. [`46c7bd2`](https://github.com/ImageMagick/ImageMagick6/commit/46c7bd24536ab1c2d2f8c1cf5a04802fdaa2f799)
- Unzip exits with a non zero exit code so the remove of the zip file should be as an or statement. [`87d1a70`](https://github.com/ImageMagick/ImageMagick6/commit/87d1a70f66e7ebadf79a62044e55371d3e8247ac)
- update to the latest documentation [`4b2647f`](https://github.com/ImageMagick/ImageMagick6/commit/4b2647f5c0ebd71dcf077bba7ccfa39f5900391f)
- Update the pre-build dependencies. [`4969918`](https://github.com/ImageMagick/ImageMagick6/commit/4969918ab17416cb1d59d3944450b8c8176d14da)
- Make scripts executable. [`e493086`](https://github.com/ImageMagick/ImageMagick6/commit/e4930869d2bcb1ff248422506b6b701e76ddff89)
- Update the pre-build dependencies. [`352601a`](https://github.com/ImageMagick/ImageMagick6/commit/352601a330aee15cba2975e8cdea6bf4ee4581f0)
- https://github.com/ImageMagick/ImageMagick6/issues/376 [`86c86d1`](https://github.com/ImageMagick/ImageMagick6/commit/86c86d14d5bcb9190fee3fc6988e0fe3e2afb9c4)
- Updated the pre-build dependencies and configure. [`f79ad6e`](https://github.com/ImageMagick/ImageMagick6/commit/f79ad6e672bfc6f26dd96fd99428417eb24b6d2c)
- Specify a version for the runners instead of using the latest. [`7dd1c3e`](https://github.com/ImageMagick/ImageMagick6/commit/7dd1c3e7a83e3264792c6d122b0ad375da8870de)
- Updated configure. [`69a93b5`](https://github.com/ImageMagick/ImageMagick6/commit/69a93b526ea9eabfaf74253e3fa533711534f912)
- check for maximum logarithmetic colorspace index [`5d54d24`](https://github.com/ImageMagick/ImageMagick6/commit/5d54d245fce9c61d8ec2f645eaf44285fd66a08d)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qp29-wxp5-wh82 [`14234b2`](https://github.com/ImageMagick/ImageMagick6/commit/14234b2d3be45af1f71ffafd260532bbd8f81d39)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6hgw-6x87-578x [`986bddf`](https://github.com/ImageMagick/ImageMagick6/commit/986bddf243da88768e8198ee07c758768c098108)
- Updated the pre-build dependencies and configure. [`f76a2aa`](https://github.com/ImageMagick/ImageMagick6/commit/f76a2aa558e93252ca4802777fee848156fced8b)
- Updated the pre-build dependencies. [`0d95159`](https://github.com/ImageMagick/ImageMagick6/commit/0d95159fe721ac0973d7d5ea71bdd3ea71a43502)
- release [`61bc270`](https://github.com/ImageMagick/ImageMagick6/commit/61bc270b01a4632a885698ab36055292737073a2)

## [6.9.13-26](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-25...6.9.13-26) - 2025-07-13

### Commits

- beta release [`b9366d0`](https://github.com/ImageMagick/ImageMagick6/commit/b9366d0ba14baea2d095b5baf839ce2c3995af7d)
- don't close a dash array subpath [`f841129`](https://github.com/ImageMagick/ImageMagick6/commit/f84112989d5dc1c00e59ab03ea3642c1ed10d58c)
- support -define compare:virtual-pixels=true option [`5b77fd9`](https://github.com/ImageMagick/ImageMagick6/commit/5b77fd9e7cd26e4862814af5185a03a5f3c99d8c)
- fix compiler exception [`dff473a`](https://github.com/ImageMagick/ImageMagick6/commit/dff473ac0543ab01500fcc69fa8a3b3d5995709e)
- enable virtual-pixels by default [`79fc767`](https://github.com/ImageMagick/ImageMagick6/commit/79fc7670811ca9f2745106d07912809586be26fa)
- you must explicitly set compare:virtual-pixels [`f733b0c`](https://github.com/ImageMagick/ImageMagick6/commit/f733b0cb204f81e1dedc42248b53395f1480c156)
- respect image distortion bounds [`32447ee`](https://github.com/ImageMagick/ImageMagick6/commit/32447eedbd1992f513c19368a12c193bfb02f39e)
- possible buffer overflow when reading a PNG raw profile [`90e5956`](https://github.com/ImageMagick/ImageMagick6/commit/90e59565921eb284c65e0f08f091e3c3c0aa3802)
- affine layout is sx, ry, rx, sy, tx, ty [`38f4538`](https://github.com/ImageMagick/ImageMagick6/commit/38f45382d74ca03cedcc2af15cfb6e84e8ca9a6a)
- correct PSNR metric [`b8c9003`](https://github.com/ImageMagick/ImageMagick6/commit/b8c900309c375b6d0c36ba939f20509fd2da90af)
- correct PSNR metric similarity [`958024c`](https://github.com/ImageMagick/ImageMagick6/commit/958024c173833d78ae97df9186efafa560e0802d)
- correct PSNR metric [`6d6e818`](https://github.com/ImageMagick/ImageMagick6/commit/6d6e818bb3d6087a40fce9171d785133bb5a5e6b)
- correct PSNR metric [`4dda9e5`](https://github.com/ImageMagick/ImageMagick6/commit/4dda9e55d3aebef3b014b4bcbe3a9c5c0559f5d8)
- handle special case of log10(1) [`8c71dc3`](https://github.com/ImageMagick/ImageMagick6/commit/8c71dc3b5a4a4fd75ce884d6608b294826f84a0d)
- PAE metric is not valid in the spatial domain [`779dd6d`](https://github.com/ImageMagick/ImageMagick6/commit/779dd6d6fd77d4e4ad248ffecc294237842b45a6)
- latest automake/autoconf update [`414f94d`](https://github.com/ImageMagick/ImageMagick6/commit/414f94d9e216091845fd1811cf5de7bf368887f7)
- correct MEPP metric [`a7512e9`](https://github.com/ImageMagick/ImageMagick6/commit/a7512e981db7b888a4bf8f62317d3fefe93d8806)
- Patch to allow usage of the latest snapshot on Windows. [`5125599`](https://github.com/ImageMagick/ImageMagick6/commit/51255992d7cce538944097982d4581a63177d205)
- Use our own define until we can do a proper version check. [`a2d5269`](https://github.com/ImageMagick/ImageMagick6/commit/a2d5269441aa4e10ede85ade651093a87087332e)
- correct mepp metric [`53e2ec7`](https://github.com/ImageMagick/ImageMagick6/commit/53e2ec749238b36ac5b143bc5747db79b308f494)
- purge threading in SimilarityImage() method [`eacd372`](https://github.com/ImageMagick/ImageMagick6/commit/eacd372fcaa79b2d2fe303a22a3cf09dc063de8d)
- correct NCC metric [`9bdaa3b`](https://github.com/ImageMagick/ImageMagick6/commit/9bdaa3b9fc2c12689a25e219dacfb9b188042ae6)
- correct NCC metric [`c7bcbc4`](https://github.com/ImageMagick/ImageMagick6/commit/c7bcbc4369e30a9fdfe7323ce934ae3c110e2f06)
- correct PHASH metric [`0062fcf`](https://github.com/ImageMagick/ImageMagick6/commit/0062fcf7eedc9375e064f23337ad4c05b99bca9a)
- correct PHASH metric [`d543706`](https://github.com/ImageMagick/ImageMagick6/commit/d54370670c4c6fe1df60cd5fccb02c016ab82f1d)
- correct PHASH metric [`e94832a`](https://github.com/ImageMagick/ImageMagick6/commit/e94832addde2fb7b10afe898dd584a2af54969c7)
- warn when PHASH metric is INF [`57e353d`](https://github.com/ImageMagick/ImageMagick6/commit/57e353dac838a0bc7f3d0c9db31936aa9721d41a)
- push a notification for some edge case metrics [`c7796f2`](https://github.com/ImageMagick/ImageMagick6/commit/c7796f21c7d672b448a54bbce9fffbc5dab0a4cd)
- push warning for PHASH edge case [`ce7bbbf`](https://github.com/ImageMagick/ImageMagick6/commit/ce7bbbf7f0456290b4f9d3170b95f92ed3e70949)
- trap on equal size images for PHASH and PAE [`f835769`](https://github.com/ImageMagick/ImageMagick6/commit/f835769dad4cdb14558d4a4e2bc952dc1c4f2375)
- trap for NCC working with constant color in spatial domain [`4f9b627`](https://github.com/ImageMagick/ImageMagick6/commit/4f9b627400c283412b618d20527e4aabba9453c8)
- eliminate implicit fall-through [`de05bc1`](https://github.com/ImageMagick/ImageMagick6/commit/de05bc1ee0a6155cd345c331dd2a2ba564da59a8)
- include metric in warning [`6c19809`](https://github.com/ImageMagick/ImageMagick6/commit/6c19809f999db06c8bb9d820103aeef4c7e9a2c3)
- include metric in warning [`08e9259`](https://github.com/ImageMagick/ImageMagick6/commit/08e9259ead3a2c0b2d1264700f527067bdbe8682)
- Removed MAGICKCORE_RETSIGTYPE define. [`4e41622`](https://github.com/ImageMagick/ImageMagick6/commit/4e4162203e9f8a4ab46d09f9030e4f6da99a7490)
- Cleanup includes for the Windows build and removed call to xmlCleanupParser. [`c3f1553`](https://github.com/ImageMagick/ImageMagick6/commit/c3f1553b14410aad94963fbb812e2b3cb4ae2e5f)
- Added extra checks for the profile length and fixed possible memory leak. [`453a1dd`](https://github.com/ImageMagick/ImageMagick6/commit/453a1dd3e3d5588da4e05dd3403ba8ada5a71c26)
- correct PSNR metric [`84734c9`](https://github.com/ImageMagick/ImageMagick6/commit/84734c9379b2f9ca4ad319a8d726045640fc81df)
- eliminate compiler exceptions [`e001546`](https://github.com/ImageMagick/ImageMagick6/commit/e00154615ce8e24bdeb30d64477c943bbdf99bb5)
- fix max PSNR define [`19b6acf`](https://github.com/ImageMagick/ImageMagick6/commit/19b6acf6b46acd9630558a6d751abe6a91c29d4b)
- set maximum PSNR [`701912e`](https://github.com/ImageMagick/ImageMagick6/commit/701912e290f4e0a627d5e98dfe1114c6d8cd073d)
- move PSNR define to compare.h [`bda7f30`](https://github.com/ImageMagick/ImageMagick6/commit/bda7f30bae358388450f70cc2d30c3a82161ad42)
- max PSNR is quantum range squared [`91c7fb8`](https://github.com/ImageMagick/ImageMagick6/commit/91c7fb8ee5cc515402e4845280ea95dbb50eb8bd)
- no fabs() needed for PSNR distortion [`0401136`](https://github.com/ImageMagick/ImageMagick6/commit/0401136baf93646f792e9567daa7b5fd7e6e3563)
- correct PSNR location [`394d9cd`](https://github.com/ImageMagick/ImageMagick6/commit/394d9cda0d98b530e264e8c4d5a12c7e1f891f17)
- negate PSNR correlation image [`0c566eb`](https://github.com/ImageMagick/ImageMagick6/commit/0c566ebe3008cf9fa0aa696a973e47ac04a38ed5)
- correct max PSNR formula [`659a570`](https://github.com/ImageMagick/ImageMagick6/commit/659a570f16717527eaa016b499c20320fc95ee54)
- normalize PSNR metric [`95dd88a`](https://github.com/ImageMagick/ImageMagick6/commit/95dd88a58c0be76b7fd375f22787ddf641abf196)
- don't normalize PSNR [`83a43a9`](https://github.com/ImageMagick/ImageMagick6/commit/83a43a9df874c260b8eed8803bb34f57f6e0fb4e)
- clip MSE when computing PSNR [`fd35ec5`](https://github.com/ImageMagick/ImageMagick6/commit/fd35ec52a757f7bc2fac9e91c2dc6d3a67b2e2c7)
- fix PSNR metric [`c4c62f7`](https://github.com/ImageMagick/ImageMagick6/commit/c4c62f7ad65dc37b8c86f13623a742d2a87b689e)
- don't account for edge cases [`16c5eda`](https://github.com/ImageMagick/ImageMagick6/commit/16c5edaea755a106307c5a8fa0bef6b2fdfcb32a)
- convert nan & inf to null for JSON format [`a2e1ca1`](https://github.com/ImageMagick/ImageMagick6/commit/a2e1ca18cf5104a1c76f3239f3746a746f4099e7)
- set maximum PSNR to 216.3 for 16-bit images [`cc0311e`](https://github.com/ImageMagick/ImageMagick6/commit/cc0311e477e934dc79e974d7ad872ad0e577414d)
- set PSNR maximum to 120 [`d641878`](https://github.com/ImageMagick/ImageMagick6/commit/d641878438d47606c79c114bf66a282fad806cd5)
- use log10() directly [`6aca8d5`](https://github.com/ImageMagick/ImageMagick6/commit/6aca8d53539658a184509d1828de62dee80d44c1)
- reverse PSNR polarity [`a75b2ef`](https://github.com/ImageMagick/ImageMagick6/commit/a75b2ef4b258279aa531293ba0e6965c06a69f31)
- fix -fx option to prevent divide by zero [`e785bd1`](https://github.com/ImageMagick/ImageMagick6/commit/e785bd1e9d97511a6dca6db8042ef02a1490913c)
- fix PSNR metric [`4dc47e9`](https://github.com/ImageMagick/ImageMagick6/commit/4dc47e9c1a00d788aca8ded1071e79b519a1c534)
- eliminate compiler exception [`b6d4935`](https://github.com/ImageMagick/ImageMagick6/commit/b6d4935e0d6f551aca74c380f69e90281237e64f)
- revert [`8e4326c`](https://github.com/ImageMagick/ImageMagick6/commit/8e4326c2e75a09bde1cd4b504d6093256152d0e9)
- replace -nan with null [`25cc960`](https://github.com/ImageMagick/ImageMagick6/commit/25cc9605c4e8dc0682e3fc58440bcb1535acb290)
- replace -nan with null [`73ce836`](https://github.com/ImageMagick/ImageMagick6/commit/73ce8361dbfbcacfd4b37f74f351765307244d45)
- handle edge case for PHASH metric = nan [`65d271f`](https://github.com/ImageMagick/ImageMagick6/commit/65d271fdd36044c9fe3367d7b215a13171b3cfd7)
- NCC, DPC, PHASE, PHASH SHOULD NOT give an error here for equal size images with subimage-search as the images are not constant color [`4793fa4`](https://github.com/ImageMagick/ImageMagick6/commit/4793fa40a6b410c2b8f5723ef011e14eb96cb579)
- PHASH should trap for equal size image for subimage-search [`18ceb02`](https://github.com/ImageMagick/ImageMagick6/commit/18ceb025b0c468a48711b8a6da2521703d711ff4)
- the metrics NCC, PHASE and DPC will have a perfect match score (similarity value) at 1 [`cd1e490`](https://github.com/ImageMagick/ImageMagick6/commit/cd1e4905e4f8e8f58802bf55ad82470a83adf572)
- use log2() in calculation [`f76aa9e`](https://github.com/ImageMagick/ImageMagick6/commit/f76aa9e26f6342854a197f2622f86388f3649a40)
- correct AE metric [`2d08901`](https://github.com/ImageMagick/ImageMagick6/commit/2d08901675a0ba1badaf5d268fb85ff3ce114fc0)
- cosmetic [`b8d8dfe`](https://github.com/ImageMagick/ImageMagick6/commit/b8d8dfe799e812894d4b612d47c922ad8839d6bf)
- improve exception message [`d1eb439`](https://github.com/ImageMagick/ImageMagick6/commit/d1eb4395f0b85aac78aee10bdaa01edabe00f877)
- improve equal-sized image message [`f49ad5f`](https://github.com/ImageMagick/ImageMagick6/commit/f49ad5ff093f801399221b0ff5e2cd88bef1c5b7)
- default to a depth of 32 [`45f4ecb`](https://github.com/ImageMagick/ImageMagick6/commit/45f4ecbeb4cfaf3ef821a540969cbdf5dcec0d4b)
- restore parallelism when computing simularity [`b0d4a77`](https://github.com/ImageMagick/ImageMagick6/commit/b0d4a77e0b6ba91fa42172c134f123d44be97830)
- reduction is not supported in OpenMP 2.0 [`3007331`](https://github.com/ImageMagick/ImageMagick6/commit/30073311a8d70a9b282662aeb81e2a9fedb31592)
- initialize variance [`5773f68`](https://github.com/ImageMagick/ImageMagick6/commit/5773f687ab7b6cd420475dfa714479e03027729e)
- correct NCC metric [`85f65e8`](https://github.com/ImageMagick/ImageMagick6/commit/85f65e864ccceb46040380c1396a9d3db6953c0a)
- AE is sensitive to fuzz [`600b349`](https://github.com/ImageMagick/ImageMagick6/commit/600b349339984b8afaa45b56b6d010554160ba97)
- check for log10 edge cases [`69189d7`](https://github.com/ImageMagick/ImageMagick6/commit/69189d79f8d180e74871dbd6f455286f92c8cb7e)
- don't scale PHASH metric [`8a1533a`](https://github.com/ImageMagick/ImageMagick6/commit/8a1533a021daf5da50e859affef95e5e91d409f2)
- latest css [`dde98d5`](https://github.com/ImageMagick/ImageMagick6/commit/dde98d52aaa691b056c974a0ce2848186cb4ae19)
- add xmlns SVG declaration [`199dcd8`](https://github.com/ImageMagick/ImageMagick6/commit/199dcd833e5bde1fdc8f109f1746aaaa28bf8279)
- scale PHASH to quantum range [`129d2b7`](https://github.com/ImageMagick/ImageMagick6/commit/129d2b780a11e91cc0e266d0e13a09a31829f272)
- adjust similarity metric algorithm [`3b9303f`](https://github.com/ImageMagick/ImageMagick6/commit/3b9303fcb10e96ec863d698e04bfa1ef5f30d9f7)
- don't thread similarity check [`c345ff1`](https://github.com/ImageMagick/ImageMagick6/commit/c345ff1b365079a502369cbada0bf9a2f59f8619)
- NCC & PHASH traps on constant color images [`b39c25b`](https://github.com/ImageMagick/ImageMagick6/commit/b39c25b6f804f1642d34a1f5c495350564d49846)
- normalize phash metric [`5b2d972`](https://github.com/ImageMagick/ImageMagick6/commit/5b2d97214181baef7fce64cf95b644c9be7699da)
- eliminate compiler exception [`5341e2e`](https://github.com/ImageMagick/ImageMagick6/commit/5341e2ea00f69dfd0c1363f89cdab5d481a1133c)
- return correct location for NCC metric [`586eede`](https://github.com/ImageMagick/ImageMagick6/commit/586eede9fb7f9cc582ee80b366a130eeba75e2f4)
- should only get a warning for constant color images. [`6861903`](https://github.com/ImageMagick/ImageMagick6/commit/68619039358864ef21f6b3ed5eb429a0481ad8f4)
- NCC should only get a warning for constant color images [`ac9bd49`](https://github.com/ImageMagick/ImageMagick6/commit/ac9bd49691f879ca6b802f867d27a47ccfab703d)
- correct distortion for subimage search [`27a4b55`](https://github.com/ImageMagick/ImageMagick6/commit/27a4b557fb916e2dde791e7f887394adf0e27b13)
- eliminate compiler exception [`700edc2`](https://github.com/ImageMagick/ImageMagick6/commit/700edc2c7fb8d2bdb5eef24cc889f3996f7af314)
- correct AE metric [`0988537`](https://github.com/ImageMagick/ImageMagick6/commit/0988537948646ef9925c556b95f65a597b3b5c79)
- fix AE metric [`fa3b5ff`](https://github.com/ImageMagick/ImageMagick6/commit/fa3b5ff1c8a469ed89f7554e53175b7ac0d0556d)
- fix AE metric [`46b6029`](https://github.com/ImageMagick/ImageMagick6/commit/46b6029a479afbfa32e96fba0fbd35158226018f)
- fix AE metric [`42b57cc`](https://github.com/ImageMagick/ImageMagick6/commit/42b57ccf737874b7f480d8e93644950221f56814)
- correct AE metric [`3d6ebdf`](https://github.com/ImageMagick/ImageMagick6/commit/3d6ebdfd4874934d4c936bfe011c1722b0a49c10)
- correct AE metric [`c92a4a6`](https://github.com/ImageMagick/ImageMagick6/commit/c92a4a68e2e4ee38bb58ee34f6cdebb148e9efd3)
- Added a new define called bmp:ignore-filesize that can be used to ignore the file size of a bmp file (#372). [`3d0fa84`](https://github.com/ImageMagick/ImageMagick6/commit/3d0fa844e2766ab57f23e8640748dd8dc3d8795b)
- add compare private header [`fd87c5e`](https://github.com/ImageMagick/ImageMagick6/commit/fd87c5e0d634433264238e3d7f7d8f21e881235a)
- eliminate compiler warning [`ed89226`](https://github.com/ImageMagick/ImageMagick6/commit/ed892260077f55840614e268a9eaab1aa6a15099)
- correct PHASH metric [`7cd1908`](https://github.com/ImageMagick/ImageMagick6/commit/7cd1908651a74bf5aa0aecb958875cf0ea7ec31a)
- PHASH without subimage-search should show a message that it does not work well with constant color images [`f4892bb`](https://github.com/ImageMagick/ImageMagick6/commit/f4892bb985241afb8e0e7dbd297041bca96e3b4b)
- correct distortion values [`1ef978c`](https://github.com/ImageMagick/ImageMagick6/commit/1ef978c0d62cdcfb7abc4ace9173d73ab9b24697)
- RMSE is default metric [`0f69038`](https://github.com/ImageMagick/ImageMagick6/commit/0f690389d8f322159eb3441bece7698cab7976a5)
- eliminate compiler exception [`99b34de`](https://github.com/ImageMagick/ImageMagick6/commit/99b34debb6239bcc069e9db6b4fd6c1a6b0cb110)
- correct RMSE metric [`3cab2c3`](https://github.com/ImageMagick/ImageMagick6/commit/3cab2c32d52e7eabf9522ac20a575c8a461a9374)
- correct metric distortion [`870d169`](https://github.com/ImageMagick/ImageMagick6/commit/870d169193e9c00a8c70bb8d4951977b63dafefe)
- correct NCC metric [`1ec35da`](https://github.com/ImageMagick/ImageMagick6/commit/1ec35da30a99a03d69a957a8d9f8424cc0435c54)
- correct %[distortion] format [`43ae4e6`](https://github.com/ImageMagick/ImageMagick6/commit/43ae4e68a503c25c19bc661ff452618ff0cda194)
- correct distortion calculation [`e28c7d0`](https://github.com/ImageMagick/ImageMagick6/commit/e28c7d0e674dbe282e3a065b475a6de039093a4e)
- revert [`b6b367b`](https://github.com/ImageMagick/ImageMagick6/commit/b6b367be784c3ac1b0a51edce2ea3612ba08c1e2)
- correct distortion metric [`9cb09b4`](https://github.com/ImageMagick/ImageMagick6/commit/9cb09b4f3d60c2272e0d03eab2d712cfa98d68fd)
- tighten tolerance for matching maximum [`fbec636`](https://github.com/ImageMagick/ImageMagick6/commit/fbec63638b66c30c5195bd1ee0c201893b8bc04c)
- eliminate compiler error [`7d6fbbd`](https://github.com/ImageMagick/ImageMagick6/commit/7d6fbbdfa96cccaa8baa59dede617664f0b47a53)
- use DBL_MAX for maximum double value [`6b54e29`](https://github.com/ImageMagick/ImageMagick6/commit/6b54e2959e9e6fabb18ed859662d14736e06b966)
- correct minimum double value [`7e41115`](https://github.com/ImageMagick/ImageMagick6/commit/7e41115341cc707367b2f360c0f9fd8598db9c2e)
- correct NCC metric [`37e9131`](https://github.com/ImageMagick/ImageMagick6/commit/37e913181c52054c66d63bd15ed1a1c94ceef733)
- adjust threads macro [`fc0d04b`](https://github.com/ImageMagick/ImageMagick6/commit/fc0d04b267ef1c5972e4a2ac3c0c7d36bf4f3d34)
- restrict distortion to 0...1 [`d453a6f`](https://github.com/ImageMagick/ImageMagick6/commit/d453a6f1dee7f8aceb91a6cc963c5fc047ffbeb9)
- yikes!  reverse max & min [`ae313c6`](https://github.com/ImageMagick/ImageMagick6/commit/ae313c68dc241102fcd9ea59518595457f45a6d8)
- correct NCC metric [`c6b67f8`](https://github.com/ImageMagick/ImageMagick6/commit/c6b67f84e809aaf8a6872922bdd72227da78a64c)
- correct NCC metric [`c3e1627`](https://github.com/ImageMagick/ImageMagick6/commit/c3e1627aedb17e5e74bde72f449c86e1b1f2a0c0)
- correct NCC metric [`e8b39c5`](https://github.com/ImageMagick/ImageMagick6/commit/e8b39c5b2a625ed8d0fceaec17c25da9729f7295)
- correct NCC metric [`8c9a396`](https://github.com/ImageMagick/ImageMagick6/commit/8c9a396843452617e77656bdb3e720cec307b7af)
- correct PSNR metric [`2eaddad`](https://github.com/ImageMagick/ImageMagick6/commit/2eaddad003a933238a2fe2fb8cd87a968eb4e892)
- correct NCC metric [`e2804cf`](https://github.com/ImageMagick/ImageMagick6/commit/e2804cf1c4b4667e6a0609daf44fe7fb192609d9)
- restore threading in similarity search [`0b79df8`](https://github.com/ImageMagick/ImageMagick6/commit/0b79df8cb51107ecc8f42380f35c4040b14918db)
- Build ImageMagick on Windows with the pre-compiled configure binary [`02e2fa7`](https://github.com/ImageMagick/ImageMagick6/commit/02e2fa75f06c905ba8c8e53a3bbb7eb1ac3cdea7)
- correct MEPP metric [`d73b29b`](https://github.com/ImageMagick/ImageMagick6/commit/d73b29b6490355e33d3d8ecc60b52c89bca7f27a)
- correct AE metric [`00f8468`](https://github.com/ImageMagick/ImageMagick6/commit/00f8468e3d2584d4c6144efb0d18b459ffb5513b)
- normalize mean error [`ef1e736`](https://github.com/ImageMagick/ImageMagick6/commit/ef1e736decff381e3a52f21a9213a4a27d0bf37f)
- Also include the installer in the source archive. [`535da1a`](https://github.com/ImageMagick/ImageMagick6/commit/535da1a5a31d9b23e09a4ee20cd5ade7ab10bf08)
- eliminate compile exception [`2bd2bf5`](https://github.com/ImageMagick/ImageMagick6/commit/2bd2bf5d3c044ccdb85899620a6f6dee3957695b)
- improve numerical stability for gauss-jordan matrix elimination [`5630656`](https://github.com/ImageMagick/ImageMagick6/commit/5630656de7b2cffb530e4937840f5438cba0bf90)
- correct MEPP metric [`7e4b327`](https://github.com/ImageMagick/ImageMagick6/commit/7e4b3275eebedc521a8482f7c9b2a55a82ea4d14)
- check for negative sqrt() [`d1b5f9e`](https://github.com/ImageMagick/ImageMagick6/commit/d1b5f9e7d78297a1f5d9b6ef2a56d6d09eabb32a)
- correct fuzz metric [`d739d80`](https://github.com/ImageMagick/ImageMagick6/commit/d739d80267b08109474cff8413e8139d70aa9d51)
- optimize threads [`0aece4f`](https://github.com/ImageMagick/ImageMagick6/commit/0aece4f7859d5e6d53cf713ee7390843fcf4a213)
- correct pivots check [`8d46da6`](https://github.com/ImageMagick/ImageMagick6/commit/8d46da6aa60de16faa697f0c8a812d26320f3ead)
- eliminate compiler warning [`bb4541a`](https://github.com/ImageMagick/ImageMagick6/commit/bb4541ab14bbe8a321ad89c4aedae67706fbda2a)
- cosmetic [`2d7e67f`](https://github.com/ImageMagick/ImageMagick6/commit/2d7e67f9c5d2d0b639c48d9acea6d5848123b990)
- high precision gauss jordon elimination [`f6d6979`](https://github.com/ImageMagick/ImageMagick6/commit/f6d6979706f4725f63a31838637b551c58af0b97)
- respect time policy [`7611e69`](https://github.com/ImageMagick/ImageMagick6/commit/7611e69d4fdb056a5167d477139dee5cee5c4822)
- fine tune PerlMagick unit tests [`357cad6`](https://github.com/ImageMagick/ImageMagick6/commit/357cad632cd4afae90f559c7b143cea1f6ac982c)
- fix image time-to-live [`b47b292`](https://github.com/ImageMagick/ImageMagick6/commit/b47b29245e68565a61030dffbfb23474227f434b)
- correct Gauss-Jorfan elimination algorithm [`76fb4a8`](https://github.com/ImageMagick/ImageMagick6/commit/76fb4a80bf2cc98a2f0f64ad1578c7f4761a95c3)
- rename private safe recipicol and log10 macros [`27920fc`](https://github.com/ImageMagick/ImageMagick6/commit/27920fc075a200e0de9961874053dfc3fb044e63)
- correct FUZZ metric [`f2b74be`](https://github.com/ImageMagick/ImageMagick6/commit/f2b74be91b0836922ba18ce7b3f4de3d936a423d)
- correct various metrics [`132e097`](https://github.com/ImageMagick/ImageMagick6/commit/132e097f73e0840276827110178593c1908789a6)
- correct FUZZ metric [`b911853`](https://github.com/ImageMagick/ImageMagick6/commit/b91185329f3e2501aca84d6f7f33647f7b00145a)
- correct NCC metric [`3409c25`](https://github.com/ImageMagick/ImageMagick6/commit/3409c2584dd29eec148ccfd7b89b8d4f708c9042)
- respect JXR compression quality [`57a1c52`](https://github.com/ImageMagick/ImageMagick6/commit/57a1c5258b46c42162be377e0512562a1b0ead02)
- Also enable the _WINDOWS_SUPPORT defines when _WIN32_WINNT is set. [`dbf86f8`](https://github.com/ImageMagick/ImageMagick6/commit/dbf86f8e671e08f15a4a51653cbbde0fd8cddef3)
- correct label position for concatenated images [`6b1052f`](https://github.com/ImageMagick/ImageMagick6/commit/6b1052fb640d0d48c3eb3542678eb98e14477294)
- set image type to palette for PNG8 [`b2ff91e`](https://github.com/ImageMagick/ImageMagick6/commit/b2ff91eaa019cc468c72617ce77b46bb53789611)
- correct NCC metric [`023d8d7`](https://github.com/ImageMagick/ImageMagick6/commit/023d8d741ae07d9142d2b606fc41d796bf778425)
- correct NCC metric [`391550d`](https://github.com/ImageMagick/ImageMagick6/commit/391550db3479556bedd2b1c6d18aea87c98bb36d)
- correct PHASH metric [`8ce7faf`](https://github.com/ImageMagick/ImageMagick6/commit/8ce7fafcbee6fc8db47dd269468a39b7972110e4)
- fix uninitialized value [`fe18924`](https://github.com/ImageMagick/ImageMagick6/commit/fe1892408ef8910b416061306b799ec005855d50)
- correct NCC metric [`a5fa938`](https://github.com/ImageMagick/ImageMagick6/commit/a5fa938da0a4ebd2f8234790dbac9999499e26ef)
- correct FUZZ metric [`982682a`](https://github.com/ImageMagick/ImageMagick6/commit/982682aac82643fdc5c4c733b87d1bd003d7fc2f)
- https://github.com/ImageMagick/ImageMagick/issues/8212 [`8aa8c16`](https://github.com/ImageMagick/ImageMagick6/commit/8aa8c16aaaf244a27fb5052db881dbc4d401c8b9)
- support heic:cicp define [`5e10087`](https://github.com/ImageMagick/ImageMagick6/commit/5e1008713335269da6bbf9155d5df7ff05a7e065)
- support heic:cicp define [`09017c4`](https://github.com/ImageMagick/ImageMagick6/commit/09017c4cee8f7639fc92853d1343e8ab0f220328)
- let libheif determine the default CICP parameters [`f85783d`](https://github.com/ImageMagick/ImageMagick6/commit/f85783d12fc9d50d21205f6f6ae74d3e65cb1937)
- correct PerlMagick montage unit tests [`b432bc7`](https://github.com/ImageMagick/ImageMagick6/commit/b432bc7654939475777c6e12cdcc94ce7a3c26d6)
- limit uncompressed PBM images to 70 characters [`43afee6`](https://github.com/ImageMagick/ImageMagick6/commit/43afee662f9574c63b2b6a13fbf67c1b2436ba7d)
- eliminate compiler warning [`fbcc106`](https://github.com/ImageMagick/ImageMagick6/commit/fbcc1066e921edaa1cc1069502414f6895293a95)
- revert [`0a02fb4`](https://github.com/ImageMagick/ImageMagick6/commit/0a02fb418bf52601650349b3ab3844d9dcc31a1b)
- https://github.com/ImageMagick/ImageMagick/issues/8212 [`eafd854`](https://github.com/ImageMagick/ImageMagick6/commit/eafd854ea47f58054d6cb4b1983f43586cbe8c3a)
- check for near zero [`9fd7112`](https://github.com/ImageMagick/ImageMagick6/commit/9fd7112e86c4efa5d77353d857c55972c1939113)
- https://github.com/ImageMagick/ImageMagick/issues/8217 [`8035581`](https://github.com/ImageMagick/ImageMagick6/commit/80355815667467a40e380376d5c886903a4c5829)
- eliminate compiler exception [`cc30d67`](https://github.com/ImageMagick/ImageMagick6/commit/cc30d67b3294a15b4cfd6a69e49da6c168e62bd0)
- cosmetic [`3ec699c`](https://github.com/ImageMagick/ImageMagick6/commit/3ec699c9a4d5a713dd6c470dcd7cdac3beb4cc79)
- Correct possible out of bounds read of a single byte. [`79b6ed0`](https://github.com/ImageMagick/ImageMagick6/commit/79b6ed03770781d996d1710b89fbb887e5ea758a)
- correct FUZZ metric [`7cbbc13`](https://github.com/ImageMagick/ImageMagick6/commit/7cbbc133b773636e17ca817daa5318be64361706)
- Fixed memory leak when entering StreamImage multiple times. [`d494605`](https://github.com/ImageMagick/ImageMagick6/commit/d49460522669232159c2269fa64f73ed30555c1b)
- use the mean fuzz [`fa4c28d`](https://github.com/ImageMagick/ImageMagick6/commit/fa4c28da1afa392baf8b67967e626955846086fa)
- use variance-style combined fuzz [`e61cf13`](https://github.com/ImageMagick/ImageMagick6/commit/e61cf13c3091bfd42e12210fca7b1832cef71a3b)
- adjust space left after a possible reallocation [`35e9bd3`](https://github.com/ImageMagick/ImageMagick6/commit/35e9bd393c39e1b59ca224c95212d3a7a9dc63f7)
- https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qh3h-j545-h8c9 [`643deeb`](https://github.com/ImageMagick/ImageMagick6/commit/643deeb60803488373cd4799b24d5786af90972e)
- correct FUZZ metric [`ea0944a`](https://github.com/ImageMagick/ImageMagick6/commit/ea0944a4a7f8d3aedc2445518b55205dde571e60)
- revert [`41f19eb`](https://github.com/ImageMagick/ImageMagick6/commit/41f19eb78795efd3cf3a6a8e79a0cc40ade645f8)
- correct FUZZ metric [`bf7d86c`](https://github.com/ImageMagick/ImageMagick6/commit/bf7d86cac1937113c04a50c3078f2f97c0401c83)
- correct AE metric [`135e28b`](https://github.com/ImageMagick/ImageMagick6/commit/135e28b108c582f8de285670982b585c6a782ca8)
- omp.h uses templating; it cannot appear in a C block with c++ compiler [`c034e8d`](https://github.com/ImageMagick/ImageMagick6/commit/c034e8da2ea5f9fae233ffa51c3048f596ac62ad)
- correct time limit initialization [`4d65554`](https://github.com/ImageMagick/ImageMagick6/commit/4d65554a5ec652ac2827e506b760e5c3ea400b62)
- initialize the time limit [`39a7dd9`](https://github.com/ImageMagick/ImageMagick6/commit/39a7dd9dd61282f41dd6e0d5adbed4a720c7cabe)
- return false if not path is not populated [`ecd168d`](https://github.com/ImageMagick/ImageMagick6/commit/ecd168d74a706524fefa98244fc51cf8abfc1b77)
- initialize image pixels [`1bfc536`](https://github.com/ImageMagick/ImageMagick6/commit/1bfc536e1c17eae12280c62712644e253864a754)
- use same metric for similarity and distortion [`8cf29e1`](https://github.com/ImageMagick/ImageMagick6/commit/8cf29e1e0a9c94b880fb4a1996b8f54f0110a69c)
- near zero becomes zero [`1f10976`](https://github.com/ImageMagick/ImageMagick6/commit/1f109762ec5f32d5f84e69e7eaaa7918d758db52)
- eliminate compile exception [`c354e6f`](https://github.com/ImageMagick/ImageMagick6/commit/c354e6f709f54e2075c37922f5dc23a55084b19e)
- include alpha channel in the similarity metric [`d4bdac6`](https://github.com/ImageMagick/ImageMagick6/commit/d4bdac690c1225ea763354c842a7644c185e1916)
- correct distortion for subimage search [`05a2375`](https://github.com/ImageMagick/ImageMagick6/commit/05a23753ab754953532a8ce5fac56b50ab217c8a)
- release [`363f86d`](https://github.com/ImageMagick/ImageMagick6/commit/363f86d818f807e49269287be9c326f658379685)

## [6.9.13-25](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-24...6.9.13-25) - 2025-03-29

### Commits

- beta release [`920f916`](https://github.com/ImageMagick/ImageMagick6/commit/920f9168e1d5f29e88cbc8755e049d3260f34902)
- ... [`2f24b59`](https://github.com/ImageMagick/ImageMagick6/commit/2f24b598fbf4259624e8130dbea05907f9205b55)
- set PSNR for identical images to 48.1647db [`388e440`](https://github.com/ImageMagick/ImageMagick6/commit/388e44080959e008272741c49523279f0ff4fd45)
- correct exception tag [`00f150a`](https://github.com/ImageMagick/ImageMagick6/commit/00f150a3f651e4583da21d266cb3ff6a7057054d)
- reverse PSNR edge cases [`4433d13`](https://github.com/ImageMagick/ImageMagick6/commit/4433d13269bfed7a6e2aa464032263e4526aa618)
- negate AE/PAE correlation image [`6776fc4`](https://github.com/ImageMagick/ImageMagick6/commit/6776fc47034c1423c4e382784326031460e01c7a)
- support -adjoin setting [`cafe026`](https://github.com/ImageMagick/ImageMagick6/commit/cafe0267c2132c57685143f752a5f92901395b04)
- initialize channel minimum [`1a5c606`](https://github.com/ImageMagick/ImageMagick6/commit/1a5c6061287a155a6e8d95ca3a1dfdc655b9b8fc)
- revert [`4cadce6`](https://github.com/ImageMagick/ImageMagick6/commit/4cadce6c88ed0cd3452c436e8ab734862dbe406d)
- invert MEPP metric correlation image [`4ac361b`](https://github.com/ImageMagick/ImageMagick6/commit/4ac361b4351505d8fe8cf7a1456ea1052b9183ac)
- correct PSNR distortion [`d0749f0`](https://github.com/ImageMagick/ImageMagick6/commit/d0749f0f318a504c9130a352df05c7f07d51a5a8)
- list pcl6 delegate [`cfeca42`](https://github.com/ImageMagick/ImageMagick6/commit/cfeca42263911b9ce561e8aba94e796390fa3f55)
- change pcl6 color device [`cc0242d`](https://github.com/ImageMagick/ImageMagick6/commit/cc0242d86df09f10fb3d8a3e6a6b0322a275b60a)
- fix syntax error [`ba55740`](https://github.com/ImageMagick/ImageMagick6/commit/ba55740196c48bb40599561529d6b5aa44c58abc)
- correct PSNR metric [`bc4f748`](https://github.com/ImageMagick/ImageMagick6/commit/bc4f74859982d071b011ce8bde16d387f81810de)
- render closed sub-path poly lines [`5a29c56`](https://github.com/ImageMagick/ImageMagick6/commit/5a29c566afb4cdfc01eb005c2cfb29221871f8be)
- release [`10f84a8`](https://github.com/ImageMagick/ImageMagick6/commit/10f84a86515a7d9ec4c7a11d2249def100266846)

## [6.9.13-24](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-23...6.9.13-24) - 2025-03-18

### Commits

- beta release [`2247c2c`](https://github.com/ImageMagick/ImageMagick6/commit/2247c2cb107117c55ac6d8002c49d888ae56c9d9)
- TIFFGetFieldDefaulted doesn't work for TIFFTAG_PHOTOMETRIC so we need to use TIFFGetField instead. [`1b98cac`](https://github.com/ImageMagick/ImageMagick6/commit/1b98cace9eb894634f3226660baa18eaccbe25d7)
- special similarity one-off if image and reconstruction have same dimensions [`805e086`](https://github.com/ImageMagick/ImageMagick6/commit/805e086df44e78873a76c777af24bce58e72075b)
- scale PSNR output by 100 [`e895aba`](https://github.com/ImageMagick/ImageMagick6/commit/e895abab9434d5ea6bb55dab810a795b2625f294)
- scale PSNR by 48.1647 [`0189379`](https://github.com/ImageMagick/ImageMagick6/commit/0189379093bcc98ad14029dec76094cdd45e2042)
- revert special case where target and reconstruction is the same dimensions [`f77c508`](https://github.com/ImageMagick/ImageMagick6/commit/f77c5085cb1d00b409e3bb973b2f49082d6de4c5)
- special case where target and reconstruction are same size [`25b191c`](https://github.com/ImageMagick/ImageMagick6/commit/25b191c2035266f7955bf5ba6d8f1e33262ac774)
- verify ghostscript alpha device [`0effc7e`](https://github.com/ImageMagick/ImageMagick6/commit/0effc7e7514cbc8e4106f375c30405eeac15d673)
- improve detection of RLE decoding [`2724f9d`](https://github.com/ImageMagick/ImageMagick6/commit/2724f9d77d3c7ccfb4a73e250d51bd5ceaaa3590)
- strip thumbnail URI of decorators [`c1e7d5a`](https://github.com/ImageMagick/ImageMagick6/commit/c1e7d5aee04b0e47345daab850f0c21375aa9ee7)
- respect filename:literal define for both input and output filenames [`cdb3ca7`](https://github.com/ImageMagick/ImageMagick6/commit/cdb3ca7b4e6a5985dc37f7e37300722e8fa5e1f4)
- revert [`c18e025`](https://github.com/ImageMagick/ImageMagick6/commit/c18e0250e32f37531ed953466928dbdef2064a1b)
- switch arguments [`e4ecf65`](https://github.com/ImageMagick/ImageMagick6/commit/e4ecf655035158460868ec970af9f7bb66144d69)
- revert [`c1095aa`](https://github.com/ImageMagick/ImageMagick6/commit/c1095aa3453483cbe34b678519f0b44ab54717d2)
- fix PSNR metric to return the correct DB [`8e1ac68`](https://github.com/ImageMagick/ImageMagick6/commit/8e1ac68c4681babe15baf66ada65a4ee2bceadb7)
- release [`f4921d7`](https://github.com/ImageMagick/ImageMagick6/commit/f4921d7ede41a46451a4da489b84a57a98c3f044)

## [6.9.13-23](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-22...6.9.13-23) - 2025-03-09

### Commits

- beta release [`f607149`](https://github.com/ImageMagick/ImageMagick6/commit/f6071496a6ae14066ed57fd6acf74b7b19019715)
- ... [`d56ffb7`](https://github.com/ImageMagick/ImageMagick6/commit/d56ffb7b00051c070fc3ca9ac127392d800665d3)
- include tRNS chunk [`a7ea111`](https://github.com/ImageMagick/ImageMagick6/commit/a7ea11105c3b6f1975ebf13c24b047099291542e)
- latest documentation [`a1f7ff5`](https://github.com/ImageMagick/ImageMagick6/commit/a1f7ff5dc70f3bbd24585225f1544c5e8cbf7ed5)
- ... [`36d4c94`](https://github.com/ImageMagick/ImageMagick6/commit/36d4c941082f4122db458fbae81b36c47a18231d)
- support parallel DNG image conversion [`21dc18a`](https://github.com/ImageMagick/ImageMagick6/commit/21dc18adafa250811c43662ee7365254ba79b8ca)
- detect invalid compression BMP [`60f2502`](https://github.com/ImageMagick/ImageMagick6/commit/60f2502ae79fea05f8adf57693df2d0b9ed49825)
- default to true-color alpha [`d27ad99`](https://github.com/ImageMagick/ImageMagick6/commit/d27ad990c08bd6ab9c2cd441aae35726a31632d2)
- release [`5f062bb`](https://github.com/ImageMagick/ImageMagick6/commit/5f062bb3185756bda86d579ef9ad0ac59cd71320)

## [6.9.13-22](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-21...6.9.13-22) - 2025-02-22

### Merged

- Bump azure/trusted-signing-action from 0.5.0 to 0.5.1 [`#359`](https://github.com/ImageMagick/ImageMagick6/pull/359)

### Commits

- ... [`5d6cb68`](https://github.com/ImageMagick/ImageMagick6/commit/5d6cb68c7edee14367bc7c789c3a3eff9573e207)
- latest documentation update [`cbd9f22`](https://github.com/ImageMagick/ImageMagick6/commit/cbd9f222d3f7e3c157fe99f1766d904c75e984cb)
- support svg:embedding define [`3afd169`](https://github.com/ImageMagick/ImageMagick6/commit/3afd169f8f20254686fe7c83e0edcf92a75baa74)
- add similarity metric to compare output [`a020142`](https://github.com/ImageMagick/ImageMagick6/commit/a02014277fe46f48faddcf1b3c82161d3046fd54)
- add distortion to NCC metric [`a967e06`](https://github.com/ImageMagick/ImageMagick6/commit/a967e06601f2b5eb77fee0ea60fb03f57bf3094a)
- report similarity metric [`802ba5c`](https://github.com/ImageMagick/ImageMagick6/commit/802ba5c484bf6c4825dccec16da5a199640b667d)
- prevent possible ssize overflow [`8cbd11e`](https://github.com/ImageMagick/ImageMagick6/commit/8cbd11e5828175834c0bc222c6c793f39bea5276)
- Group 4 compression is designed for bilevel images (black and white) [`53fccd7`](https://github.com/ImageMagick/ImageMagick6/commit/53fccd7930f913940c29aeabd0894186520d21a9)
- check for pow(0) [`9273220`](https://github.com/ImageMagick/ImageMagick6/commit/9273220ba2d2981717754efb4754177a076f3c77)
- 0 is a special case for pow() [`3a3deb5`](https://github.com/ImageMagick/ImageMagick6/commit/3a3deb5fbe7d3c7e33952a2b92aaaf8d679786ab)
- dedicate more threads to similarity [`6e3fe37`](https://github.com/ImageMagick/ImageMagick6/commit/6e3fe37459f28bcaa51947185872dff57f2a9a7e)
- improve data locality by keeping the thread's working set within a small region of memory. [`c8bb4a6`](https://github.com/ImageMagick/ImageMagick6/commit/c8bb4a638ddb96b09e37a8853fb0e1d21eea6562)
- dissimilarity is a warning [`2fa73c7`](https://github.com/ImageMagick/ImageMagick6/commit/2fa73c7c331070fdcd1afba2b50d9b38c7b05596)
- normalize PSNR metric [`d57175d`](https://github.com/ImageMagick/ImageMagick6/commit/d57175d87c930d7ab5c92985af3c05cfd1a80d94)
- cosmetic [`f253296`](https://github.com/ImageMagick/ImageMagick6/commit/f2532964ef7ecc504b7bdb7f74934062729c9744)
- lasted autoconf upgrade [`ac8570d`](https://github.com/ImageMagick/ImageMagick6/commit/ac8570d4c9e719375538b155feb0b2d7233d3148)
- initialize dissimilarity thresold to PI [`8712cfa`](https://github.com/ImageMagick/ImageMagick6/commit/8712cfa6ecc49c897aee9858d75fba4b9971f90f)
- magnitude complex images requires double pixel packets [`cb2e860`](https://github.com/ImageMagick/ImageMagick6/commit/cb2e860402633a5f86b8a6c0a559f5628a432ddb)
- improve error message [`0d4d4e9`](https://github.com/ImageMagick/ImageMagick6/commit/0d4d4e999516dc084ba5501c0b1a3760971dfac6)
- increased accuracy for XYZ color conversion [`3359ec0`](https://github.com/ImageMagick/ImageMagick6/commit/3359ec041b023746648f631de07c4d7a63c3bd74)
- normalize PSNR metric [`e098dc5`](https://github.com/ImageMagick/ImageMagick6/commit/e098dc56867f1c93d4189b8afc88997914112783)
- similary image must match between the frequency and spatial domains [`486063f`](https://github.com/ImageMagick/ImageMagick6/commit/486063f7e33856f048c9bcc79ad8b73889346578)
- squash compiler bug [`bf88cc8`](https://github.com/ImageMagick/ImageMagick6/commit/bf88cc812ed2e1906bb030c0fb78e5876b16a893)
- pending issue when comparing two images of the same dimensions [`da57a41`](https://github.com/ImageMagick/ImageMagick6/commit/da57a418b6533a24ee8ab312e69d94477487766e)
- throw warning when reference image is wider or taller target image [`253f752`](https://github.com/ImageMagick/ImageMagick6/commit/253f752723d570cd743282105d4bd71bd480303d)
- Update the image depth after this has been changed by SetQuantumFormat. [`c99cbc8`](https://github.com/ImageMagick/ImageMagick6/commit/c99cbc8d8663248bf353cd9042b04d7936e7587a)
- Corrected patch. [`dfa1270`](https://github.com/ImageMagick/ImageMagick6/commit/dfa1270146d8c6f9b252a66228ca15ee62aa75f2)
- the correlation image is now the same size as the reference image [`c6272cc`](https://github.com/ImageMagick/ImageMagick6/commit/c6272cce48339f8bae1ddaeceda7f410751174a3)
- negate correlation image for NCC metric [`61c6651`](https://github.com/ImageMagick/ImageMagick6/commit/61c6651598303088c7041c5c69489f424164b381)
- check for EOF condition before setting the image background [`568daab`](https://github.com/ImageMagick/ImageMagick6/commit/568daaba2a0769699c48992a6edc83d2beeef7a5)
- conditionally compile heif_context_set_maximum_image_size_limit() [`bc4d820`](https://github.com/ImageMagick/ImageMagick6/commit/bc4d8207b15515dd087de8e4697d880d14453d21)
- white is maximum point of the correlation image [`4761dcb`](https://github.com/ImageMagick/ImageMagick6/commit/4761dcb9982dff9cb3761c60d2d937e6548c418c)
- eliminate compiler exception [`fd30fcb`](https://github.com/ImageMagick/ImageMagick6/commit/fd30fcb4001dcc800d8186a5a2c0fb488b6bb784)
- ensure similarity looping respects the resouce thread limit [`4d8d717`](https://github.com/ImageMagick/ImageMagick6/commit/4d8d717d5dcbc3153675dd9e6aec2dd21426a312)
- average composite channel for PSNR metric [`99102c7`](https://github.com/ImageMagick/ImageMagick6/commit/99102c7ae467edec110fc67c070f009c44006a6d)
- correlation image initialization optimization [`47c5e23`](https://github.com/ImageMagick/ImageMagick6/commit/47c5e23fe0341146c63f07334d0f90ae1d2772f9)
- improve SVG recursion checking [`bcf7410`](https://github.com/ImageMagick/ImageMagick6/commit/bcf741090c5c50944667312faf91efb8937e9c24)
- squash lint warning [`c27b293`](https://github.com/ImageMagick/ImageMagick6/commit/c27b29395d022f816cfeb922f55465b6e05db1f1)
- release [`7170b91`](https://github.com/ImageMagick/ImageMagick6/commit/7170b91783aabcc39c0c4be1c861b1099261676e)

## [6.9.13-21](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-19...6.9.13-21) - 2024-12-22

### Commits

- beta release [`34b08cc`](https://github.com/ImageMagick/ImageMagick6/commit/34b08cc1bf6ec1d6a58ccc9320f3702518041537)
- check to ensure subimage is smaller than the reference image [`8742d87`](https://github.com/ImageMagick/ImageMagick6/commit/8742d877fba26acf066ba4dcfeada6d9dac77ac5)
- don't throw exception in SetImageInfo() [`5bd92ae`](https://github.com/ImageMagick/ImageMagick6/commit/5bd92aed1931f243fa2cc29dbf8dc719a5f61ed0)
- prevent cursor from going out of bounds [`85ad0f7`](https://github.com/ImageMagick/ImageMagick6/commit/85ad0f712bd2fde45920546eb281b32e1b193bc1)
- support jpeg:restart-interval define [`ad93064`](https://github.com/ImageMagick/ImageMagick6/commit/ad93064d7e91bc6cc20bc3d4d3d3a71897a3d540)
- set defaults before restart interval [`c395ad6`](https://github.com/ImageMagick/ImageMagick6/commit/c395ad64f86bb0c0250794594a4d7a682a1b387d)
- RPM build restored [`729a77f`](https://github.com/ImageMagick/ImageMagick6/commit/729a77f90c720ef747dd83bdf67a231293a45a93)
- Added missing libtiff version check (#355). [`09e5a7c`](https://github.com/ImageMagick/ImageMagick6/commit/09e5a7c0e1f6b53e47aeee7ccb158fadaa2349f1)
- check for invalid BMP image [`1b21aee`](https://github.com/ImageMagick/ImageMagick6/commit/1b21aeea8c96b28c5692a72399a1bacc7e0c0bce)
- revert invalid BMP check [`58075e4`](https://github.com/ImageMagick/ImageMagick6/commit/58075e4e86d9b9d702b296ba798d5b3d51c7a0ac)
- Fixed possible memory leak. [`54ddd07`](https://github.com/ImageMagick/ImageMagick6/commit/54ddd07efa56b8ce4f000d0a9db40547ad7ed36b)
- detect invalid BMP image [`07a679d`](https://github.com/ImageMagick/ImageMagick6/commit/07a679da5d9820526a64171d06d25a8eedf53797)
- optimize check [`9ba1c43`](https://github.com/ImageMagick/ImageMagick6/commit/9ba1c433c1d64264ba72b6727aed150dd696c069)
- ... [`6070f21`](https://github.com/ImageMagick/ImageMagick6/commit/6070f21a69c6b0595af1460ab7ba7d58c92273b4)
- restore GROUP4 raw to working order [`3a2476f`](https://github.com/ImageMagick/ImageMagick6/commit/3a2476f0404f692e611ca606d19e637c85348db4)
- Corrected bytes per line check that should be 250 instead of 200 (https://github.com/ImageMagick/ImageMagick/issues/7837) [`ed51e0e`](https://github.com/ImageMagick/ImageMagick6/commit/ed51e0e32b1ca2f505d0c1149c3728bc02f26f07)
- insert missing brackets [`ab6d7a5`](https://github.com/ImageMagick/ImageMagick6/commit/ab6d7a5a9a1f8021f7c82b86203ca564e5f74d78)
- bogus image destroy [`6901bbd`](https://github.com/ImageMagick/ImageMagick6/commit/6901bbda429621dbb3e72da939511a982b9378f5)
- Get the extra samples and sample info at another spot because something is changing the values in sample_info (https://github.com/ImageMagick/ImageMagick/discussions/7848). [`15ec380`](https://github.com/ImageMagick/ImageMagick6/commit/15ec380f57ae5bf9f377df732f6c04538033156a)
- release [`8c57a5a`](https://github.com/ImageMagick/ImageMagick6/commit/8c57a5ac2f7d402ebc7e119cec58f6945f5427ea)
- beta release [`651a394`](https://github.com/ImageMagick/ImageMagick6/commit/651a39460d509fdc83bea2b2b7ca21cacaee4b33)
- distiguish between single and double quote for delegates [`6af786e`](https://github.com/ImageMagick/ImageMagick6/commit/6af786e4441e7f8b4ccadb18bd30e95930e7ac43)
- Corrected pad calculation for indexed alpha tiff image. [`3fc44fa`](https://github.com/ImageMagick/ImageMagick6/commit/3fc44fa5a92fb51a2ea74462d7d5100bdae21a3d)
- Added missing call to SetMagickThreadValue inside ReadGROUP4Image. [`c5702cb`](https://github.com/ImageMagick/ImageMagick6/commit/c5702cb43ca7c5f42a2f17d3b2a48fb8e4a1291b)
- escape delegate commands [`0a3d14f`](https://github.com/ImageMagick/ImageMagick6/commit/0a3d14f67c5614734b1060a80765a4cad6e973b6)
- update PICT unit test [`1b20e13`](https://github.com/ImageMagick/ImageMagick6/commit/1b20e13350cafafb16426aefbe0887092df54a74)
- release [`48bc599`](https://github.com/ImageMagick/ImageMagick6/commit/48bc599ed9499715bc5a4a3076b4a92bd962826e)

## [6.9.13-19](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-18...6.9.13-19) - 2024-11-16

### Commits

- beta release [`94750b0`](https://github.com/ImageMagick/ImageMagick6/commit/94750b021707cec7aaf019d445c6d907300bcf33)
- reference ctdlib [`2f72e75`](https://github.com/ImageMagick/ImageMagick6/commit/2f72e7556e782054169ac5a758f828e3ce39187b)
- remove new operator definition [`1a18ef0`](https://github.com/ImageMagick/ImageMagick6/commit/1a18ef00eef26202d061db424c500e52e25d2f80)
- Make it more clear that people should upgrade to ImageMagick 7. [`c3bd263`](https://github.com/ImageMagick/ImageMagick6/commit/c3bd263a10cc1d145ef62476fd3013e10730ac9a)
- No longer get the extra_samples twice and refactored setting of the alpha and attributes. [`7e3ec72`](https://github.com/ImageMagick/ImageMagick6/commit/7e3ec7224e7dcefd12a4a0ddb1e3b6327b735a1f)
- using ptrdiff_t is recommended for pointer arithmetic in C [`2794ae7`](https://github.com/ImageMagick/ImageMagick6/commit/2794ae75ea0c5ccce00dcad1caea1c5ce0a55802)
- use ptrdiff_t where appropriate [`dda110f`](https://github.com/ImageMagick/ImageMagick6/commit/dda110fd3001c4e18ec2497ec9f7bc73e8ed724e)
- cosmetic [`2f31b22`](https://github.com/ImageMagick/ImageMagick6/commit/2f31b22426db4acbd990f96df8f3291f65db9d93)
- use ptrdiff_t [`31b5121`](https://github.com/ImageMagick/ImageMagick6/commit/31b5121b6f3659644467440a250a2c5dc60ffa8e)
- use ptrdiff_t for pointer offsets [`39d0ec9`](https://github.com/ImageMagick/ImageMagick6/commit/39d0ec9b3f2ccc1a04cc914434f496a17174611f)
- use ptrdiff_t for pointer offsets [`fc167fa`](https://github.com/ImageMagick/ImageMagick6/commit/fc167fa18c2fd120a25e5a92fde0070c54e4c25c)
- Fixed calculation of the padding in the tiff decoder. [`55b638f`](https://github.com/ImageMagick/ImageMagick6/commit/55b638f7c89ea21324568e6585912ca4a17b1e54)
- Corrected check for max channels in the tiff decoder. [`3fb1215`](https://github.com/ImageMagick/ImageMagick6/commit/3fb12155bd27ef0346e8e0409b98601e08b6974f)
- RPM spec files are finicky [`e6d0840`](https://github.com/ImageMagick/ImageMagick6/commit/e6d08400d23d8e59e7c4000bde05c79799abe00a)
- Increased buffer size for heif_has_compatible_brand. [`69ff79c`](https://github.com/ImageMagick/ImageMagick6/commit/69ff79cf252cc11628577cc94ca98d84a6aaa7d2)
- The extra_samples should not be subtracted from the samples_per_pixel when calculating the padding in the tiff coder. [`d159095`](https://github.com/ImageMagick/ImageMagick6/commit/d159095f1da67c5bfce010596e2570bf5925144a)
- release [`3eaacdd`](https://github.com/ImageMagick/ImageMagick6/commit/3eaacdd9c3c59e245ba2c80768d48dcd4689f796)

## [6.9.13-18](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-17...6.9.13-18) - 2024-11-09

### Merged

- Fix missing 'tiff:endian' image property [`#347`](https://github.com/ImageMagick/ImageMagick6/pull/347)
- Bump azure/trusted-signing-action from 0.4.0 to 0.5.0 [`#346`](https://github.com/ImageMagick/ImageMagick6/pull/346)

### Commits

- beta release [`aa4efd0`](https://github.com/ImageMagick/ImageMagick6/commit/aa4efd0a11dc9dc440be0a8e1ccc93f798015591)
- update web page [`7b2271e`](https://github.com/ImageMagick/ImageMagick6/commit/7b2271e52d9c84a5be8b57f8806d27482983f050)
- don't process TIFF image if there is an exception [`af3a0f7`](https://github.com/ImageMagick/ImageMagick6/commit/af3a0f789d5f489a7b068b550001db8c7c9af22e)
- correct download links [`b3d5d4a`](https://github.com/ImageMagick/ImageMagick6/commit/b3d5d4a79f10e3e30252563d769ce80ce3dab56d)
- Added missing calls to CloseBob. [`a61d721`](https://github.com/ImageMagick/ImageMagick6/commit/a61d721e3633724692590455a01fe76eff13b229)
- support ICON size of 512 (https://github.com/ImageMagick/ImageMagick/issues/7684) [`8ba147b`](https://github.com/ImageMagick/ImageMagick6/commit/8ba147b56301bebc44fe124ca6979439b00b451c)
- do not "ping" image for identify:locate define (https://github.com/ImageMagick/ImageMagick/issues/7693) [`49b4985`](https://github.com/ImageMagick/ImageMagick6/commit/49b4985e29200d7ce45dc8b0d490ce1848eed907)
- don't truncate "clipboard" delegate [`cec3852`](https://github.com/ImageMagick/ImageMagick6/commit/cec38526e8d8fe2d88b2c4dc38af1d81953a3672)
- increase the default undo cache limit [`eca6974`](https://github.com/ImageMagick/ImageMagick6/commit/eca6974d08286d604cb53aec454fce095e9ffc8a)
- export exception when undo resource limit exceeded [`821c82f`](https://github.com/ImageMagick/ImageMagick6/commit/821c82f02ffd3ce6cacf659c1d6ab5937a9af4ae)
- Lab translation not required for HDRI support (https://github.com/ImageMagick/ImageMagick/issues/7724) [`6d8ede7`](https://github.com/ImageMagick/ImageMagick6/commit/6d8ede7d8d6d6e1b8159e926c9803e1b55a26386)
- latest autoconf/automake update [`92ad195`](https://github.com/ImageMagick/ImageMagick6/commit/92ad195146540bddbb69a893d9df0b8341f613db)
- eliminate g++ 14 exceptions [`4358f63`](https://github.com/ImageMagick/ImageMagick6/commit/4358f63e7ba3ef38ef639a7ee20222c2bd7a39ca)
- Silence build error. [`bf95f05`](https://github.com/ImageMagick/ImageMagick6/commit/bf95f05a42c381fd135cfd09ca63d4c77968f250)
- clone latest website documentation [`c1f8340`](https://github.com/ImageMagick/ImageMagick6/commit/c1f83406e44af849c3e054b8d7383c71d6e26bea)
- conditional compile new operator [`579a80e`](https://github.com/ImageMagick/ImageMagick6/commit/579a80e2ec9afd6a6ab9b9b3d8ecb94bec6b522b)
- configure urw type1 fonts [`a539df2`](https://github.com/ImageMagick/ImageMagick6/commit/a539df2526888631072aea299ec50157c74d049d)
- list font metrics [`461ae22`](https://github.com/ImageMagick/ImageMagick6/commit/461ae2232b5eb64c34888e2c27af6c8df42bd44b)
- search type1 folder for type1 fonts [`188dff1`](https://github.com/ImageMagick/ImageMagick6/commit/188dff19c5955ecd12bbe6dd183a36b186d7a00b)
- Removed all MAGICKCORE_HAVE_TIFF checks because we no longer define them. [`ba7429d`](https://github.com/ImageMagick/ImageMagick6/commit/ba7429d384dcdfa10dcafd1bac7dfd83bce2630b)
- Removed __BORLANDC__ checks. [`eef9934`](https://github.com/ImageMagick/ImageMagick6/commit/eef9934798d23635e34312d71170b63a67c1bab4)
- eliminate compiler warning [`8a2b8e2`](https://github.com/ImageMagick/ImageMagick6/commit/8a2b8e2d771071e82cc67db18cf313b744ab0229)
- Don't write the null terminator in pdf values. [`c6fc6d1`](https://github.com/ImageMagick/ImageMagick6/commit/c6fc6d17c800be680c2cc81e3c00de993caafcff)
- exit on error exception [`fab76f4`](https://github.com/ImageMagick/ImageMagick6/commit/fab76f4ca665d1bf2e8cacc0676327365cc95c6f)
- Removed font searches that were added for testing. [`353ddbc`](https://github.com/ImageMagick/ImageMagick6/commit/353ddbc5dcfb2f288c9a27f643600c4edc34f483)
- Adding missing typecast. [`5bfcaf9`](https://github.com/ImageMagick/ImageMagick6/commit/5bfcaf91a5455a7c90ae620399e3d94575b4ab29)
- adjust scanline pad (https://github.com/ImageMagick/ImageMagick6/issues/333) [`49d5131`](https://github.com/ImageMagick/ImageMagick6/commit/49d5131230821fa4905038be8ac58f1958651557)
- Revert patch until we find a proper solution. [`1a68678`](https://github.com/ImageMagick/ImageMagick6/commit/1a686787077f4b548435cff1b7a22fd769226243)
- release [`a917422`](https://github.com/ImageMagick/ImageMagick6/commit/a91742270c245afe145e73ad79040ed464088e7a)

## [6.9.13-17](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-16...6.9.13-17) - 2024-10-05

### Merged

- Add missing Threshold command to command array of Region of Interest mode [`#339`](https://github.com/ImageMagick/ImageMagick6/pull/339)

### Commits

- beta release [`068d8ce`](https://github.com/ImageMagick/ImageMagick6/commit/068d8ce2a3f331733333bd8e5fc0761c2fc06da8)
- revert INSTALL_BASE PerlMagick patch [`1761270`](https://github.com/ImageMagick/ImageMagick6/commit/176127050e68436fb35be696c8b14fe0efd364e9)
- Also treat the group and element being zero as the end of data in a dicom file. [`0c69754`](https://github.com/ImageMagick/ImageMagick6/commit/0c69754b72972939cbdb2da4fada86223c5e7db0)
- LIBRARY_PATH is reserved, use LIBRARY_ABSOLUTE_PATH instead [`bf69fec`](https://github.com/ImageMagick/ImageMagick6/commit/bf69fecad0e8dec6952ba6222c707c672cea94f0)
- to do: write pixel data in YCBCR subsampled format [`cccfebb`](https://github.com/ImageMagick/ImageMagick6/commit/cccfebb3ec43ea38ad6b9a0594735e9d3c7ae890)
- update to the latest web pages [`27250f4`](https://github.com/ImageMagick/ImageMagick6/commit/27250f4372e854e78dec0bdded6e160d6bfbef3c)
- improve URW font search [`7875b24`](https://github.com/ImageMagick/ImageMagick6/commit/7875b24535af21a309d2ae82f819ad196abebcfc)
- check Ubuntu URW font path [`06a2806`](https://github.com/ImageMagick/ImageMagick6/commit/06a280623ea37d1a845a71d7616de7060d5d987c)
- update path to Dejavu fonts [`404518f`](https://github.com/ImageMagick/ImageMagick6/commit/404518f6c107ff30cdad85834017172fb6691645)
- we prefer URW OTF fonts [`113d3e4`](https://github.com/ImageMagick/ImageMagick6/commit/113d3e4ff9cdac6705936bd111b9907e76683e0a)
- Make sure we read the last xmp profile inside the pdf file (#340). [`392fb4e`](https://github.com/ImageMagick/ImageMagick6/commit/392fb4e4bc3530c1260fa847d63dd9a7ddc9a35e)
- check for columns overflow [`3e75a77`](https://github.com/ImageMagick/ImageMagick6/commit/3e75a77c2e8e4fd9925b865bbe19aebd07148e1f)
- Patch to fix reading thumbnail from exif profile. [`e71b4b8`](https://github.com/ImageMagick/ImageMagick6/commit/e71b4b8dc23a4ac91f72061cefff8c9df887d371)
- release [`f20b572`](https://github.com/ImageMagick/ImageMagick6/commit/f20b5721ce14bb95b46b01b4f4f14258962ebd36)

## [6.9.13-16](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-15...6.9.13-16) - 2024-09-01

### Commits

- properly set image byte order [`4b6bc43`](https://github.com/ImageMagick/ImageMagick6/commit/4b6bc43e0ce0a953a0885bf35fc5488883d9c667)
- set max colormap size for remap [`b7dde52`](https://github.com/ImageMagick/ImageMagick6/commit/b7dde52364fabdfa03ed62fc7598ee215ac89595)
- beta release [`4b39d1a`](https://github.com/ImageMagick/ImageMagick6/commit/4b39d1ab140784fdeb01d38eaff71664260f44dc)
- refactor profile loop [`9594abd`](https://github.com/ImageMagick/ImageMagick6/commit/9594abd298645b450098d5a094a58833d4593cfc)
- support clipboard delegate [`d7cd68a`](https://github.com/ImageMagick/ImageMagick6/commit/d7cd68a1bf3b557e471076ebb52e0df266a4a1dd)
- improved rounding [`a34d4a4`](https://github.com/ImageMagick/ImageMagick6/commit/a34d4a42abd2e776a48cc173187503c8a7a85eb9)
- don't allow negative scenes [`c763ff0`](https://github.com/ImageMagick/ImageMagick6/commit/c763ff0e39cb16c407f7da6d56a1ec5c15af1fec)
- eliminate compiler warnings [`8b003df`](https://github.com/ImageMagick/ImageMagick6/commit/8b003df4859a816fad2344252bc672171b9b837e)
- release [`d2fdaa6`](https://github.com/ImageMagick/ImageMagick6/commit/d2fdaa61f1acf130a58381ffa09171b514db69ad)

## [6.9.13-15](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-14...6.9.13-15) - 2024-08-24

### Merged

- Bump azure/trusted-signing-action from 0.3.20 to 0.4.0 [`#334`](https://github.com/ImageMagick/ImageMagick6/pull/334)

### Commits

- beta release [`6557505`](https://github.com/ImageMagick/ImageMagick6/commit/655750564a7451bf0d036c598497b996c8ada242)
- read/write in chunks [`16bf20f`](https://github.com/ImageMagick/ImageMagick6/commit/16bf20fad4faa9182d633d1833756c38c72e6ff4)
- optimize fwrite() arguments [`16f9632`](https://github.com/ImageMagick/ImageMagick6/commit/16f9632df6593b29d55409ef4fadc89a2deed049)
- Renamed Output folder to Artifacts. [`22fa358`](https://github.com/ImageMagick/ImageMagick6/commit/22fa358db0b750e863b13f418460fadc24e27a1a)
- cancel interactive window selection with right button press [`39f08e4`](https://github.com/ImageMagick/ImageMagick6/commit/39f08e42a1889c0a6f9cf1ae2430158efa2137d1)
- Make images mandatory. [`6e8cf41`](https://github.com/ImageMagick/ImageMagick6/commit/6e8cf412faf4af43683c7a5537eec21b8daf715f)
- allow SeekBlob() to set an offset beyond the end of the blob [`677695f`](https://github.com/ImageMagick/ImageMagick6/commit/677695f7b73833139a92203ac18f59645870b268)
- be less forgiving for invalid image indexes [`93b0872`](https://github.com/ImageMagick/ImageMagick6/commit/93b08726b47032caa09a44b83641e2790d5498d3)
- Fixed problem with empty macros. [`09994d9`](https://github.com/ImageMagick/ImageMagick6/commit/09994d98d20b3617a7cc39fe25285086fd1f2d33)
- Removed duplicate statement. [`5187fad`](https://github.com/ImageMagick/ImageMagick6/commit/5187fade4e36ff6cb12b7edc718d319a0883fa0a)
- Corrected gamma multiplication to resolve the issue reported in #335. [`a016cb7`](https://github.com/ImageMagick/ImageMagick6/commit/a016cb7bafb5a813db278f5a9c2f43b666c6a4f4)
- Fixed build. [`aa27bf0`](https://github.com/ImageMagick/ImageMagick6/commit/aa27bf048e6b109f6babd51851f8bcc72b1685b6)
- minimum TIFF delegate library is version 4 [`d0b6b48`](https://github.com/ImageMagick/ImageMagick6/commit/d0b6b4815e0c2ac77ea6e5dc14f67f425c0cfc47)
- suppress fx: exception [`61415c8`](https://github.com/ImageMagick/ImageMagick6/commit/61415c824139da55d7f369fc1402112fa58ecbea)
- release [`86d55c7`](https://github.com/ImageMagick/ImageMagick6/commit/86d55c7a4743fc68ebb8e6aa5872a98678fe7bc9)

## [6.9.13-14](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-13...6.9.13-14) - 2024-07-27

### Commits

- beta release [`2ebf5b1`](https://github.com/ImageMagick/ImageMagick6/commit/2ebf5b1dd82467435f03c08504522c6078feaeac)
- only request a unique file name when system:shred is not set [`97937f1`](https://github.com/ImageMagick/ImageMagick6/commit/97937f1ac979dd7e9e689080886ab7b4ba40f795)
- correct link [`a3d48b0`](https://github.com/ImageMagick/ImageMagick6/commit/a3d48b0a4968646fb3549a10c28ff357447615d4)
- The -format option is hybrid operator and info operator [`ddfb260`](https://github.com/ImageMagick/ImageMagick6/commit/ddfb2600206ddd33b5f00badbdf7d92c7c819d1e)
- cosmetic [`a9297a8`](https://github.com/ImageMagick/ImageMagick6/commit/a9297a8db1207f11234b87ffc6085d538662d4cf)
- bounds check [`5bbdfe2`](https://github.com/ImageMagick/ImageMagick6/commit/5bbdfe241145b537e4ff83761e2ecdcd2798fc6a)
- set image orientation on write [`b842e3a`](https://github.com/ImageMagick/ImageMagick6/commit/b842e3ae5c4727c1a8185a488785401f1206b68e)
- always "ping" for -format option [`4e47a94`](https://github.com/ImageMagick/ImageMagick6/commit/4e47a944e673db9ff03551ec0abd3379dc672d00)
- Ignore the fact that the profile could not be added to the image. [`3bf3744`](https://github.com/ImageMagick/ImageMagick6/commit/3bf37444caa6ae56e561341e28aa7a2b0079f732)
- Also allow tiff:assume-alpha when there is more than one meta channel. [`12b6f52`](https://github.com/ImageMagick/ImageMagick6/commit/12b6f52ff50c2d05113ba52661b921f407258d91)
- interpret EMF documents under Linux [`5e1f86a`](https://github.com/ImageMagick/ImageMagick6/commit/5e1f86a1527977edf3c9e0bdf97724466603eec4)
- include WMF delegate [`5239051`](https://github.com/ImageMagick/ImageMagick6/commit/5239051059721d271052a88715a1accecc9c3e62)
- release [`1a0ad7d`](https://github.com/ImageMagick/ImageMagick6/commit/1a0ad7d13aa1eda25fbf6dd87f13ae514036a782)

## [6.9.13-13](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-12...6.9.13-13) - 2024-07-14

### Merged

- Fixed typo in README.md [`#328`](https://github.com/ImageMagick/ImageMagick6/pull/328)

### Commits

- beta release [`3a5f770`](https://github.com/ImageMagick/ImageMagick6/commit/3a5f770778f01cb6546de71daa0ff79a3de745c3)
- -outdir deprecated [`3b1c399`](https://github.com/ImageMagick/ImageMagick6/commit/3b1c399c60cbd896f9e08544eeddcdccd30b582a)
- exit early when the symlink can not be created when invoking the SVG decode delegate [`27bfec9`](https://github.com/ImageMagick/ImageMagick6/commit/27bfec9abe4d040612595605cb66f9c7d8238284)
- Changes due to upgrade of libheif. [`87762c2`](https://github.com/ImageMagick/ImageMagick6/commit/87762c287b4e76c85dce6e06cf9579e538e9e0ff)
- eliminate compiler warning [`6469cdf`](https://github.com/ImageMagick/ImageMagick6/commit/6469cdf78a1fa554bb3d51e2a54013faca733136)
- changed defines to use method instead of a define [`7da103e`](https://github.com/ImageMagick/ImageMagick6/commit/7da103ed3dd81f1ab9720befc67407bbfc5cbfed)
- smooth the rendering of an ellipse (https://github.com/ImageMagick/ImageMagick/issues/7465) [`aae4ed7`](https://github.com/ImageMagick/ImageMagick6/commit/aae4ed7b22654f6b73708ad58509f2f1c96194fd)
- release [`7c236a2`](https://github.com/ImageMagick/ImageMagick6/commit/7c236a2b2f6395442b1268e4ac7101c083ff51eb)

## [6.9.13-12](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-11...6.9.13-12) - 2024-06-23

### Merged

- Bump azure/trusted-signing-action from 0.3.19 to 0.3.20 [`#325`](https://github.com/ImageMagick/ImageMagick6/pull/325)
- Bump azure/trusted-signing-action from 0.3.18 to 0.3.19 [`#324`](https://github.com/ImageMagick/ImageMagick6/pull/324)

### Commits

- beta release [`5447874`](https://github.com/ImageMagick/ImageMagick6/commit/5447874c46959a15399d2fc657fd6a0b6d734027)
- cosmetic [`9c4f8b4`](https://github.com/ImageMagick/ImageMagick6/commit/9c4f8b4c5d85162600f2751ec8cce3a387f59376)
- The solution name of Windows now contains the name of the platform. [`7ec9b7c`](https://github.com/ImageMagick/ImageMagick6/commit/7ec9b7c97c2ff3b1a966349f00b32aad35dfcde5)
- Correct overwriting read_info-&gt;filename to make sure we don't leave temporary files behind. [`b80fc13`](https://github.com/ImageMagick/ImageMagick6/commit/b80fc138808fafd238de9bc8c78b2ff00c34385a)
- No longer pass the commit when cloning the repositories in the Windows build. [`545d71c`](https://github.com/ImageMagick/ImageMagick6/commit/545d71cea4a3fd5d1a9b1610232c7e6d9ed2a22a)
- Corrected setting the offset for the seek operation to fix issue when reading xbm files with information between the width/height define and data. [`38b0c24`](https://github.com/ImageMagick/ImageMagick6/commit/38b0c2427e2e98c34ed36b9e5548fb35708dbc34)
- fix boundary condition when resampling pixel color (https://github.com/ImageMagick/ImageMagick/issues/7415) [`31de111`](https://github.com/ImageMagick/ImageMagick6/commit/31de111060967fa95ba062fe5e31b2b53709af3f)
- only enable the alpha channel when the compression is BI_BITFIELDS or BI_ALPHABITFIELDS [`19329fb`](https://github.com/ImageMagick/ImageMagick6/commit/19329fb56278e6f4221c7214fa5d56bdf95fce4c)
- Report error when the input file does not contain enough data. [`d2ed967`](https://github.com/ImageMagick/ImageMagick6/commit/d2ed96792f88f57279c31b539fba296e7e3269b4)
- restore sparse pixel reading [`510d898`](https://github.com/ImageMagick/ImageMagick6/commit/510d8980b3c6287d8962a65fb2ca189d210bc108)
- release [`c35a0b7`](https://github.com/ImageMagick/ImageMagick6/commit/c35a0b705fa3a4fea4a6a7a476b9ef1553d3ce10)

## [6.9.13-11](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-10...6.9.13-11) - 2024-05-25

### Commits

- beta release [`e7e4c01`](https://github.com/ImageMagick/ImageMagick6/commit/e7e4c011e6166113c3af7423c922286fc974261d)
- Set the parameters to NAN inside GetImageChannelMean when GetImageChannelStatistics returns null. [`2605fc7`](https://github.com/ImageMagick/ImageMagick6/commit/2605fc79bbc0759a528e643c70c5a7fa79b978c6)
- avoid text truncation for captions (https://github.com/ImageMagick/ImageMagick/issues/7304) [`78139cf`](https://github.com/ImageMagick/ImageMagick6/commit/78139cfd61e64f8300126c2bedac40e0d396ce04)
- return artifacts, not properties (https://github.com/ImageMagick/ImageMagick/issues/7309) [`e7ead21`](https://github.com/ImageMagick/ImageMagick6/commit/e7ead215434b8b2dbea20592c039ef02cdd176da)
- ensure effect with opacity in draw operator [`7a6485b`](https://github.com/ImageMagick/ImageMagick6/commit/7a6485bd1f65974cb9322ee4aca3fa19dc20130d)
- eliminate compiler error [`d04f037`](https://github.com/ImageMagick/ImageMagick6/commit/d04f037218200c29d468e4bebf9544a3f4027adf)
- eliminate compiler errors [`84fb765`](https://github.com/ImageMagick/ImageMagick6/commit/84fb7652538f10b892eb65c26bac6983ff55578a)
- add utime header [`6816242`](https://github.com/ImageMagick/ImageMagick6/commit/68162429b47c9b217bd64f9250fb38f64b050ede)
- correct spelling (https://github.com/ImageMagick/Website/discussions/100) [`aafb1db`](https://github.com/ImageMagick/ImageMagick6/commit/aafb1db6992f727e64897a77bba604653886002a)
- alpha channel if alpha mask or 32-bit uncompressed [`11587ef`](https://github.com/ImageMagick/ImageMagick6/commit/11587ef70dad6a34a200eccbbda29d39cf30f5df)
- Switch to federated credential with Trusted Signing. [`368f39f`](https://github.com/ImageMagick/ImageMagick6/commit/368f39fb7d1c1aa42c3c35b4645b5ff7b8fbbb09)
- Corrected name of the action. [`2f24a28`](https://github.com/ImageMagick/ImageMagick6/commit/2f24a287c2a67bda6f6a82813e7ed7ba25a639e8)
- Skip Azure CLI login in pull requests. [`6ca317c`](https://github.com/ImageMagick/ImageMagick6/commit/6ca317c24dd752240c9f14953744ded9420f67d4)
- Removed bits_per_pixel from IconInfo. [`0020409`](https://github.com/ImageMagick/ImageMagick6/commit/002040905a3a12c2ab91e93c9579ba9961cbe4e8)
- Removed planes from IconInfo. [`5e53f0f`](https://github.com/ImageMagick/ImageMagick6/commit/5e53f0fc6db36a90f68c2de08ca55076ceae20d3)
- Removed size from IconInfo. [`1a94c97`](https://github.com/ImageMagick/ImageMagick6/commit/1a94c97efbbcd7ef37f0ae2c8c4a7d9b112ecc3f)
- Removed number_colors from IconInfo. [`2f8110c`](https://github.com/ImageMagick/ImageMagick6/commit/2f8110c3b4ba83ec0b297432907b7016b13150bc)
- Removed colors_important from IconInfo. [`e8a6d3f`](https://github.com/ImageMagick/ImageMagick6/commit/e8a6d3f93bb66fd6d0441cf6af7fc30f70daa823)
- Removed width and height from IconInfo. [`b7cf7d0`](https://github.com/ImageMagick/ImageMagick6/commit/b7cf7d0474fa96a432600912bf9cf504d9094d30)
- Removed x_pixels and y_pixels from IconInfo. [`ed843f9`](https://github.com/ImageMagick/ImageMagick6/commit/ed843f98fa057bc937540d1e64cc06de1eb90084)
- Removed image_size from IconInfo. [`7df3950`](https://github.com/ImageMagick/ImageMagick6/commit/7df3950c03e269ffb1df990bb0e6db4031efecda)
- Removed compression from IconInfo. [`1947b4e`](https://github.com/ImageMagick/ImageMagick6/commit/1947b4efa5f4cf5539bf8e082d9061b03cdeb2de)
- Removed IconInfo struct [`0945402`](https://github.com/ImageMagick/ImageMagick6/commit/0945402304e0ac27398fa493f1438f65211f14b8)
- Removed reserved and resource_type from IconFile. [`ed30832`](https://github.com/ImageMagick/ImageMagick6/commit/ed30832a945201ad38bc24ba3dac259fe8fe6c04)
- No longer allocate 1024 icon entries for all images. [`2439753`](https://github.com/ImageMagick/ImageMagick6/commit/24397534f7c5694840bd6b70bf2d16efe7382b5c)
- Moved AutoResizeImage method closer to the write method. [`57eae13`](https://github.com/ImageMagick/ImageMagick6/commit/57eae13b4e473bab9c1cdb8a1a0ee9fb4eccf20c)
- Moved determining the width and height of an icon to a separate method. [`3e19ea7`](https://github.com/ImageMagick/ImageMagick6/commit/3e19ea70e8b6108c8937f2ad6355dc9a99b91103)
- Fixed method that determines the width and height of an icon (https://github.com/ImageMagick/ImageMagick/issues/7341) [`a0fa6b3`](https://github.com/ImageMagick/ImageMagick6/commit/a0fa6b38bf8893637341d0b0e9bb20fe3219683e)
- Added missing typecast. [`f4415f8`](https://github.com/ImageMagick/ImageMagick6/commit/f4415f8672dacdb543172043e4055e0ba5a5a5ea)
- Removed unused variables. [`f8b0247`](https://github.com/ImageMagick/ImageMagick6/commit/f8b02477f97323927e1a0e19003540c0f44a804c)
- release [`b9bdd02`](https://github.com/ImageMagick/ImageMagick6/commit/b9bdd0299b76b7e74577b875db3d006fdd68d2d4)

## [6.9.13-10](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-9...6.9.13-10) - 2024-05-05

### Commits

- beta release [`8f6186e`](https://github.com/ImageMagick/ImageMagick6/commit/8f6186e4e4df5a0c18b2f64ade6cdd4f44113300)
- use &gt;= instead to work around precision limitations of a double. [`3252d47`](https://github.com/ImageMagick/ImageMagick6/commit/3252d4771ff1142888ba83c439588969fcea98e4)
- forgot to cast double to unsigned int [`be15ac9`](https://github.com/ImageMagick/ImageMagick6/commit/be15ac962dea19536be1009d157639030fc42be9)
- protect backslash write writing properties to MIFF (https://github.com/ImageMagick/ImageMagick/issues/7270) [`7a77955`](https://github.com/ImageMagick/ImageMagick6/commit/7a779557f28497c9e53322674ca5bdf85681bc8e)
- Added version checks for itxt_length in the png coder. [`4d6b920`](https://github.com/ImageMagick/ImageMagick6/commit/4d6b920cfea41467a1179e8a53a66b3d6f8438dc)
- Switch to macos-13. [`4c8223d`](https://github.com/ImageMagick/ImageMagick6/commit/4c8223d62f3d8908dadfab606540cc260f17cdd9)
- Also check the limits for the width and height of the reference grid. [`ea5f7d1`](https://github.com/ImageMagick/ImageMagick6/commit/ea5f7d139143da5fd09a057890493d90cce2dee6)
- respect gradient bounding box [`4ebd314`](https://github.com/ImageMagick/ImageMagick6/commit/4ebd3147dac35df834557ab49c621b6d18492812)
- eliminate compiler warnings [`4b09bdd`](https://github.com/ImageMagick/ImageMagick6/commit/4b09bddeabb0f762506ff9ee7e30b8bb1b58d1fe)
- restore ImageMagick RPM build [`e24db93`](https://github.com/ImageMagick/ImageMagick6/commit/e24db9329203eafea54c872188909a4a37d60dca)
- revert [`147fbb4`](https://github.com/ImageMagick/ImageMagick6/commit/147fbb4962a1f6ae5a8736e4db8b5a1c42b56b54)
- restore PerlMagick build [`599df37`](https://github.com/ImageMagick/ImageMagick6/commit/599df37ba89ba6393b9e5b5cf6de919a1b61bd0e)
- release [`fecc7d0`](https://github.com/ImageMagick/ImageMagick6/commit/fecc7d0f0c2b13878173a9cb31a6677133b4742c)

## [6.9.13-9](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-8...6.9.13-9) - 2024-04-21

### Commits

- beta release [`f27bd22`](https://github.com/ImageMagick/ImageMagick6/commit/f27bd22abe14a6782def42f6521aa7cd96cfcd89)
- set perl install base to that of ImageMagick's [`ae55feb`](https://github.com/ImageMagick/ImageMagick6/commit/ae55feba3f47534a999fdc0c37e0ec0fb34231f1)
- Corrected check for warning when png:compression-filter is invalid. [`b186009`](https://github.com/ImageMagick/ImageMagick6/commit/b186009c750a64541bf0d37d36c229a236f72e0a)
- Code cleanup. [`5603953`](https://github.com/ImageMagick/ImageMagick6/commit/5603953779730ba283e6a9b50adfe65d7ec65817)
- Call heif_context_set_maximum_image_size_limit to limit high dimensions earlier. [`c6824aa`](https://github.com/ImageMagick/ImageMagick6/commit/c6824aa8ddba9c89d393ddc159d93209e6c96e7e)
- improved range checking (https://github.com/ImageMagick/ImageMagick/issues/6341) [`75ebd99`](https://github.com/ImageMagick/ImageMagick6/commit/75ebd9975f6ba8106ec15a6b3e6ba95f4c14e117)
- check for value &lt; 0, ceil() not required (https://github.com/ImageMagick/ImageMagick/issues/6341) [`b72508c`](https://github.com/ImageMagick/ImageMagick6/commit/b72508c8fce196cd031856574c202490be830649)
- fix undefined behaviors when casting double to size_t (https://github.com/ImageMagick/ImageMagick/issues/6341) [`8878996`](https://github.com/ImageMagick/ImageMagick6/commit/88789966667b748f14a904f8c9122274810e8a3e)
- use a different path for positive and negative values [`bc5ac19`](https://github.com/ImageMagick/ImageMagick6/commit/bc5ac19bd93895e5c6158aad0d8e49a0c50b0ebb)
- release [`e637df3`](https://github.com/ImageMagick/ImageMagick6/commit/e637df3251e117bff4aa6044301f725ab2fd5625)

## [6.9.13-8](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-7...6.9.13-8) - 2024-04-07

### Merged

- Bump azure/azure-code-signing-action from 0.3.0 to 0.3.1 [`#318`](https://github.com/ImageMagick/ImageMagick6/pull/318)
- Bump actions/checkout from 3 to 4 [`#268`](https://github.com/ImageMagick/ImageMagick6/pull/268)
- delete stray incorrect Unicode characters [`#312`](https://github.com/ImageMagick/ImageMagick6/pull/312)

### Fixed

- Use (PixelPacket *)NULL instead to resolve #319. [`#319`](https://github.com/ImageMagick/ImageMagick6/issues/319)

### Commits

- beta release [`6a29d86`](https://github.com/ImageMagick/ImageMagick6/commit/6a29d86ed26161ce4c9c6b97d94c48778b02fcf0)
- just a template for now [`f89b135`](https://github.com/ImageMagick/ImageMagick6/commit/f89b13550d92571e15171ff78dbdbfc0fd391ec0)
- documentation update [`fd1fb5c`](https://github.com/ImageMagick/ImageMagick6/commit/fd1fb5c13accbb48f9994a398079c0ee40904a71)
- ... [`14e4ec3`](https://github.com/ImageMagick/ImageMagick6/commit/14e4ec31cb149ce290f494495656beb2f2b4c8b9)
- latest documentation [`4eb3fc8`](https://github.com/ImageMagick/ImageMagick6/commit/4eb3fc864527b36ebbaa3c2e6dc65f8c21852a79)
- eliminate rare memory leak [`3fb6732`](https://github.com/ImageMagick/ImageMagick6/commit/3fb6732268ba0ef6a067ed1613d807f08784dec6)
- correct null reference [`cd6e105`](https://github.com/ImageMagick/ImageMagick6/commit/cd6e105068abbc5fa2dfd7d8d6284a8212385d35)
- Removed unicode characters that were added by accident. [`3055105`](https://github.com/ImageMagick/ImageMagick6/commit/3055105cd4605a15104c0935d9b04760281e3ac9)
- latest autoconf update [`c59d29a`](https://github.com/ImageMagick/ImageMagick6/commit/c59d29a5a6cab8940f7ac07268ec3987a7e70f71)
- respect gradient:bounding-box define (https://github.com/ImageMagick/ImageMagick/issues/7143) [`3328513`](https://github.com/ImageMagick/ImageMagick6/commit/3328513da698edaf93cbcd7e3b2c020d2441fa2a)
- threading issue with identifying grayscale (https://github.com/ImageMagick/ImageMagick/issues/7152) [`e4537ca`](https://github.com/ImageMagick/ImageMagick6/commit/e4537ca8c54df9a5d4a33feba5a071855ac767b6)
- transient off-by-one [`907641b`](https://github.com/ImageMagick/ImageMagick6/commit/907641b7ba0b15d91fe0693548d3ada57c9388be)
- update [`61878c7`](https://github.com/ImageMagick/ImageMagick6/commit/61878c771a40c1d7311d2048d8728a6b7f526447)
- update [`e454822`](https://github.com/ImageMagick/ImageMagick6/commit/e4548225d384228dc5306ea6975105c49250e57f)
- respect TIFF orientation tag (https://github.com/ImageMagick/ImageMagick/issues/7147) [`e4c6ce0`](https://github.com/ImageMagick/ImageMagick6/commit/e4c6ce012f564c2c98bfc05edcaf7d384156df4a)
- revert [`a1de90f`](https://github.com/ImageMagick/ImageMagick6/commit/a1de90f73136b01a74fe6b888872200485de2ef6)
- possible temporary pixel cache leak if resources exhausted (https://github.com/ImageMagick/ImageMagick/discussions/7167) [`8898a2b`](https://github.com/ImageMagick/ImageMagick6/commit/8898a2bb8ea452f6e8f245b4e95073ee24f3d7c9)
- install perl module into user-specified prefix [`f665638`](https://github.com/ImageMagick/ImageMagick6/commit/f665638007d1f8627677a2c60ceda971c1d6cbb4)
- do not round off density (https://github.com/ImageMagick/ImageMagick/issues/7203) [`235d2a0`](https://github.com/ImageMagick/ImageMagick6/commit/235d2a047201a75b670f0f6c1d53632a5ea491e6)
- Moved include of OpenCL header files to opencl-private.h [`a966f95`](https://github.com/ImageMagick/ImageMagick6/commit/a966f95f57a95b40e37fed58b669b39ccc6cebd0)
- Removed OpenCL includes. [`78ea689`](https://github.com/ImageMagick/ImageMagick6/commit/78ea6895b38f001f105ac166229aaf7f9a324e77)
- Silence warnings that are raised when using a C++ compiler. [`fd0d176`](https://github.com/ImageMagick/ImageMagick6/commit/fd0d176c6d7186da79291782e8f1e859dddb7496)
- Moved include to the correct file. [`5c71067`](https://github.com/ImageMagick/ImageMagick6/commit/5c7106702358da3aaa70ac843a95e3d37efc2467)
- Switch from the ImageMagick-Windows6 repository to ImageMagick-Windows repository in the main build. [`f32a2c2`](https://github.com/ImageMagick/ImageMagick6/commit/f32a2c2e059aada8fe6aa19ca36731c324a31f0b)
- Switch from the ImageMagick-Windows6 repository to ImageMagick-Windows repository in the daily build. [`bd6974f`](https://github.com/ImageMagick/ImageMagick6/commit/bd6974f790add0d7bbfa01164f5f65942d700035)
- Also run daily build when the file is changed. [`decf5d1`](https://github.com/ImageMagick/ImageMagick6/commit/decf5d112fa6ee40a195d3f1b9bb86c733e22103)
- Corrected path. [`fc6635c`](https://github.com/ImageMagick/ImageMagick6/commit/fc6635ce50282f37c5a2caf9557c2b3139b62b9b)
- Switch from the ImageMagick-Windows6 repository to ImageMagick-Windows repository in the release build. [`9b181d1`](https://github.com/ImageMagick/ImageMagick6/commit/9b181d173bce19b2ce694d2301facbf2b3500847)
- No longer redirect the output with inkscape because this causes issues on Windows. [`08178d7`](https://github.com/ImageMagick/ImageMagick6/commit/08178d7e2dbdd4069b1b261c454afd09e37cdd4b)
- cosmetic [`03219a9`](https://github.com/ImageMagick/ImageMagick6/commit/03219a97d0046856816610e5b6de9f35a0486d8c)
- release [`7013613`](https://github.com/ImageMagick/ImageMagick6/commit/70136130e2dbe02440a0570fb6ce8115af94f6cc)
- release [`c4c16c1`](https://github.com/ImageMagick/ImageMagick6/commit/c4c16c186964f9ff1bd701cb447f4475b6d6f555)
- Renamed workflow. [`0cad051`](https://github.com/ImageMagick/ImageMagick6/commit/0cad051c524783ff984a4d5fcc9b1990ae529eaa)
- Corrected paths. [`72a0952`](https://github.com/ImageMagick/ImageMagick6/commit/72a0952a48b0d4dec569b11033957ed55fff6ec3)
- Corrected clone of the repositories. [`e8b4e09`](https://github.com/ImageMagick/ImageMagick6/commit/e8b4e096ab31dc9123b7c25494682471608a480b)
- Updated path. [`48bb363`](https://github.com/ImageMagick/ImageMagick6/commit/48bb363219f4af53371b917d992053b362d2d42b)
- Renamed artifact. [`8c5f6a7`](https://github.com/ImageMagick/ImageMagick6/commit/8c5f6a7c5c8efd392390d54ea0c46c3501ee2847)
- release (updated) [`5eb340a`](https://github.com/ImageMagick/ImageMagick6/commit/5eb340a1d14477429b756d039147d8a19ebe6d6b)
- release (updated) [`99df1df`](https://github.com/ImageMagick/ImageMagick6/commit/99df1df3bc25843169032f672b737ad56b209715)

## [6.9.13-7](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-6...6.9.13-7) - 2024-02-25

### Commits

- beta release [`f72e54c`](https://github.com/ImageMagick/ImageMagick6/commit/f72e54c3e9793c03d774cfdb8258913c7f18594f)
- Minor code cleanup. [`dd26309`](https://github.com/ImageMagick/ImageMagick6/commit/dd2630941258557ec3c151345b01a9fc1939f0a3)
- incorrect YCbCr detection [`be65f47`](https://github.com/ImageMagick/ImageMagick6/commit/be65f4717064df6426a51088e2c11ee9677d1c8a)
- Append signature when possible. [`2606a5a`](https://github.com/ImageMagick/ImageMagick6/commit/2606a5a117647f58d5cbfe2270d7dd8b0a6ceaf4)
- leverage darktable delegate if libraw is not available [`08e213c`](https://github.com/ImageMagick/ImageMagick6/commit/08e213c65922ea07f00de1ad912b3aae073026be)
- locate darktable [`90e3324`](https://github.com/ImageMagick/ImageMagick6/commit/90e332456eab526de7f0cbd4e1fb47d8f080dbdb)
- capture stdout [`31bc888`](https://github.com/ImageMagick/ImageMagick6/commit/31bc888d7fef1167e8175e9fbe9a03092d84b26a)
- free image info struct [`fd4d262`](https://github.com/ImageMagick/ImageMagick6/commit/fd4d26294b38884e8cf43d733bc54aad8125d132)
- coalesce images on webp write [`f35cd13`](https://github.com/ImageMagick/ImageMagick6/commit/f35cd139008cab363f4367ddb48c5973d7e45905)
- adjust browser spacing between buttons [`3da057d`](https://github.com/ImageMagick/ImageMagick6/commit/3da057d31756970cb50b1567922e9caf94d36d84)
- Only write density values higher than zero in a jpeg file. [`89728c0`](https://github.com/ImageMagick/ImageMagick6/commit/89728c0e0c9b79fea9a3f4d81ec7f18b28b0850b)
- use radians macro [`daf23ec`](https://github.com/ImageMagick/ImageMagick6/commit/daf23ecd904d42b0f9f2daefb9c92aa07db2a966)
- more work on LCH colorspace [`9ea3631`](https://github.com/ImageMagick/ImageMagick6/commit/9ea363169c61a28468e033a07e78ffa904d8d0c7)
- eliminate compiler exception [`39a86bc`](https://github.com/ImageMagick/ImageMagick6/commit/39a86bcd019abc56b0a7bbe63346187a77abd4b4)
- final corrections to LCH colorspace formula [`0566cb2`](https://github.com/ImageMagick/ImageMagick6/commit/0566cb2388a0455b576bba6312b28b195c019573)
- Removed NTGetLastError from the private header file because it is not exported. [`cb44173`](https://github.com/ImageMagick/ImageMagick6/commit/cb44173dd8cf6eac0f5eb2bbe96daae7a9bde096)
- Return a different error code when the file could not be found on Windows to have the same behavior as on other platforms. [`94123d7`](https://github.com/ImageMagick/ImageMagick6/commit/94123d7c032ebae0708a51d9dd01f6ed7b1b8b38)
- silence warnings [`4af89ea`](https://github.com/ImageMagick/ImageMagick6/commit/4af89eaf9f3e35d7ff9269297d48e876a36510c6)
- release [`f310f94`](https://github.com/ImageMagick/ImageMagick6/commit/f310f943512078ea4f44604a079a95552662d61e)
- release [`eae41b3`](https://github.com/ImageMagick/ImageMagick6/commit/eae41b3fec10c343253be5e9d8d8692529e43911)
- release [`92d144e`](https://github.com/ImageMagick/ImageMagick6/commit/92d144e5641f2eeebd32cf13d318bff657e2aebb)

## [6.9.13-6](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-5...6.9.13-6) - 2024-02-11

### Merged

- Bump azure/azure-code-signing-action from 0.2.26 to 0.3.0 [`#307`](https://github.com/ImageMagick/ImageMagick6/pull/307)
- Bump azure/azure-code-signing-action from 0.2.22 to 0.2.26 [`#306`](https://github.com/ImageMagick/ImageMagick6/pull/306)

### Commits

- beta releas e [`86e1e68`](https://github.com/ImageMagick/ImageMagick6/commit/86e1e68c215caa39dfceb51a6886ce0ea40c94ef)
- updated link [`2ba6386`](https://github.com/ImageMagick/ImageMagick6/commit/2ba6386b5d0f7869cdfc3fa56a0130a25ede186f)
- eliminate extraneous EXIF comma [`d6cd1d1`](https://github.com/ImageMagick/ImageMagick6/commit/d6cd1d1812e0e848e5bc83e9b4084a1bb7c7ef60)
- https://github.com/ImageMagick/ImageMagick/pull/7068 [`037165b`](https://github.com/ImageMagick/ImageMagick6/commit/037165b0f2965da2e7da240c031d13b0041dfed5)
- escape { when writing MIFF images (https://github.com/ImageMagick/ImageMagick/issues/7071) [`67188d9`](https://github.com/ImageMagick/ImageMagick6/commit/67188d9545977dad61dd460b9b89c7987473740e)
- protect '{' in MIFF key/value pairs [`05f122a`](https://github.com/ImageMagick/ImageMagick6/commit/05f122a5c6008a3ecdd05f459118fea10f4fa3c7)
- ... [`11be624`](https://github.com/ImageMagick/ImageMagick6/commit/11be624adabb2bd65b8d30c0f36386a2ebfae6a4)
- set visible image artifact [`b7018d8`](https://github.com/ImageMagick/ImageMagick6/commit/b7018d84299f9fc8b94f3f5466d2c1681a53ff40)
- extend buffer to maximum field size [`f4373e6`](https://github.com/ImageMagick/ImageMagick6/commit/f4373e6e23ff784c141fe3da1d32345cdf04bba5)
- enable error diffusion for -posterize (https://github.com/ImageMagick/ImageMagick/issues/7079) [`fe69d65`](https://github.com/ImageMagick/ImageMagick6/commit/fe69d6530188814f29a12a8fc4ee391863bdbd2e)
- refactor posterize macro [`88f8ae2`](https://github.com/ImageMagick/ImageMagick6/commit/88f8ae252ab8b82246a2587435d704ecdc55e281)
- improve posterize algorithm [`ba7afaf`](https://github.com/ImageMagick/ImageMagick6/commit/ba7afaf437456638d072dfd95393e9b1ca75c5a1)
- refactor posterize pixel macro [`018ea17`](https://github.com/ImageMagick/ImageMagick6/commit/018ea17bcb1edc4383141072756fb2f0d9e376dd)
- support setting image registry [`95700b0`](https://github.com/ImageMagick/ImageMagick6/commit/95700b0961efeee0022e607524031e24209ed035)
- check for class recursion [`bc12b9a`](https://github.com/ImageMagick/ImageMagick6/commit/bc12b9ab95c774a4bca15b2c4e20663040d46897)
- Fixed running identify on dds files with a cubemap. [`a0ee79b`](https://github.com/ImageMagick/ImageMagick6/commit/a0ee79b5ae4481d4cd24a329e4d2bae5324168cc)
- Set ttl to time when the image will expire instead of the duration that the image can be used. [`7aceff0`](https://github.com/ImageMagick/ImageMagick6/commit/7aceff025c6dafd97be6e1dba7fd5c361e3278d8)
- improve time-to-live formatting [`92e2747`](https://github.com/ImageMagick/ImageMagick6/commit/92e27473a5fd04b32b6905c23526214cf33cf3a3)
- make version checks human readable [`6348364`](https://github.com/ImageMagick/ImageMagick6/commit/6348364b1cf8255563d14bed2147d8a2078c65e3)
- fix incorrect stroke opacity (https://github.com/ImageMagick/ImageMagick/issues/7097) [`b07d649`](https://github.com/ImageMagick/ImageMagick6/commit/b07d6495436b6f0a02e060f7ac7626ecae216f8c)
- Disable debug block. [`54ac1fb`](https://github.com/ImageMagick/ImageMagick6/commit/54ac1fb1d3ec8cb5f1eeddb959971880c771829b)
- correct pixel offset validation method [`69a02ab`](https://github.com/ImageMagick/ImageMagick6/commit/69a02abbd3e2f9f62aca61ee58c43df3bc752eb2)
- if resampling fails, replace with invalid pixel [`6746dff`](https://github.com/ImageMagick/ImageMagick6/commit/6746dfffed7821c56ac4e0d3e1cfd265f71a58da)
- also allow invalid length where 8 was added to the header size. [`8a4dd76`](https://github.com/ImageMagick/ImageMagick6/commit/8a4dd76890b55bc821fe0a167e89d405fac1d1bd)
- release [`7df93f0`](https://github.com/ImageMagick/ImageMagick6/commit/7df93f051bb9188f4ba00c66bd51ee20ee811abd)
- release [`476beb5`](https://github.com/ImageMagick/ImageMagick6/commit/476beb52a43403737ccf9b92c64d685535f4f106)

## [6.9.13-5](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-4...6.9.13-5) - 2024-01-21

### Merged

- fix PKG_CONFIG_LIBDIR [`#303`](https://github.com/ImageMagick/ImageMagick6/pull/303)

### Commits

- beta release [`bc79cf0`](https://github.com/ImageMagick/ImageMagick6/commit/bc79cf09b1512dcc96d1f8d5a2603ac1c733aff1)
- release [`5ced10c`](https://github.com/ImageMagick/ImageMagick6/commit/5ced10cedee8750c9ecab1ae3d7e3f9c0d020139)

## [6.9.13-4](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-3...6.9.13-4) - 2024-01-07

### Commits

- beta release [`6d2a3fc`](https://github.com/ImageMagick/ImageMagick6/commit/6d2a3fc72829d366155b0ab2684689f74c63390a)
- Improved name of installer artifacts [`212577d`](https://github.com/ImageMagick/ImageMagick6/commit/212577df21dc6dad827a7d1302ae5383a0dd10d3)
- support -alpha remove-opaque option [`4461433`](https://github.com/ImageMagick/ImageMagick6/commit/446143364b539c060d51f7a5ca2562b0616aa552)
- Corrected path to file that contains the version. [`0c26720`](https://github.com/ImageMagick/ImageMagick6/commit/0c2672004c2ad19d686d19aeaafc2130c31e65b0)
- reduce # threads for -alpha option [`e22d816`](https://github.com/ImageMagick/ImageMagick6/commit/e22d816a204c344303b4af8a2f903378272ef838)
- -alpha deactivate-if-opaque disables the alpha channel if and only if its entirely opaque [`1a1b0f9`](https://github.com/ImageMagick/ImageMagick6/commit/1a1b0f9edfecfdf768bcd05f7b1f06061f0db29c)
- -alpha off-if-opaque turns off the alpha channel if its entirely opaque [`83002fb`](https://github.com/ImageMagick/ImageMagick6/commit/83002fbe2b7d8cdde829491ae2ba991e350b1ddc)
- slight optimization [`5db8a00`](https://github.com/ImageMagick/ImageMagick6/commit/5db8a00276c5923f16c578351df12474ffaf0b56)
- fix error: 'libraw_data_t' has no member named 'rawparams' [`55f662f`](https://github.com/ImageMagick/ImageMagick6/commit/55f662f1484e2655e6efecaf04eb2ae70c349207)
- thread tuning [`959549a`](https://github.com/ImageMagick/ImageMagick6/commit/959549ac878299820c3ae808bc32baf3a94b062d)
- thread tuning [`fb0af62`](https://github.com/ImageMagick/ImageMagick6/commit/fb0af62d0f6e211bdb979f2084d589dc2391bc2b)
- optimize HDRI detection [`2babf45`](https://github.com/ImageMagick/ImageMagick6/commit/2babf459209be29f62688165604c3dabf7c23013)
- factor is a const argument [`4929a49`](https://github.com/ImageMagick/ImageMagick6/commit/4929a49bd3d7ab4839a2d0442ebac696126e1c55)
- cast to int [`75aa4f2`](https://github.com/ImageMagick/ImageMagick6/commit/75aa4f272af1350197e7dc99f3489abf81a64065)
- https://github.com/ImageMagick/ImageMagick/issues/7006 [`2410dc3`](https://github.com/ImageMagick/ImageMagick6/commit/2410dc36ee792d01a04f2b3d28ed4944da32b59c)
- improve RSVG exception checking (https://github.com/ImageMagick/ImageMagick/issues/7005) [`e8d247d`](https://github.com/ImageMagick/ImageMagick6/commit/e8d247d26dcca88a684522bf6169932359b6fa2b)
- fix off-by-one issue (https://github.com/ImageMagick/ImageMagick/issues/7004) [`ae10447`](https://github.com/ImageMagick/ImageMagick6/commit/ae104474ca10218b55340056b7bad95f90cc889d)
- fix caption sizing issue (https://github.com/ImageMagick/ImageMagick/issues/7004) [`73c06ad`](https://github.com/ImageMagick/ImageMagick6/commit/73c06ad4b0bc5c305a857d1d1a56c4d09ffbb34e)
- correct off-by one issue [`3f9f55d`](https://github.com/ImageMagick/ImageMagick6/commit/3f9f55d42e0d20be7b333dd77b2bd15d7f85021d)
- https://github.com/ImageMagick/ImageMagick/pull/7008/ [`f6f99ac`](https://github.com/ImageMagick/ImageMagick6/commit/f6f99ac056c5694607074ded30332273489c7bb3)
- correct usage [`5bcb76d`](https://github.com/ImageMagick/ImageMagick6/commit/5bcb76d684e6c5e90c2ce1044333d031fd181a00)
- off-by-one error [`861e5e2`](https://github.com/ImageMagick/ImageMagick6/commit/861e5e21a06c0c54c6b82df458388f4e7c525a13)
- release [`0dc4853`](https://github.com/ImageMagick/ImageMagick6/commit/0dc4853d6a7535b76aeff948a0d006bfbeea4b3b)

## [6.9.13-3](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-2...6.9.13-3) - 2023-12-30

### Merged

- configure.ac: fixup LFS check for autoconf-2.72 [`#300`](https://github.com/ImageMagick/ImageMagick6/pull/300)

### Commits

- beta release [`844f1d7`](https://github.com/ImageMagick/ImageMagick6/commit/844f1d7d7e681fd3830dc4d3c9461b4b00d477b2)
- beta release [`d31d317`](https://github.com/ImageMagick/ImageMagick6/commit/d31d317dc532b42751679811e5ed0f5c2ef37cdb)
- check for version 0.20 instead [`1ad0102`](https://github.com/ImageMagick/ImageMagick6/commit/1ad010298166955db0b583586c5e66ef79af6fce)
- display hidden image [`07d2bf2`](https://github.com/ImageMagick/ImageMagick6/commit/07d2bf2a60e3c71dfeeaaf4bf103128621f8b7d8)
- latest autoconf/automake update [`9169a2f`](https://github.com/ImageMagick/ImageMagick6/commit/9169a2f6736edac3d238d9ed4e0b1114dbad513b)
- identify image time-to-live [`377329e`](https://github.com/ImageMagick/ImageMagick6/commit/377329ea885388e42f0f4e8e6a12106a757fdcf6)
- set errno if time-to-live exceeded [`287ba31`](https://github.com/ImageMagick/ImageMagick6/commit/287ba31f03a98764a3161a599a2169bb53133fec)
- eliminate compiler exception [`9b9eb2c`](https://github.com/ImageMagick/ImageMagick6/commit/9b9eb2c2ff88ede99cfd502b7bed7ac8e24bfe99)
- conditionally set errno to ESTALE [`fc58710`](https://github.com/ImageMagick/ImageMagick6/commit/fc587101b188e7b30df1a11872b17eabf378edba)
- cosmetic [`2dd01aa`](https://github.com/ImageMagick/ImageMagick6/commit/2dd01aa1b913498f12bb974b949c3a66431c2498)
- ignore SyncBlob() status in CloseBlob() (https://github.com/ImageMagick/ImageMagick/issues/6984) [`a1e5ff8`](https://github.com/ImageMagick/ImageMagick6/commit/a1e5ff811aeb935f7adfa4740026c59dac2bb01f)
- repo change [`0d9ba58`](https://github.com/ImageMagick/ImageMagick6/commit/0d9ba588c98552cba9022716c1a72b411683eddb)
- update manifest [`b9f5797`](https://github.com/ImageMagick/ImageMagick6/commit/b9f579720f1493881fcaeec335706ff788bc09eb)
- release [`76d7eb8`](https://github.com/ImageMagick/ImageMagick6/commit/76d7eb8d15654b14ef06e59ee013cc211a3d372b)
- release [`ec69f01`](https://github.com/ImageMagick/ImageMagick6/commit/ec69f01767a2ba9753c6361eb7d1238ba31f4152)

## [6.9.13-2](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-1...6.9.13-2) - 2023-12-25

### Merged

- configure: drop backported ac_func_fseeko.m4 for autoconf-2.72 compat… [`#297`](https://github.com/ImageMagick/ImageMagick6/pull/297)

### Commits

- beta release [`52f9b02`](https://github.com/ImageMagick/ImageMagick6/commit/52f9b0211d539d12ecd360719f1a1a3552d63591)
- beta release [`8dca933`](https://github.com/ImageMagick/ImageMagick6/commit/8dca93333a7db0ceb63b650bf53d2a44ff81c69a)
- cosmetic [`e45e308`](https://github.com/ImageMagick/ImageMagick6/commit/e45e3082f741cf1d479f71865f37257688686bdb)
- cosmetic [`92efee0`](https://github.com/ImageMagick/ImageMagick6/commit/92efee0258779dd82ef7c5b0e8f0c640e1e5b9ca)
- Corrected order to fix invalid matches. [`48c25cd`](https://github.com/ImageMagick/ImageMagick6/commit/48c25cdf3052e2626c2e1a4036cb259a690095fa)
- b10 should also be moved. [`4686d91`](https://github.com/ImageMagick/ImageMagick6/commit/4686d91b6e6c083a2ca162a0487c0fab4f967382)
- support dng:max-raw-memory define (https://github.com/ImageMagick/ImageMagick/discussions/6922) [`1993c41`](https://github.com/ImageMagick/ImageMagick6/commit/1993c413161849e5fad62a802d63d4007d0e996c)
- properly export YUV JP2 images (https://github.com/ImageMagick/ImageMagick/issues/6943) [`44a5beb`](https://github.com/ImageMagick/ImageMagick6/commit/44a5beb5f0e00e028dcf0ad49ad2dd05a74654fa)
- use ':' specifier [`d438d68`](https://github.com/ImageMagick/ImageMagick6/commit/d438d6830b96edb4c5de030c94e615c579b237f0)
- check for corrupt DJVU images (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-wv9p-78jx-g7fv) [`e76a9d6`](https://github.com/ImageMagick/ImageMagick6/commit/e76a9d69693ed5c5f655b63c0bce0639eb47bf67)
- support UTF-8 comments (https://github.com/ImageMagick/ImageMagick/issues/6949) [`c62fc01`](https://github.com/ImageMagick/ImageMagick6/commit/c62fc01834517e865ee4a392cfc1e8e21eda06a9)
- do not prefix iTxt key with 'png:' [`cae7fe1`](https://github.com/ImageMagick/ImageMagick6/commit/cae7fe16637efeb989bd8c143e9bf56480870a1c)
- latest autoconf update [`5e1ec87`](https://github.com/ImageMagick/ImageMagick6/commit/5e1ec877ff70a6e911564906b961254313035589)
- enhance sampling factor parser (https://github.com/ImageMagick/ImageMagick/issues/6943) [`3b3d02e`](https://github.com/ImageMagick/ImageMagick6/commit/3b3d02ea482cbb4ba5d64bbb0aa93e9e6cba5e5f)
- proper chuck length checking [`3c357cd`](https://github.com/ImageMagick/ImageMagick6/commit/3c357cdeda5ffb539f4433ccf7fc614ade6a7f37)
- Bump actions/download-artifact from 3 to 4 [`2ec3b1a`](https://github.com/ImageMagick/ImageMagick6/commit/2ec3b1a8f072214d4c405910df28e40000b8ee74)
- Bump actions/upload-artifact from 3 to 4 [`309214e`](https://github.com/ImageMagick/ImageMagick6/commit/309214e82ac0cba3833b08f20f5296eb922db63e)
- Bump github/codeql-action from 2 to 3 [`d0346c4`](https://github.com/ImageMagick/ImageMagick6/commit/d0346c41c00973220fa7335539658cdd6d92b94d)
- Use unique name for installers. [`e6c2207`](https://github.com/ImageMagick/ImageMagick6/commit/e6c220738081602df64cfd7df0fa7b04df98a2a9)
- Use different name for the installers. [`0cbf2af`](https://github.com/ImageMagick/ImageMagick6/commit/0cbf2af6e8b212b6904665d216b5a98281192101)
- Also include type in artifact name. [`1df262f`](https://github.com/ImageMagick/ImageMagick6/commit/1df262f4cd59b5e3ec0803ec7ae3f6c597387c69)
- fx calculations of skewness and kurtosis (https://github.com/ImageMagick/ImageMagick/issues/6964) [`0ede455`](https://github.com/ImageMagick/ImageMagick6/commit/0ede45552f02efd963247a924c016454ff6208fb)
- check if the string contains non-Latin1 characters [`4e612bd`](https://github.com/ImageMagick/ImageMagick6/commit/4e612bd6e2267a1128cfe128e12d7f5222a641ac)
- corrected patch to check for non-Latin1 characters [`2344b02`](https://github.com/ImageMagick/ImageMagick6/commit/2344b02328550e87ae3949e75cc4a5636d02e652)
- invalid JSON with -ping (https://github.com/ImageMagick/ImageMagick/issues/6966) [`58b88f4`](https://github.com/ImageMagick/ImageMagick6/commit/58b88f4b3a539ea97d07d34871aea9c1bd71ff89)
- invalid HTTPS certificates are no longer ignored (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-3r24-6m6q-vxmr) [`387954c`](https://github.com/ImageMagick/ImageMagick6/commit/387954c948266347818b16cbe05ad7551bc398af)
- add RW2 + CR2 mime types [`bfc10fd`](https://github.com/ImageMagick/ImageMagick6/commit/bfc10fd888584f9abae6987f34363afbfc1506d2)
- release [`d9b4c63`](https://github.com/ImageMagick/ImageMagick6/commit/d9b4c63b585e8cededd91054cf50dc7eb3651ad3)
- no member named 'rawparams' (https://github.com/ImageMagick/ImageMagick/issues/6969) [`e1980f3`](https://github.com/ImageMagick/ImageMagick6/commit/e1980f3266bbcd6abd639b233f7e835448ebc101)
- release [`58a3cdf`](https://github.com/ImageMagick/ImageMagick6/commit/58a3cdfb272cc2b76f7b2062208532509e8c74d2)
- release [`56eb2b0`](https://github.com/ImageMagick/ImageMagick6/commit/56eb2b0f38a2d593ef8e61fdcbdf9354cce6e2e6)

## [6.9.13-1](https://github.com/ImageMagick/ImageMagick6/compare/6.9.13-0...6.9.13-1) - 2023-12-10

### Merged

- configure.ac: Fix bashism [`#292`](https://github.com/ImageMagick/ImageMagick6/pull/292)

### Commits

- eliminate compiler warning [`7d556fa`](https://github.com/ImageMagick/ImageMagick6/commit/7d556fa61e44bbc51192f9d47f5c22473ceb1661)
- eliminate compiler warning [`258655e`](https://github.com/ImageMagick/ImageMagick6/commit/258655e5e7b7f590606db71bec5c17be2b5d618e)
- eliminate compiler warning [`7a3b233`](https://github.com/ImageMagick/ImageMagick6/commit/7a3b233ce89154ebb48b41748705be3717e9cd2a)
- https://github.com/ImageMagick/ImageMagick/issues/2756 [`d07216a`](https://github.com/ImageMagick/ImageMagick6/commit/d07216ace9c2136ff4f9e910f586d9c67191bc51)
- support ODG vector format (https://github.com/ImageMagick/ImageMagick/issues/6827) [`548dc6f`](https://github.com/ImageMagick/ImageMagick6/commit/548dc6f15f7cd1b097fa9b35ec50c52a258504ee)
- support EPUB format [`6680857`](https://github.com/ImageMagick/ImageMagick6/commit/668085787477c0339e4ca8c2e1b5c24b8e5c6f00)
- headless is implied [`d4f2606`](https://github.com/ImageMagick/ImageMagick6/commit/d4f2606d6570b6abd2c01e2abe58579026d7082c)
- each image has its own time to live [`f89cf06`](https://github.com/ImageMagick/ImageMagick6/commit/f89cf06183176c1e3df6f2e283d1fa2c72d339f1)
- latest autoconf update [`8ad5a7a`](https://github.com/ImageMagick/ImageMagick6/commit/8ad5a7af3285bb7eff3b748b395f6d5e7431c914)
- https://github.com/ImageMagick/ImageMagick/issues/6845 [`8f26983`](https://github.com/ImageMagick/ImageMagick6/commit/8f269831a20dddf992b3b9b787e3105f6272e573)
- Sign executable and libraries with Azure Code Signing. [`c072ccb`](https://github.com/ImageMagick/ImageMagick6/commit/c072ccb42f0917103879768073fe21cbf587189f)
- Also run release build when the files is changed in the main branch or through a PR. [`f7076e4`](https://github.com/ImageMagick/ImageMagick6/commit/f7076e45b03d554d17e7057e28a0853dec0a1ca2)
- Also test daily build when it is changed in a pull request. [`296bc2c`](https://github.com/ImageMagick/ImageMagick6/commit/296bc2c34cdb8aca67ceac1b02a5810f9065bd55)
- Change Linux build to use ubuntu 20.04 instead. [`40c6a4a`](https://github.com/ImageMagick/ImageMagick6/commit/40c6a4a4e8b757268c2ffd787a1fbdcdf7f20935)
- Corrected paths. [`cb2d420`](https://github.com/ImageMagick/ImageMagick6/commit/cb2d420a690640d63c4ae7cfd6c862d943e68fdd)
- Use env:GITHUB_OUTPUT instead. [`f04bd8c`](https://github.com/ImageMagick/ImageMagick6/commit/f04bd8c3449783e84f0a2a9f1006a72b0ea3eaeb)
- switch to using GetEnvironmentVariableW on Windows [`0bedc3c`](https://github.com/ImageMagick/ImageMagick6/commit/0bedc3ccfb3287af7412c4991854db534bc7cec9)
- Disable code signing in a pull request. [`35086ba`](https://github.com/ImageMagick/ImageMagick6/commit/35086ba69f2dc8ec74232c9c8d1803b2578843af)
- Bump azure/azure-code-signing-action from 0.2.21 to 0.2.22 [`c01c814`](https://github.com/ImageMagick/ImageMagick6/commit/c01c8145efee5ebbd86a67d1e19949e8a5f76672)
- output correct security policy when configuring (https://github.com/ImageMagick/ImageMagick/issues/6863) [`0a9937f`](https://github.com/ImageMagick/ImageMagick6/commit/0a9937f3358c748f7cd2d3d5899a06355c9d4312)
- flush any potential write exceptions [`c660243`](https://github.com/ImageMagick/ImageMagick6/commit/c6602430984ea217c39cf3e974c899f109db7bca)
- improve I/O exception checking [`34f7e29`](https://github.com/ImageMagick/ImageMagick6/commit/34f7e299f18cd8e940380552e46b854a9780d300)
- eliminate compiler warnings [`38afd07`](https://github.com/ImageMagick/ImageMagick6/commit/38afd0774ae12883b5a6b294866481bc8f852971)
- improve I/O exception checking [`10cb1f0`](https://github.com/ImageMagick/ImageMagick6/commit/10cb1f0b0808c77c258fc6f09b606edadf0e35e1)
- improve I/O exception handling [`1ae02d5`](https://github.com/ImageMagick/ImageMagick6/commit/1ae02d5783ffdcdceba7c2f38ae947cd461ff9b6)
- miscellaneous nit fixes [`bd3fa94`](https://github.com/ImageMagick/ImageMagick6/commit/bd3fa94083c1fa03b9310e1d8ee771055a0c1f8c)
- spelling nit [`a2a9594`](https://github.com/ImageMagick/ImageMagick6/commit/a2a9594d7776d2a521f831e2c95b397985dfeb8a)
- blob status is a boolean [`0c955f3`](https://github.com/ImageMagick/ImageMagick6/commit/0c955f37d75fa613cb4b59c0d47e816814c6a504)
- blob status: 0 on success, -1 on exception [`90dabed`](https://github.com/ImageMagick/ImageMagick6/commit/90dabed56ae7f35e93f459105268f4b5cf47be7e)
- eliminate compiler warning [`c5705d8`](https://github.com/ImageMagick/ImageMagick6/commit/c5705d86fd12d28c2e3e2fe4b236087b9a1cf278)
- ensure JPEG size is always less than the jpeg:extent value [`1fdba2e`](https://github.com/ImageMagick/ImageMagick6/commit/1fdba2e131ea8198b0fd39a48454cf964332b49b)
- cosmetic [`00bab4b`](https://github.com/ImageMagick/ImageMagick6/commit/00bab4bd1bdb5f86bb3078b8962d733e47cb15d8)
- need to sync blob before we export its size [`9692fb6`](https://github.com/ImageMagick/ImageMagick6/commit/9692fb6a62b10020d3eae81246c96b0cdadc69ef)
- restore sync to CloseBlob() [`3b120de`](https://github.com/ImageMagick/ImageMagick6/commit/3b120debab5a3bcbfe4596673759a694c743bc42)
- don't calculate blob size if there is an I/O exception [`bac64ae`](https://github.com/ImageMagick/ImageMagick6/commit/bac64ae8770d406e1e0a235e0876c170322585e6)
- No longer include ffmpeg in our installer and portable. [`ad1b807`](https://github.com/ImageMagick/ImageMagick6/commit/ad1b80753b11f4e2357ad7d7433883d6f787ef57)
- can't write 8 bit floating-point pixels [`0419e2f`](https://github.com/ImageMagick/ImageMagick6/commit/0419e2fc6bbee9e6f6ad5d8ab88e5d9d8a94393b)
- latest automake/autoconf updates [`0da5975`](https://github.com/ImageMagick/ImageMagick6/commit/0da5975435250e30f5800f907f0c31a6f879a5a7)
- latest autoconf/automake updates [`e172d00`](https://github.com/ImageMagick/ImageMagick6/commit/e172d00e1bd427a74d2adcf05ebf32a7df39a956)
- some delegates require C++ [`6dc73c4`](https://github.com/ImageMagick/ImageMagick6/commit/6dc73c4a255ed837b29235f53e543a293f001559)
- throw exception if discovered when syncing a blob [`c8dafdc`](https://github.com/ImageMagick/ImageMagick6/commit/c8dafdc81b15652fa0f2e1da329861d6464d4c0d)
- check external delegate exit code [`fc45ce6`](https://github.com/ImageMagick/ImageMagick6/commit/fc45ce6a71d7998fe6df836b086531889cf3acc2)
- flush stdout [`7d381b0`](https://github.com/ImageMagick/ImageMagick6/commit/7d381b036e88f94bdfee33c9c3958d2c7eed8c26)
- eliminate compiler warnings [`665cbeb`](https://github.com/ImageMagick/ImageMagick6/commit/665cbeb0cc4b742ed154f334e81ae3ad1c6f67c4)
- eliminate compiler warnings [`db2f5fb`](https://github.com/ImageMagick/ImageMagick6/commit/db2f5fbdcb88376d234becf3ada6156885a753ef)
- Enums that are not flags should not be plural. [`556a4c0`](https://github.com/ImageMagick/ImageMagick6/commit/556a4c0afe8dc9eca78906294f9e06e85c783a61)
- Apply fix for heap buffer overflow that was already fixed in ImageMagick 7 (#290). [`057e5c0`](https://github.com/ImageMagick/ImageMagick6/commit/057e5c0a3babcb3278c52f6927cc4e0479132b62)
- revert [`4cc3206`](https://github.com/ImageMagick/ImageMagick6/commit/4cc3206c371b31f60f1e842c4fc703cf0720339b)
- eliminate compiler warning [`2b6a3cc`](https://github.com/ImageMagick/ImageMagick6/commit/2b6a3cce1b80dcce1f4bb5ed163e3cd7e79851ac)
- export OpenMP library [`663de8d`](https://github.com/ImageMagick/ImageMagick6/commit/663de8d8d37d3226c38e2a0a66afb8050b94b6b6)
- cosmetic [`7ee8dca`](https://github.com/ImageMagick/ImageMagick6/commit/7ee8dca841bae095bfee667c4e01f20722903c9f)
- display then write [`cb381a2`](https://github.com/ImageMagick/ImageMagick6/commit/cb381a26d12c551fa9b54f98937606b2465f74fb)
- clone image list to prevent any possible image side-effects [`f28d02e`](https://github.com/ImageMagick/ImageMagick6/commit/f28d02e9b0d98ed4f6532a352733b26aa9891fb5)
- ignore gzflush() status [`75d1cb7`](https://github.com/ImageMagick/ImageMagick6/commit/75d1cb7ea689e84c6767c3fdba9ea7050d4c5063)
- check for omp_get_num_threads in OpenMP library [`9c7b61a`](https://github.com/ImageMagick/ImageMagick6/commit/9c7b61aeeda892387b5411549265b59e1e46983a)
- detect libgomp when compiling with C++ [`0a93150`](https://github.com/ImageMagick/ImageMagick6/commit/0a93150da73367802d1b84871af2216525ec9ec5)
- correct openmp detection [`1e79961`](https://github.com/ImageMagick/ImageMagick6/commit/1e7996195c6701ed1faf35e40a7dbbef1c210e29)
- revert cloning of image list on write() [`2be8e3f`](https://github.com/ImageMagick/ImageMagick6/commit/2be8e3f40318540f2abc9eec1a88f4f1cc00cbc0)
- omp.h header is optional [`474e915`](https://github.com/ImageMagick/ImageMagick6/commit/474e9158b47635804c8129cf107913473a711402)
- use a portable format as not installations support JPEG/PNG [`3c786ca`](https://github.com/ImageMagick/ImageMagick6/commit/3c786ca85785be096354014789e6c940fbfd680a)
- don't proactively set a floating point MIFF image [`4ec1a3f`](https://github.com/ImageMagick/ImageMagick6/commit/4ec1a3fec04cf1f6de5dffb6077119400741fa9d)
- support title attribute [`8cb0969`](https://github.com/ImageMagick/ImageMagick6/commit/8cb096968fa0f96a1da4a72f02b3a9ecf7025418)
- get image title [`635e5d8`](https://github.com/ImageMagick/ImageMagick6/commit/635e5d8ed07a7378f3eaa7d8109db4edd1fb1505)
- update demo titles [`aabf322`](https://github.com/ImageMagick/ImageMagick6/commit/aabf3223b213362e5761222f7400a6d1ecfafb1e)
- correct image signature [`c45fe9a`](https://github.com/ImageMagick/ImageMagick6/commit/c45fe9a3576c07ad6ed5ef7f724d6f31bac823cd)
- clean up ImageMagick configuration results [`fc6e147`](https://github.com/ImageMagick/ImageMagick6/commit/fc6e1478a713d90f9bdb2fab60aa891c3ba4bd32)
- don't sync when getting blob size [`9bb7d49`](https://github.com/ImageMagick/ImageMagick6/commit/9bb7d4942a65f8d0429f70bb86ede4a9954baea1)
- cosmetic [`ec14da5`](https://github.com/ImageMagick/ImageMagick6/commit/ec14da54cfbeb2785676413a5cae5d4b7f84b454)
- respect --disable-openmp [`e9e3657`](https://github.com/ImageMagick/ImageMagick6/commit/e9e365721f7433e3b9838b9625e4817a75c97c6a)
- release [`4712685`](https://github.com/ImageMagick/ImageMagick6/commit/4712685794628caa7fa61cc2a5063b6879f6d55a)
- fix reading Windows 1.x icon file format [`511167b`](https://github.com/ImageMagick/ImageMagick6/commit/511167bbf0ee2dda99f5adb537bc8779e42dcc74)
- release [`465c31f`](https://github.com/ImageMagick/ImageMagick6/commit/465c31fe52bd8850268a26ba7470cea826b6867b)
- release [`4198ed0`](https://github.com/ImageMagick/ImageMagick6/commit/4198ed0d41a9f077a9aa9cc5ef2ef6efe2e8b066)
- release [`5b6b9f9`](https://github.com/ImageMagick/ImageMagick6/commit/5b6b9f9d809da4b52f8d775ed3ece2fe921b41cb)
- beta release [`4a1d8f3`](https://github.com/ImageMagick/ImageMagick6/commit/4a1d8f3cb030efd1a9c2d09e165ff66ae933ea5a)
- cosmetic [`a316650`](https://github.com/ImageMagick/ImageMagick6/commit/a316650dcc7bf02e6c966f4508a691333887667c)
- set time_t maximum (https://github.com/ImageMagick/ImageMagick/issues/6891) [`a05ca02`](https://github.com/ImageMagick/ImageMagick6/commit/a05ca02c6e264258a2daa015a3dee9d29ee6df41)
- cosmetic [`f66ed25`](https://github.com/ImageMagick/ImageMagick6/commit/f66ed25daab5fc2edb63730b9be028ae82fc05a2)
- support Visio vector format [`c9e2d59`](https://github.com/ImageMagick/ImageMagick6/commit/c9e2d59c9d02db4528f885947c6cd77672b7469a)
- detected memory leaks [`c54f176`](https://github.com/ImageMagick/ImageMagick6/commit/c54f176848f78adfa20ee704652e5c619b7ba878)
- xc: code is not always guarenteed to return an image (https://github.com/ImageMagick/ImageMagick/issues/6917) [`4d3ee5c`](https://github.com/ImageMagick/ImageMagick6/commit/4d3ee5c05246d92cd925673a5cce6919cddb6a01)
- Corrected return value. [`f7cd870`](https://github.com/ImageMagick/ImageMagick6/commit/f7cd8708b3bdbe4cb07e96f957cb18b0d6b6f515)
- Set ttl to time when the image will expire instead of the duration that the image can be used. [`864e56b`](https://github.com/ImageMagick/ImageMagick6/commit/864e56bc561ea034e02b4c9f26c366b2eb8d29e0)
- latest documentation update [`c1b5f2c`](https://github.com/ImageMagick/ImageMagick6/commit/c1b5f2ce16cd38bc37015cb2898973e7de7e07a9)
- update link [`0488a26`](https://github.com/ImageMagick/ImageMagick6/commit/0488a26e2e089ee29b5a28b3d72f1471cb094dea)
- latest autoconf update [`f73c126`](https://github.com/ImageMagick/ImageMagick6/commit/f73c12620b5ecb6ac0011b2dbafcbcda06b110a6)
- add link to license [`1830835`](https://github.com/ImageMagick/ImageMagick6/commit/18308352057c00cba88d301105100ef20a79984d)
- normalize statistics to prevent numeric instability [`ae46413`](https://github.com/ImageMagick/ImageMagick6/commit/ae4641319dfd6c92680f00ddd475aa617fd0ccaf)
- use gray pixel rather than opacity to create mask [`f3941be`](https://github.com/ImageMagick/ImageMagick6/commit/f3941be6c53aa78104441d836792c00c406e2d3b)
- update links [`eb0db3e`](https://github.com/ImageMagick/ImageMagick6/commit/eb0db3e8a938c5faa6d1780c40db4df70d4f8e4d)
- release [`006f3e9`](https://github.com/ImageMagick/ImageMagick6/commit/006f3e91cd72ef6b7285d3d5151bdef562e6bcbe)
- beta release [`1d28aee`](https://github.com/ImageMagick/ImageMagick6/commit/1d28aeeb223355ebdd51b73738a8fd03af033577)
- release [`87c1749`](https://github.com/ImageMagick/ImageMagick6/commit/87c1749a15ca1be394ff7488268ec2b595959465)

## [6.9.13-0](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-99...6.9.13-0) - 2023-10-28

### Commits

- beta release [`20a3c58`](https://github.com/ImageMagick/ImageMagick6/commit/20a3c58f9f4f269985a1bbaa46e1630d76b51de0)
- limit points drawned along an arc [`7be3e22`](https://github.com/ImageMagick/ImageMagick6/commit/7be3e221b73c5bd8a19e58cbaae9a039140dda02)
- correct for bytes per line [`0470517`](https://github.com/ImageMagick/ImageMagick6/commit/047051789abac4e9c1b44c593fab9ddb6fb2d30a)
- https://github.com/ImageMagick/ImageMagick/issues/6623 [`b9d07c6`](https://github.com/ImageMagick/ImageMagick6/commit/b9d07c6830a5e6bfef7e1e6418210d87ae71dfc9)
- eliminate compile warning [`3f3f8c1`](https://github.com/ImageMagick/ImageMagick6/commit/3f3f8c1debd3442333553c6d1884e6d290dfa01a)
- correct valid pixel offset [`f0f1042`](https://github.com/ImageMagick/ImageMagick6/commit/f0f104288f64d9bcc95202ac6fa6bcdeaccce922)
- correct valid pixel offset [`4d79bb5`](https://github.com/ImageMagick/ImageMagick6/commit/4d79bb5d93c4e3a750944d97e17aac5afe63ce8c)
- correct pixel offset check [`24403f0`](https://github.com/ImageMagick/ImageMagick6/commit/24403f0b27af57ed467ae8a099c52905f03eddd2)
- check for out-of-bounds implode factor [`4a4e625`](https://github.com/ImageMagick/ImageMagick6/commit/4a4e625de2b619e3bc166d866d0c0fdff724627a)
- add missing null check [`51d8bb2`](https://github.com/ImageMagick/ImageMagick6/commit/51d8bb2b686f072e7e071ab51565550189bebe2c)
- respect max-memory-request user policy [`e34171e`](https://github.com/ImageMagick/ImageMagick6/commit/e34171e6898ce4b069ed28343af5c3ee023d17d0)
- support precision user policy [`40bb7ea`](https://github.com/ImageMagick/ImageMagick6/commit/40bb7ea5c419aceedcaf9889b60cd8d473d89617)
- new default time to live [`b14e5a5`](https://github.com/ImageMagick/ImageMagick6/commit/b14e5a5d21df2e720cdc6ef085312117bf0d9ade)
- time INT_MAX is unlimited [`ca1aca5`](https://github.com/ImageMagick/ImageMagick6/commit/ca1aca5ca3f2dd7940e20d10d30d348df634eb48)
- Removed code signing because the certificate expired and will not be renewed. [`189ae04`](https://github.com/ImageMagick/ImageMagick6/commit/189ae04acd26b04dfd68ccc306999befb15331be)
- release [`b3e4902`](https://github.com/ImageMagick/ImageMagick6/commit/b3e4902a669a57a87ad7b985fbef6710968c90f7)

## [6.9.12-99](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-98...6.9.12-99) - 2023-10-21

### Merged

- Add the up to date "Artifex" name to Ghostscript list [`#281`](https://github.com/ImageMagick/ImageMagick6/pull/281)

### Commits

- beta release [`72c96a8`](https://github.com/ImageMagick/ImageMagick6/commit/72c96a81cb4f022b558849e4b03d404e6b834e9e)
- include paths for Stawberry perl build of PerlMagick [`7100cc9`](https://github.com/ImageMagick/ImageMagick6/commit/7100cc9021b9982c81cf5c95374f54bf03a73c7c)
- time-to-live returned incorrect results when SOURCE_DATE_EPOCH set (https://github.com/ImageMagick/ImageMagick6/issues/278) [`eb9ac36`](https://github.com/ImageMagick/ImageMagick6/commit/eb9ac36ffbeb57bebeefe48a8c9b0bb1f057561b)
- https://github.com/ImageMagick/ImageMagick/issues/6775 [`23187cd`](https://github.com/ImageMagick/ImageMagick6/commit/23187cd6a9b711d60307aadec5eb694696508044)
- add Artiflex name to Ghostscript list [`fcafb64`](https://github.com/ImageMagick/ImageMagick6/commit/fcafb6487915fb3f8dd2984e203ef49a9ecd9a42)
- Revert change. [`76e1847`](https://github.com/ImageMagick/ImageMagick6/commit/76e1847a525d894b55415c67db22611068d8fc4e)
- Only use the recent names to do the Ghostscript registry lookup and search for the commercial version first. [`6afe7e3`](https://github.com/ImageMagick/ImageMagick6/commit/6afe7e397b2482d11e71e9859d340e3cd4220401)
- support time to live neumonics, e.g. 2 minutes [`aefd30a`](https://github.com/ImageMagick/ImageMagick6/commit/aefd30a76aad33c7ea62a3d8b3964d7c5fe9d07b)
- remove private method GetMagickTTL() [`d2e658c`](https://github.com/ImageMagick/ImageMagick6/commit/d2e658c544f02bbeb84e728cd84fba2a2e9e9039)
- moderate the CPU delay [`9af1d64`](https://github.com/ImageMagick/ImageMagick6/commit/9af1d64db344561caa42a73b8bdc72de466a862a)
- cosmetic [`f11ed36`](https://github.com/ImageMagick/ImageMagick6/commit/f11ed36c0a14ee1117dcc3542380de83918e138d)
- format time to live [`b6d966a`](https://github.com/ImageMagick/ImageMagick6/commit/b6d966a2c6cd8badb522562a3b705c9c37845977)
- cosmetic [`74da07b`](https://github.com/ImageMagick/ImageMagick6/commit/74da07b1de1c400ea61532adc58cff9851d7959b)
- correct # of seconds in month [`32d7bc0`](https://github.com/ImageMagick/ImageMagick6/commit/32d7bc06a478a49665480786b1f41004bb6fb07c)
- fix formatting time-to-live [`c6b041b`](https://github.com/ImageMagick/ImageMagick6/commit/c6b041bb8eae0420c5fcf957e1062930e2e9a9d3)
- clarify time to live [`16e7c9f`](https://github.com/ImageMagick/ImageMagick6/commit/16e7c9f7af67724a769f2f78aa94ad6ab4233e2a)
- utilize difftime() to subtract time to live [`5b91181`](https://github.com/ImageMagick/ImageMagick6/commit/5b911811cfbc5ba2bb48c93470625d0eb047836c)
- convert source epoch to unsigned it [`c8acd3e`](https://github.com/ImageMagick/ImageMagick6/commit/c8acd3e3e0ffae6c7309909598f379ae21456adc)
- time to live default is infinity [`9a9f1d6`](https://github.com/ImageMagick/ImageMagick6/commit/9a9f1d6fdcb7f24e6a33dd1be48218a3fc093626)
- latest autoconf/automake [`119eb49`](https://github.com/ImageMagick/ImageMagick6/commit/119eb49c9fb31c08b2fb260b124b593fca436e85)
- latest autoconf/automake updates [`a3a4d8b`](https://github.com/ImageMagick/ImageMagick6/commit/a3a4d8bf2735b2cb88837dcc6f670e92fe662ebb)
- assume time_t is signed [`1ee5fa3`](https://github.com/ImageMagick/ImageMagick6/commit/1ee5fa3591513db14d11beb9aff49c1c273a1897)
- largest value is MAGICK_SIZE_MAX [`00bcef4`](https://github.com/ImageMagick/ImageMagick6/commit/00bcef44d2f87f3c2930542f601fde7e1006b61c)
- prevent possible integer overlflow [`9808c03`](https://github.com/ImageMagick/ImageMagick6/commit/9808c038346231af525259b1e39fa40a87a3d274)
- SetMagickSecurityPolicy() permits user policies to comingle with system [`e43e7a7`](https://github.com/ImageMagick/ImageMagick6/commit/e43e7a7bbca56a3360d8d7cd87ccdfb81256af3a)
- eliminate compiler warnings [`26390bf`](https://github.com/ImageMagick/ImageMagick6/commit/26390bfc0a05b5c98c346218ac8c8edad86f590c)
- eliminate compiler exception [`ea3ee62`](https://github.com/ImageMagick/ImageMagick6/commit/ea3ee629c6ed86c2825fee4142142f22f819de0e)
- permit all user policies [`c3e0f4a`](https://github.com/ImageMagick/ImageMagick6/commit/c3e0f4a5315c3bf024f20f48615ede58c1dc4a65)
- allow user to comingle with system policies [`eff569d`](https://github.com/ImageMagick/ImageMagick6/commit/eff569d764c694d3913c8b836cb7d9dd1a398d0b)
- find minimum policy value [`ea5df97`](https://github.com/ImageMagick/ImageMagick6/commit/ea5df974eec37b2c27ea6a404869a23b597a10df)
- find minimum policy value [`fc9222b`](https://github.com/ImageMagick/ImageMagick6/commit/fc9222b8450039e8794d08f98144029a6384f867)
- revert [`66871a5`](https://github.com/ImageMagick/ImageMagick6/commit/66871a5f0f89c7c3bd1830b5fd26b5e4fd6afff3)
- off by one exception [`5587a0e`](https://github.com/ImageMagick/ImageMagick6/commit/5587a0ec601135e4e2c98ca204a75b7484a44584)
- correct bytes per line calculation [`3372255`](https://github.com/ImageMagick/ImageMagick6/commit/337225582be0e4b3c6a395c5fcc2732684a2b3ab)
- revert [`4a0699f`](https://github.com/ImageMagick/ImageMagick6/commit/4a0699f969293fe7d11c3171913615ec437d46b8)
- set PNG maximum chunk size to default [`09b7ea4`](https://github.com/ImageMagick/ImageMagick6/commit/09b7ea4bc06f2d13055025003fd321186fd55973)
- clarify SetMagickSecurityPolicy() [`bdd8b64`](https://github.com/ImageMagick/ImageMagick6/commit/bdd8b648ce0e20a4bb298148a6744e695a6a46d8)
- release [`2d175da`](https://github.com/ImageMagick/ImageMagick6/commit/2d175da8a01772935b23e05fb00c608cd2422d30)

## [6.9.12-98](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-97...6.9.12-98) - 2023-10-08

### Commits

- beta release [`148a129`](https://github.com/ImageMagick/ImageMagick6/commit/148a129da39795b3d60088aa6388fa5b7b9a943f)
- ... [`4428cd3`](https://github.com/ImageMagick/ImageMagick6/commit/4428cd3ed06a0ec7c3da05c28bf80e70161fd6d9)
- support Windows 1.0 Icon format (https://github.com/ImageMagick/ImageMagick/discussions/6670) [`b655528`](https://github.com/ImageMagick/ImageMagick6/commit/b655528e86e277cea0ebcb61c4accab877d16648)
- enable OpenCL build (https://github.com/ImageMagick/ImageMagick6/issues/275) [`7a828b0`](https://github.com/ImageMagick/ImageMagick6/commit/7a828b0a8079c335385a2b0aa235d39350919ab6)
- eliminate compiler error [`acf041a`](https://github.com/ImageMagick/ImageMagick6/commit/acf041abd7c1ce7131b3e492d5daaae2266f7f96)
- support GetMagickTTL() method (https://github.com/ImageMagick/ImageMagick/discussions/4533) [`cb72a81`](https://github.com/ImageMagick/ImageMagick6/commit/cb72a8195e4d42de4ac17f2fd74bf3cf6f074414)
- fix time-to-live deadlock [`84c4069`](https://github.com/ImageMagick/ImageMagick6/commit/84c40698f666253dbbe7cd51d442cc938a2484af)
- improve time-to-live timer [`2a88880`](https://github.com/ImageMagick/ImageMagick6/commit/2a888803be8ab466dff7f5a4f6cfc4a80482588d)
- prevent integer overflow [`6b472d8`](https://github.com/ImageMagick/ImageMagick6/commit/6b472d8e595e4866492732e89efa19ca734966ce)
- wrong argument type [`bae5e88`](https://github.com/ImageMagick/ImageMagick6/commit/bae5e8880f0fc406eb58c8ece9190c4fe42165e8)
- check time to live every 4096 cycles [`0d53915`](https://github.com/ImageMagick/ImageMagick6/commit/0d53915c4df7776d6403c6a55a24afb668b9236d)
- Added missing include. [`2e35f12`](https://github.com/ImageMagick/ImageMagick6/commit/2e35f12dad788bc907131cd5530cfeeed7ab7399)
- support xmp:validate define to choose performance over security [`d7f5f6e`](https://github.com/ImageMagick/ImageMagick6/commit/d7f5f6efb45e414dd434b64a4bbdaa49c0b368b9)
- eliminate compiler warning [`0887bbf`](https://github.com/ImageMagick/ImageMagick6/commit/0887bbf1eef9e8c2961abc2231bb70a469c34e8a)
- protect against DOS for FX do, while, for loops [`fe77ef5`](https://github.com/ImageMagick/ImageMagick6/commit/fe77ef5817d03e4400948514ec3bb112efb798f2)
- release [`0f7e3a7`](https://github.com/ImageMagick/ImageMagick6/commit/0f7e3a7a70d6b169a36f60470c6c06e0831730d0)

## [6.9.12-97](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-96...6.9.12-97) - 2023-09-30

### Commits

- beta release [`51d4282`](https://github.com/ImageMagick/ImageMagick6/commit/51d428243c40e9c7cd770e0896e015f323f3d661)
- eliminate Coverity warnings [`8856c26`](https://github.com/ImageMagick/ImageMagick6/commit/8856c26cd521bb177da5d324d3d6ef115d6a5e7c)
- max result is SIZE_MAX [`c9e5972`](https://github.com/ImageMagick/ImageMagick6/commit/c9e59720d57a4729f5fba8c4144a12d1235cc866)
- check for BMP file size, poc provided by Hardik Shah of Vehere (Dawn Treaders team) [`4056846`](https://github.com/ImageMagick/ImageMagick6/commit/405684654eb9b43424c3c0276ea343681021d9e0)
- throw exception but do not close/destroy image inside ReadEmbedImage() [`c6eb668`](https://github.com/ImageMagick/ImageMagick6/commit/c6eb668946cb3cc0d18254cc6ea2798d4503b865)
- don't trust an XMP profile if its not validated [`a0812ea`](https://github.com/ImageMagick/ImageMagick6/commit/a0812ea4d8aa6af1e6a2654b6a338ce640638dc6)
- revert [`397b8e5`](https://github.com/ImageMagick/ImageMagick6/commit/397b8e58f8da97a794dd28a4ea52d12a62677929)
- eliminate compiler warnings [`d1ad8e7`](https://github.com/ImageMagick/ImageMagick6/commit/d1ad8e75f9b84edece89df5085e364f17dcc774b)
- fix building with OpenCL (#6743) [`834a5d4`](https://github.com/ImageMagick/ImageMagick6/commit/834a5d40ef70d288d19c49cef98dcf07a02b1464)
- correct exit code (https://github.com/ImageMagick/ImageMagick/issues/6744) [`d730d3e`](https://github.com/ImageMagick/ImageMagick6/commit/d730d3ec46718c455395da8dc0ea77348cc56158)
- Don't add svg:decode to the list of build in delegates when librsvg was enabled (#274). [`abb87fc`](https://github.com/ImageMagick/ImageMagick6/commit/abb87fce6330eb778fe3d2a5c9b5a523e4b42c53)
- fix compose dissolve issue (https://github.com/ImageMagick/ImageMagick/issues/6738) [`1926121`](https://github.com/ImageMagick/ImageMagick6/commit/192612179fdc496eacc701655ed9f059e6efd964)
- move check for number of colors [`c504e54`](https://github.com/ImageMagick/ImageMagick6/commit/c504e543eabf9439e035a7b57044ea03bfec364e)
- support raw parameters (https://github.com/ImageMagick/ImageMagick/discussions/6748) [`2245bf7`](https://github.com/ImageMagick/ImageMagick6/commit/2245bf7ddbcef62e3475191ab55bd5bd1b31aadb)
- release [`2a749f7`](https://github.com/ImageMagick/ImageMagick6/commit/2a749f753f2160b6104046edea3a68fc6a945450)
- eliminate compiler exception [`0cd4e70`](https://github.com/ImageMagick/ImageMagick6/commit/0cd4e70b2cdaee347b9966a9a945c0b877e0f3ff)
- eliminate compiler exception [`6ece5dc`](https://github.com/ImageMagick/ImageMagick6/commit/6ece5dc64ac98059a6bd2c3197b39003f1c4d5bb)
- release [`2ca57b2`](https://github.com/ImageMagick/ImageMagick6/commit/2ca57b26c049ce63ebd36a5a598b52a247c02182)

## [6.9.12-96](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-95...6.9.12-96) - 2023-09-23

### Commits

- beta release [`cf44454`](https://github.com/ImageMagick/ImageMagick6/commit/cf44454e8274d800baba6675e0a560ff22f92655)
- eliminate static analyzer issue [`535fff7`](https://github.com/ImageMagick/ImageMagick6/commit/535fff7d6596dc87030582689b682bed154b6c9f)
- eliminate static analyzer issue [`ec2b706`](https://github.com/ImageMagick/ImageMagick6/commit/ec2b706423a9403cb6fd538b8a3a065ed2a36152)
- properly extract EXIF GPS fractions [`bbfe4dd`](https://github.com/ImageMagick/ImageMagick6/commit/bbfe4ddecd0e92b227158bef7ee9d72111583b8c)
- revert type cast [`e4c20bc`](https://github.com/ImageMagick/ImageMagick6/commit/e4c20bc9ef167e42647cdbed8081c86d8c6916fb)
- set windows to NULL [`9174a69`](https://github.com/ImageMagick/ImageMagick6/commit/9174a69046be88639aeabe8c318a9be362e64b82)
- Fixed building fourier.c on Windows with Visual Studio (#6667) [`3a1d164`](https://github.com/ImageMagick/ImageMagick6/commit/3a1d16428c0786b16a5e954f0ad6a07b14359371)
- cosmetic [`9d9257b`](https://github.com/ImageMagick/ImageMagick6/commit/9d9257b7a513bf6ddfd68e932bbb7b84ce79e298)
- release [`34f40bb`](https://github.com/ImageMagick/ImageMagick6/commit/34f40bb8d305031449066a0062c67cc95fcebb78)

## [6.9.12-95](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-94...6.9.12-95) - 2023-09-19

### Merged

- fix type cast [`#269`](https://github.com/ImageMagick/ImageMagick6/pull/269)

### Commits

- beta release [`ffb46b1`](https://github.com/ImageMagick/ImageMagick6/commit/ffb46b1ebccc0d8eb62eae5f280d7f951bcf1d11)
- validate security policy [`bf69ab4`](https://github.com/ImageMagick/ImageMagick6/commit/bf69ab4222139459203db35a7464ecbf0d7f6ca7)
- eliminate compiler warnings [`5c25385`](https://github.com/ImageMagick/ImageMagick6/commit/5c253859988f3cd85538ea3130b1113456dcfa90)
- eliminate compiler warning [`9d073e8`](https://github.com/ImageMagick/ImageMagick6/commit/9d073e8a61f119f8073d814ba4b348a570150581)
- cosmetic [`49d8c29`](https://github.com/ImageMagick/ImageMagick6/commit/49d8c291b61834f323e2e8c23108298dc02a9945)
- validate policy before we set it [`276f31a`](https://github.com/ImageMagick/ImageMagick6/commit/276f31a449833c047d9afc445667f460af65eccb)
- release [`9202885`](https://github.com/ImageMagick/ImageMagick6/commit/920288540785c93dcb2384f195e9f567df2d021d)

## [6.9.12-94](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-93...6.9.12-94) - 2023-09-17

### Merged

- Backport the ClosestColor improvement from 7.1.0-58 to ImageMagick-6. [`#257`](https://github.com/ImageMagick/ImageMagick6/pull/257)

### Commits

- beta release [`ad92edb`](https://github.com/ImageMagick/ImageMagick6/commit/ad92edb6c5a707f44c856963c11f8f2ee9343b4e)
- option to display build compiler [`7aacae6`](https://github.com/ImageMagick/ImageMagick6/commit/7aacae6d34fa6cae9e783ebb71c415e734af6e6f)
- correct exception tag [`2624ce3`](https://github.com/ImageMagick/ImageMagick6/commit/2624ce39f1d33cf0b5d8069e30ac691565a27599)
- Fix possible memory leak when format doesn't support encoding. [`bc9d115`](https://github.com/ImageMagick/ImageMagick6/commit/bc9d115eaf3badcc2609d043f1930fd6e13311f8)
- eliminate compiler warnings [`1c4fe73`](https://github.com/ImageMagick/ImageMagick6/commit/1c4fe732b6537e39f509738321dcf565d9eb2f26)
- read APNG losslessly [`7bd113a`](https://github.com/ImageMagick/ImageMagick6/commit/7bd113a7617e5af7b22c3981d701e59168f442bc)
- eliminate compiler warnings [`0682575`](https://github.com/ImageMagick/ImageMagick6/commit/0682575dd496f8077eddeecdcfa3bd32a1d8ef89)
- limit the number of XCF layers [`a4137de`](https://github.com/ImageMagick/ImageMagick6/commit/a4137de778f7f3e69ba4666d19e2ba08be4b108a)
- OpenMP advisement [`57b3dd4`](https://github.com/ImageMagick/ImageMagick6/commit/57b3dd43be6668b41dbac26ae7082855bc5594df)
- eliminate compiler warnings [`0d70d19`](https://github.com/ImageMagick/ImageMagick6/commit/0d70d190b7cb7a65d04795ea5a6a7a5dc9e9fe7e)
- check the image list length [`4bec491`](https://github.com/ImageMagick/ImageMagick6/commit/4bec491110e1322ca31622e163301ed0562c7abc)
- eliminate compiler warnings [`9620786`](https://github.com/ImageMagick/ImageMagick6/commit/96207860701be461523f2439159eb2cf45f5d0fa)
- eliminate compiler warnings [`ca4da25`](https://github.com/ImageMagick/ImageMagick6/commit/ca4da25bc4451cb37a603e3199e4920574be32fe)
- Fixed memory leak in AcquireDrawingWand that occurs when image is null. [`678bd7a`](https://github.com/ImageMagick/ImageMagick6/commit/678bd7acc186ea19619bbee5f6f3babef9555a87)
- wrong cast [`9b4a8cf`](https://github.com/ImageMagick/ImageMagick6/commit/9b4a8cfb5ba95bb9b7252fbdda8f859745834a91)
- eliminate compiler warnings [`6bc911e`](https://github.com/ImageMagick/ImageMagick6/commit/6bc911e1d603bc92769ab521fae9538152d9debf)
- support new configure script option: --with-security-policy={open,limited,secure,web-safe} [`ba39057`](https://github.com/ImageMagick/ImageMagick6/commit/ba3905764b8f995706dcea915ea587fb79dbd490)
- update documentation [`480c736`](https://github.com/ImageMagick/ImageMagick6/commit/480c7365a64d5b3cf7b95152dec1745a3e94eac2)
- security policy configuration [`6e1a710`](https://github.com/ImageMagick/ImageMagick6/commit/6e1a710148f1af3d46d4cd1da80cfa222cea2171)
- baseline security policies [`8f3bdb8`](https://github.com/ImageMagick/ImageMagick6/commit/8f3bdb828db439bda2f8c2f8e787b14da9cfa968)
- security policy patch [`e5e2f87`](https://github.com/ImageMagick/ImageMagick6/commit/e5e2f87664ab0f8105fd2738413f60dd21c5506a)
- update security policy variants [`bf9bc7f`](https://github.com/ImageMagick/ImageMagick6/commit/bf9bc7fee9f3cea9ab8557ad1573a57258eab95b)
- check against valid chunk sizes [`bed025f`](https://github.com/ImageMagick/ImageMagick6/commit/bed025facb906767f9e99610bb1afcf3af302af6)
- check stat() status [`92804dc`](https://github.com/ImageMagick/ImageMagick6/commit/92804dc57f24668f5e81c1906bd2fef0de1fdb68)
- use libraw’s camera white balance adjustment as default, use dng:use-camera-wb=false to disable [`267dc74`](https://github.com/ImageMagick/ImageMagick6/commit/267dc7409804e50943a484d559886d74af3cd8b0)
- Corrected check for define. [`c684aba`](https://github.com/ImageMagick/ImageMagick6/commit/c684aba196f875ef567bff691854591c6e355bfe)
- WEBP now respects ping (https://github.com/ImageMagick/ImageMagick/issues/6572) [`df401e6`](https://github.com/ImageMagick/ImageMagick6/commit/df401e603dc7f414a4c60f2edb0dc236c16b54b4)
- egrep is deprecated [`04d7f54`](https://github.com/ImageMagick/ImageMagick6/commit/04d7f5474cff8821be7f80fb69e922198c453982)
- tweaks to default security policies [`b60b47c`](https://github.com/ImageMagick/ImageMagick6/commit/b60b47c3f26c2e6f1d2fdaeeece895c4f90606f5)
- validate policies @ https://imagemagick-secevaluator.doyensec.com/ [`7991812`](https://github.com/ImageMagick/ImageMagick6/commit/79918124d9a8b8acd0784e2ff0913116f447ca40)
- respect `ping` when reading DJVU images (https://github.com/ImageMagick/ImageMagick/issues/6584) [`0008b12`](https://github.com/ImageMagick/ImageMagick6/commit/0008b129bec84cdb68deb9610637fe340ccfe1d3)
- properly extract EXIF multiple values [`42398d9`](https://github.com/ImageMagick/ImageMagick6/commit/42398d9c90d8a1da3976e82f0f0187e98c8fd3a5)
- read unspecified extra samples (https://github.com/ImageMagick/ImageMagick6/issues/261) [`c46a3a0`](https://github.com/ImageMagick/ImageMagick6/commit/c46a3a0ed406b3e67cea997acbae1035bbeff12a)
- silence compiler warnings [`3f0cd96`](https://github.com/ImageMagick/ImageMagick6/commit/3f0cd96736b1e65467431d120cea05e3ff016e8c)
- mention the security policy validator [`3667eaf`](https://github.com/ImageMagick/ImageMagick6/commit/3667eaf85b08db7adc6e6108025e25c4853e025d)
- set max pixel width/height to 4K [`36ab6eb`](https://github.com/ImageMagick/ImageMagick6/commit/36ab6eb49f20ab7a045c1f39ae95096b8fd3faa6)
- correct spelling error [`79d9efe`](https://github.com/ImageMagick/ImageMagick6/commit/79d9efec78d1f0fdc17c9031a501aaf3b7b7a8f6)
- remove volatile keyword [`b0664d5`](https://github.com/ImageMagick/ImageMagick6/commit/b0664d55a0a801489b92cfc96d28fd5dde5932cd)
- improve policy description [`06e3ecf`](https://github.com/ImageMagick/ImageMagick6/commit/06e3ecfe67aca216d5f37d51b0b8126ce61afc57)
- Group policy files together. [`d2780a3`](https://github.com/ImageMagick/ImageMagick6/commit/d2780a3a54950ebd152716ae7cb19c2b0f48f8c8)
- rename security policies [`2b6b365`](https://github.com/ImageMagick/ImageMagick6/commit/2b6b365d153c1a326d38a084f418be3a1c6ef42c)
- ... [`4f68772`](https://github.com/ImageMagick/ImageMagick6/commit/4f68772b48167aa4fcb1b66732820b76e4a1e3e4)
- fix HSL modulation when hue is 60 (https://github.com/ImageMagick/ImageMagick/issues/6602) [`624d04c`](https://github.com/ImageMagick/ImageMagick6/commit/624d04c39a9dc6a9eabfeb5315184fa0010b01d5)
- limit the number of unit test threads [`40a39e6`](https://github.com/ImageMagick/ImageMagick6/commit/40a39e60ac02ce6db988f7ef6eafd06788a5fe21)
- improve security policy documentation [`41f13a7`](https://github.com/ImageMagick/ImageMagick6/commit/41f13a7277705b618ddbd930a8a1bf460690a056)
- account for extra bytes at end of a DICOM image (https://github.com/ImageMagick/ImageMagick/issues/6566) [`093e1db`](https://github.com/ImageMagick/ImageMagick6/commit/093e1db7fc9d8a3ef0b12c9665f4f07a0a24eac7)
- comparison of integers of different signs [`e8eef8c`](https://github.com/ImageMagick/ImageMagick6/commit/e8eef8ca18b82e5ebc16c673f488414becd1738f)
- add missing typecast [`0304430`](https://github.com/ImageMagick/ImageMagick6/commit/0304430e4c91fe0af11365bb46c15b182c2fced6)
- improved C++ support [`a854348`](https://github.com/ImageMagick/ImageMagick6/commit/a85434889d558c86e5d91b23f9b6c598f9357ac7)
- eliminate compiler warning [`5437db8`](https://github.com/ImageMagick/ImageMagick6/commit/5437db89effb8e9f36acc376cf497c6927250c68)
- prevent a possible double link free [`65783a2`](https://github.com/ImageMagick/ImageMagick6/commit/65783a234b3d5cf18753915694ace311c25942de)
- cosmetic [`7b56bc1`](https://github.com/ImageMagick/ImageMagick6/commit/7b56bc18d0c64f35a650e0e39819f3281b7278f8)
- allow MPC images [`85fc29c`](https://github.com/ImageMagick/ImageMagick6/commit/85fc29cb9603937ac8338aa61bd12b631abfb9c5)
- improve CPU throttle check [`f4f1adf`](https://github.com/ImageMagick/ImageMagick6/commit/f4f1adff393bd8f5a79886ff2b4c4564f20fc4f9)
- some say BMP and TIFF images "web safe" [`b0288e3`](https://github.com/ImageMagick/ImageMagick6/commit/b0288e323a7ce38da8d591dd72decb3568bbe221)
- allow writing JSON images [`f997009`](https://github.com/ImageMagick/ImageMagick6/commit/f997009dd5eb83ac6f3146978a01919a1aab757b)
- latest autoconf automake updates [`12dbc46`](https://github.com/ImageMagick/ImageMagick6/commit/12dbc46382fce06e667788d6887db08f9e2bcff1)
- more transparent shadow [`6f1815b`](https://github.com/ImageMagick/ImageMagick6/commit/6f1815bf0f0e1d4d5c9ed03c008583bd01bf8ce6)
- prevent implode from blowing up (https://github.com/ImageMagick/ImageMagick/issues/6623) [`3183524`](https://github.com/ImageMagick/ImageMagick6/commit/3183524503fb3dc0431a119746d992d9905ca98a)
- doc update [`41e02a5`](https://github.com/ImageMagick/ImageMagick6/commit/41e02a5b17b3f64565839134197fe169a838dd12)
- check for cache offset boundaries [`c9988d0`](https://github.com/ImageMagick/ImageMagick6/commit/c9988d09df4daa322678e9e9eb0331eb75d33eac)
- eliminate compiler warning [`c5bc4b0`](https://github.com/ImageMagick/ImageMagick6/commit/c5bc4b0f85030395a6b2e34973ff90fc019d15bb)
- account for boundary condition [`cec3678`](https://github.com/ImageMagick/ImageMagick6/commit/cec3678dbec609548804ef4ed7a407595ef16582)
- update temporary path [`09e1e02`](https://github.com/ImageMagick/ImageMagick6/commit/09e1e02a7e950ab971082b05c70ffdbcfd56e529)
- read multi-line comments [`09306f8`](https://github.com/ImageMagick/ImageMagick6/commit/09306f8a3d3414c80a78c1dfe5fcafb3e13fbb06)
- cosmetic [`53c1d44`](https://github.com/ImageMagick/ImageMagick6/commit/53c1d449a4902a42c97fdb9f0a87d315ff4037ee)
- cosmetic [`b1181f5`](https://github.com/ImageMagick/ImageMagick6/commit/b1181f580e8a3a5aeafc1455786ac04bb014586d)
- support emedded images [`cca3a2c`](https://github.com/ImageMagick/ImageMagick6/commit/cca3a2cefea4ea38185ffbd0f5f516598c098c1c)
- support alpha mask [`1e67b4a`](https://github.com/ImageMagick/ImageMagick6/commit/1e67b4aa49b0abb0652e91fcffafdcae5b40e237)
- use virtual memory allocator [`4c43301`](https://github.com/ImageMagick/ImageMagick6/commit/4c433014b10e0772cf2a5d9ccdd1686a6eefbdc0)
- eliminate compiler warning [`101d01a`](https://github.com/ImageMagick/ImageMagick6/commit/101d01aa24988b70abe989242ff70ec3eb917381)
- detect math library under C++ [`1a52f3f`](https://github.com/ImageMagick/ImageMagick6/commit/1a52f3f2109503a2782cbc2a7cf178831c6d2e94)
- revert math library check [`4dde2a6`](https://github.com/ImageMagick/ImageMagick6/commit/4dde2a63ff40d6178bcd97b814f3299b50febaf6)
- add missing typecast [`5e2cb79`](https://github.com/ImageMagick/ImageMagick6/commit/5e2cb797a58bc030453d8daf6e30e9afcbb70e20)
- check for insufficient image data [`8fdaad4`](https://github.com/ImageMagick/ImageMagick6/commit/8fdaad484770ff5046dc77545ef54ae78551bfb9)
- initialize locale [`253b113`](https://github.com/ImageMagick/ImageMagick6/commit/253b113c7276208f75f4c7c5f3452d1b7137a6d9)
- include locale header file [`27feb50`](https://github.com/ImageMagick/ImageMagick6/commit/27feb5005fc135cec4d0216cccdf0eb02598dacc)
- latest docs [`d51992f`](https://github.com/ImageMagick/ImageMagick6/commit/d51992f9d58ea2ee4c30cd3e7d448867433afdfb)
- check for underflow [`c4050ee`](https://github.com/ImageMagick/ImageMagick6/commit/c4050ee431c6922be792da0aec214240d2ebbb2a)
- check for underflow [`9428275`](https://github.com/ImageMagick/ImageMagick6/commit/9428275e2e360381ed73fe26549bf53cec3f49ae)
- set initial pixel width/height based in INT_MAX [`fe40221`](https://github.com/ImageMagick/ImageMagick6/commit/fe40221dbd5c5906ab91131a75e70274e0c423be)
- improve exception message [`3b04052`](https://github.com/ImageMagick/ImageMagick6/commit/3b04052a7d99cb93c8dfc914ffc1efd5c5d41e49)
- use TIFF as our intermediate format to minimize distortion [`4f28c4a`](https://github.com/ImageMagick/ImageMagick6/commit/4f28c4a9e6d9cc727656f8cd05d1c38e35d569bd)
- support 10-bit JXR images [`a2ca136`](https://github.com/ImageMagick/ImageMagick6/commit/a2ca136861950cb908eff73103f255f0d4f9eb9e)
- support 10-bit JXR images [`a02bebc`](https://github.com/ImageMagick/ImageMagick6/commit/a02bebc32f93910b5b6015a0cc165cbdba1ecb1c)
- improved a bit [`463f390`](https://github.com/ImageMagick/ImageMagick6/commit/463f39093ebdddb9e003cf79b4d28705161a0996)
- revert [`49444d6`](https://github.com/ImageMagick/ImageMagick6/commit/49444d6263a27f14660076879d2eac705f74065f)
- release [`779b4ec`](https://github.com/ImageMagick/ImageMagick6/commit/779b4ecca12caad7a171861b601730e9ffa6a036)

## [6.9.12-93](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-92...6.9.12-93) - 2023-07-30

### Commits

- beta release [`b913dba`](https://github.com/ImageMagick/ImageMagick6/commit/b913dba39bbb1ee3bf99dca071fcb53c2930c4a3)
- enable entitiy substitution per local parser (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-v9p9-6pmh-r6rm) [`803444a`](https://github.com/ImageMagick/ImageMagick6/commit/803444acd3b0c0ca35201a9933fe2a9970b05bd6)
- The -fx option, no long applied twice (https://github.com/ImageMagick/ImageMagick/discussions/6518) [`30e149b`](https://github.com/ImageMagick/ImageMagick6/commit/30e149b6b9799302b34ac25ed20f52f35936997d)
- eliminate possible integer overflow [`d1ec14b`](https://github.com/ImageMagick/ImageMagick6/commit/d1ec14b9abc6d942cb18009e85f78548443094ab)
- post any potential vulnerabilities as a security advisory [`bdb25b9`](https://github.com/ImageMagick/ImageMagick6/commit/bdb25b97dee68b937add3bfe1db16d225aa55503)
- check for valid bits-per-pixel [`246fc38`](https://github.com/ImageMagick/ImageMagick6/commit/246fc3810ae38dcae88ff64a9538a65dd23b9936)
- release [`201ff6d`](https://github.com/ImageMagick/ImageMagick6/commit/201ff6df4d28c0035e5d280c25910afb60593579)

## [6.9.12-92](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-91...6.9.12-92) - 2023-07-22

### Commits

- beta release [`eaef997`](https://github.com/ImageMagick/ImageMagick6/commit/eaef997c19e71231fa20a4066392d56534779253)
- support abbreviations for RTL and LTR text direction [`9bcc50e`](https://github.com/ImageMagick/ImageMagick6/commit/9bcc50e2a4dee3f943aed78eab21a58fc79cf1e8)
- note y_advance, implement top-to-bottom in the future [`6342c58`](https://github.com/ImageMagick/ImageMagick6/commit/6342c585c9425f223cddda0c169cf96a94668ec8)
- prep for top-to-bottom rendering of text [`01dc6b6`](https://github.com/ImageMagick/ImageMagick6/commit/01dc6b6d339039816d004215125508942f90c26f)
- check for possible IPTC overrun [`1ecea5c`](https://github.com/ImageMagick/ImageMagick6/commit/1ecea5c3524af3cef6c5d806861076be67be3f75)
- release [`021f572`](https://github.com/ImageMagick/ImageMagick6/commit/021f572822c980405862bf56ff10d0959b9fef88)

## [6.9.12-91](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-90...6.9.12-91) - 2023-07-16

### Commits

- beta release [`dbc3926`](https://github.com/ImageMagick/ImageMagick6/commit/dbc3926185b9b5481bdfeda2f8e0924f3efd162f)
- heap-buffer-overflow in ImageMagick &lt;= 7.1.1-12, contributed by Hardik shah of Vehere (Dawn Treaders team) [`0d00400`](https://github.com/ImageMagick/ImageMagick6/commit/0d00400727170b0540a355a1bc52787bc7bcdea5)
- correct type of return value for TIFFReadTile and added more checks [`5c03062`](https://github.com/ImageMagick/ImageMagick6/commit/5c0306243f6b5d42951b1312eed4ec4edda9670d)
- memory library with reduced synchronization overhead [`923cfee`](https://github.com/ImageMagick/ImageMagick6/commit/923cfeeab2e5820101fc4d8fe2f20e7174a3f5f6)
- correct declarations [`96526d1`](https://github.com/ImageMagick/ImageMagick6/commit/96526d1bdaf86861de969fae2a1c0a49a6c7a58a)
- cosmetic [`00125d2`](https://github.com/ImageMagick/ImageMagick6/commit/00125d225f1deac3c51f8cb57cdb157e27d1e2ed)
- check for insufficient image data in file [`b9eeb1a`](https://github.com/ImageMagick/ImageMagick6/commit/b9eeb1aa064f1a0587183d336185ea815f0759e9)
- silence unsigned overflow [`76c262f`](https://github.com/ImageMagick/ImageMagick6/commit/76c262f132eeb00c080f555dfd40a22a415a791d)
- https://github.com/ImageMagick/ImageMagick/issues/6476 [`04d7e66`](https://github.com/ImageMagick/ImageMagick6/commit/04d7e669ceebbc7b04ad820446a355e7ceada189)
- preferred unwinding order [`aa47fa5`](https://github.com/ImageMagick/ImageMagick6/commit/aa47fa5c546d8f5023d15e4419c87b24d2eb17ae)
- Change the default devcontainer to a security container. [`068a78c`](https://github.com/ImageMagick/ImageMagick6/commit/068a78ce96890a4d09b9d1f817fd809b08462712)
- Fix Dockerfile. [`a9f0a19`](https://github.com/ImageMagick/ImageMagick6/commit/a9f0a1961fd86512ee824d0bdeabc4915deb1697)
- Corrected paths. [`078be2e`](https://github.com/ImageMagick/ImageMagick6/commit/078be2ef8ec1fec26cd2eda157cf601c0bc530bd)
- Corrected flags and improved Dockerfile. [`cd16a44`](https://github.com/ImageMagick/ImageMagick6/commit/cd16a443b0418a41b5a3611cece12b9d5c7cf6e7)
- Fixed memory leak. [`c90e79b`](https://github.com/ImageMagick/ImageMagick6/commit/c90e79b3b22fec309cab55af2ee606f71b027b12)
- Fixed possible memory leak. [`24a88a9`](https://github.com/ImageMagick/ImageMagick6/commit/24a88a922df011830dde8329825b6ded73209db8)
- release [`3d0f45a`](https://github.com/ImageMagick/ImageMagick6/commit/3d0f45a2af79d483aae3beab9b3be2401064ba5a)

## [6.9.12-90](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-89...6.9.12-90) - 2023-06-25

### Merged

- Fix the max memory request initial value in memory.c and comparison in jpeg.c [`#251`](https://github.com/ImageMagick/ImageMagick6/pull/251)

### Fixed

- Also check image-&gt;exception to resolve #213. [`#213`](https://github.com/ImageMagick/ImageMagick6/issues/213)

### Commits

- beta release [`81042af`](https://github.com/ImageMagick/ImageMagick6/commit/81042afd7ba3f966611afd9911e1256c27835d26)
- default colorspace is xyY and HSB [`f784d2b`](https://github.com/ImageMagick/ImageMagick6/commit/f784d2be2675033e7358ad9d303c1a689390ff0f)
- check geometry boundaries [`fa0461e`](https://github.com/ImageMagick/ImageMagick6/commit/fa0461e2ba87f5977ee6fe0665f8050dd9b27071)
- eliminate uninitalized value [`9385e02`](https://github.com/ImageMagick/ImageMagick6/commit/9385e025cbbac19ad817b40d8a378ce1f423e7d2)
- reject invalid BMP image @ https://github.com/ImageMagick/ImageMagick/issues/6393 [`55cc408`](https://github.com/ImageMagick/ImageMagick6/commit/55cc4083f3728d55251f1f44a9277c39c4044f77)
- support -define ptif:pyramid define [`a9a8770`](https://github.com/ImageMagick/ImageMagick6/commit/a9a87701f1cb8a5fbdd24ce2b67808932589c04b)
- https://github.com/ImageMagick/ImageMagick/discussions/6399 [`9a1713e`](https://github.com/ImageMagick/ImageMagick6/commit/9a1713ea565cc6d2ea8c8c424d3035aa3ed5652e)
- move OMP inside conditional [`e8ec2d8`](https://github.com/ImageMagick/ImageMagick6/commit/e8ec2d86c8c94049e17c32d3ebe6ca1324e047d5)
- fix build issue [`d0fe016`](https://github.com/ImageMagick/ImageMagick6/commit/d0fe016ae708398c339910702872583814888744)
- ... [`9321dd0`](https://github.com/ImageMagick/ImageMagick6/commit/9321dd04436e08a2a4f9efb7de367fb2aacf9f63)
- check the precision of the alpha channel [`2b67c3f`](https://github.com/ImageMagick/ImageMagick6/commit/2b67c3f87d7c55b4a1dd42cc7b317d535ed0a561)
- use the correct macro instead [`06c822f`](https://github.com/ImageMagick/ImageMagick6/commit/06c822fcf3b49974f003ef297ffe48b47423a1b9)
- Turns out we already get the include from studio.h. [`cf7e12f`](https://github.com/ImageMagick/ImageMagick6/commit/cf7e12f447205ad6e2672ac5f69768c0529f9e24)
- Added missing check to test if the blob could be opened. [`708fd6a`](https://github.com/ImageMagick/ImageMagick6/commit/708fd6aa317128f19e440cb467f2271a854e680d)
- release [`d17abf5`](https://github.com/ImageMagick/ImageMagick6/commit/d17abf5099358516b1a1c8175a329559518a2f76)
- release [`f52c160`](https://github.com/ImageMagick/ImageMagick6/commit/f52c16075e8397f81f6cdaa402e387a68e939fcb)

## [6.9.12-89](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-88...6.9.12-89) - 2023-05-29

### Commits

- beta release [`953059b`](https://github.com/ImageMagick/ImageMagick6/commit/953059bfa3cc5ce54776fca0c962fc0038905cde)
- list compression options [`f0d85cb`](https://github.com/ImageMagick/ImageMagick6/commit/f0d85cb32442e27f180ad68b3576c31c5259a5c6)
- cosmetic [`38310e5`](https://github.com/ImageMagick/ImageMagick6/commit/38310e52a6982007bf4c7437ba8c8bc19742c0f0)
- ensure mutex is initialized [`af762be`](https://github.com/ImageMagick/ImageMagick6/commit/af762beb0ff0b3be87c6430ef14defc0afdfec2b)
- cosmetic [`bde668c`](https://github.com/ImageMagick/ImageMagick6/commit/bde668ca709e61d18cb6804022df65db05fbbd16)
- cosmetic [`457e5d8`](https://github.com/ImageMagick/ImageMagick6/commit/457e5d8739fe426ef7c3f0f2cfca2579ca595f74)
- eliminate compiler exception [`3222b97`](https://github.com/ImageMagick/ImageMagick6/commit/3222b978477d12925ceea6bef7c4bc1ec550a19d)
- eliminate compiler exception [`6982a64`](https://github.com/ImageMagick/ImageMagick6/commit/6982a644cb0a467f7bf5894a1c904bbf717a3355)
- make sure count is not equal to zero when reading TIFF fields [`eb20263`](https://github.com/ImageMagick/ImageMagick6/commit/eb202635e1c5aa756a567fc6cc560fdfbe270738)
- check colorspace before setting primaries [`bd040a0`](https://github.com/ImageMagick/ImageMagick6/commit/bd040a0b05612d380834b609092340764431b297)
- eliminate compiler exception [`9331fb3`](https://github.com/ImageMagick/ImageMagick6/commit/9331fb303ea8cf7c8278100d62c4ba598c4be184)
- eliminate compiler warning [`af6e090`](https://github.com/ImageMagick/ImageMagick6/commit/af6e090bafa6ce8fc6eca65b486f7de3746aca19)
- inherit exception (https://github.com/ImageMagick/ImageMagick6/issues/239) [`8018a11`](https://github.com/ImageMagick/ImageMagick6/commit/8018a11bee53ce6737dd863279be67f7d713bb96)
- Cosmetic. [`a130dbc`](https://github.com/ImageMagick/ImageMagick6/commit/a130dbcc4748f818b16f4f16f62ba5174afe6f5d)
- more robust implementation of video decoding/encoding [`8fdb81b`](https://github.com/ImageMagick/ImageMagick6/commit/8fdb81b3c551a37f41a6370fe7d1634406eb1cef)
- prevent possible integer overflow [`044a31a`](https://github.com/ImageMagick/ImageMagick6/commit/044a31ae75b08669c585ad0268d10af71697c281)
- release [`a8cd2a3`](https://github.com/ImageMagick/ImageMagick6/commit/a8cd2a3216ae889b52e26db825ca1bae022bd6d0)

## [6.9.12-88](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-87...6.9.12-88) - 2023-05-21

### Commits

- ... [`c3da0e4`](https://github.com/ImageMagick/ImageMagick6/commit/c3da0e40d175ce9095ead9db1edbf6409bc3b3b7)
- Use same logic as in ImageMagick 7. [`0ca10a1`](https://github.com/ImageMagick/ImageMagick6/commit/0ca10a14ffcab82492708a4499d701afd8dd36a6)
- Mark argument as unused. [`3c16610`](https://github.com/ImageMagick/ImageMagick6/commit/3c166104de810dd1c83febdffd179f05f9c57406)
- possible RCE vulnerability (https://github.com/ImageMagick/ImageMagick/issues/6339) [`58bef03`](https://github.com/ImageMagick/ImageMagick6/commit/58bef0396a04e07aad650d1416af6b4e11da5740)
- properly cast double to size_t (https://github.com/ImageMagick/ImageMagick/issues/6341) [`133089f`](https://github.com/ImageMagick/ImageMagick6/commit/133089f716f23ce0b80d89ccc1fd680960235512)
- Fixed MYS2 build error. [`aa6d348`](https://github.com/ImageMagick/ImageMagick6/commit/aa6d34879f61543a46ff3736e08b61fc0b7d6f73)
- Reverted the patch of https://github.com/ImageMagick/ImageMagick/issues/6339. [`43daec8`](https://github.com/ImageMagick/ImageMagick6/commit/43daec8ed100cd68d4bf257721373a6473456391)
- add caution when enabling pipe support [`2a7b804`](https://github.com/ImageMagick/ImageMagick6/commit/2a7b80480e785626ecaae699eb21b6629a8a3131)
- bump beta version [`ccc6c03`](https://github.com/ImageMagick/ImageMagick6/commit/ccc6c0350cb8181e43cb6dca7176656bac92b707)
- conditional compile [`6fc3046`](https://github.com/ImageMagick/ImageMagick6/commit/6fc3046df7faacefb25f7a238982c62849640416)
- release [`e3e0b52`](https://github.com/ImageMagick/ImageMagick6/commit/e3e0b52cc0790c88525b36bae3f9404b2a11d37f)

## [6.9.12-87](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-86...6.9.12-87) - 2023-05-14

### Commits

- beta release [`f9db3e3`](https://github.com/ImageMagick/ImageMagick6/commit/f9db3e392f69a7c14218296d98dbd016b2892eb8)
- check for stdint.h header file [`ed8b9da`](https://github.com/ImageMagick/ImageMagick6/commit/ed8b9da26070f2a09625859a2d50d3708afc428f)
- get the width of the main channel [`6c3b244`](https://github.com/ImageMagick/ImageMagick6/commit/6c3b2446f77a926ac606df4870b402059a4b8ce5)
- revert [`bc907f8`](https://github.com/ImageMagick/ImageMagick6/commit/bc907f8755faa344db07fbfff4a8fdf1f54bf838)
- sync with IMv7 [`89c4e96`](https://github.com/ImageMagick/ImageMagick6/commit/89c4e963f1ff3d02d61fffd80195664e54d1fd83)
- log gamma [`80accea`](https://github.com/ImageMagick/ImageMagick6/commit/80acceae72c965af44f60f17df84f0d5c1fd4bbd)
- don't default grayscale to paletted for PNG (https://github.com/ImageMagick/ImageMagick/issues/6314) [`5535e1e`](https://github.com/ImageMagick/ImageMagick6/commit/5535e1ed8ecde5ca013ed042d3c311ed5d49e261)
- release [`53fdc5d`](https://github.com/ImageMagick/ImageMagick6/commit/53fdc5d388180492ea8bd5b5ff013e414354db18)

## [6.9.12-86](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-85...6.9.12-86) - 2023-04-22

### Commits

- beta release [`d056e7d`](https://github.com/ImageMagick/ImageMagick6/commit/d056e7de327c4a64fe257bb1dda182c37ea63366)
- Added checks to make sure all bytes were read. [`fa048a3`](https://github.com/ImageMagick/ImageMagick6/commit/fa048a347a447d075e3904214dcce80c781a496a)
- correct divisor [`55c5bfb`](https://github.com/ImageMagick/ImageMagick6/commit/55c5bfbb06d7e4cca3dde9440fa4291dfe4be3de)
- validate pixel offset [`24ed664`](https://github.com/ImageMagick/ImageMagick6/commit/24ed66478cfa009d62032934d562764ff02d76e1)
- release [`984daa2`](https://github.com/ImageMagick/ImageMagick6/commit/984daa26d4a022697d402b0f8aa58ab32453d745)

## [6.9.12-85](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-84...6.9.12-85) - 2023-04-16

### Commits

- beta release [`62d65ad`](https://github.com/ImageMagick/ImageMagick6/commit/62d65ad5a8fab580a94d58c2b3805bd11972d2d4)
- Minor refactoring. [`90d7179`](https://github.com/ImageMagick/ImageMagick6/commit/90d71793fb763b02bf1a5162442d554d897e442f)
- account for extra samples [`7e4c992`](https://github.com/ImageMagick/ImageMagick6/commit/7e4c992f148afc5b28111e540921d5b6e4e38673)
- The quantum extent should also including the pad. [`2da5520`](https://github.com/ImageMagick/ImageMagick6/commit/2da5520c7df36e719ff853ff76b2991b8fc9f46f)
- Another improvement of calculating the size of the extent. [`49ccd7e`](https://github.com/ImageMagick/ImageMagick6/commit/49ccd7e62309dea3304a0c7ca200794e727502a2)
- The padding is per pixel. [`e9f4c76`](https://github.com/ImageMagick/ImageMagick6/commit/e9f4c76a133e5342b8c43913d2117c5a6a2833b5)
- use the new API when available [`1cd456a`](https://github.com/ImageMagick/ImageMagick6/commit/1cd456a8b6dc64919aaa35745afced137208d821)
- don't cut off letters (https://github.com/ImageMagick/ImageMagick/issues/6221) [`e7ce537`](https://github.com/ImageMagick/ImageMagick6/commit/e7ce5376beafcbade74481d9dbc9bd62e7f2296c)
- theoretically a more intuitive brighness contrast algorithm (https://github.com/ImageMagick/ImageMagick/issues/6079) [`c9bf349`](https://github.com/ImageMagick/ImageMagick6/commit/c9bf349c313aa5529d77ccaa1434b2cfd0c64ed3)
- revert format hint (https://github.com/ImageMagick/ImageMagick/issues/6242) [`299fd34`](https://github.com/ImageMagick/ImageMagick6/commit/299fd3478d6538b42d402374e4e2add5994e4bea)
- identify correct format [`d31945e`](https://github.com/ImageMagick/ImageMagick6/commit/d31945e81f9c7ea6569e936f41a375a693064f47)
- revert [`3c24f8c`](https://github.com/ImageMagick/ImageMagick6/commit/3c24f8cead9ba0b7679bbf38cbd515fded23ba51)
- eliminate black outline when clipping (https://github.com/ImageMagick/ImageMagick/discussions/6226) [`222b2e2`](https://github.com/ImageMagick/ImageMagick6/commit/222b2e2c264013a0217f4505039f0f606cde868c)
- correct slope/intercept [`3f338bf`](https://github.com/ImageMagick/ImageMagick6/commit/3f338bf4b64275bb527fac86eb592b7c198e4911)
- correct intercept [`3afc67e`](https://github.com/ImageMagick/ImageMagick6/commit/3afc67e742807fa80c37f7989eccc9c90408bfa7)
- eliminate compiler warnings [`96b27b4`](https://github.com/ImageMagick/ImageMagick6/commit/96b27b47cff7f2327d25cc79881d4e92b038c405)
- eliminate compiler warnings [`9c10890`](https://github.com/ImageMagick/ImageMagick6/commit/9c108901453f4ab38692cbbaf66b36e2d6305614)
- release [`4814167`](https://github.com/ImageMagick/ImageMagick6/commit/4814167fd6cb5dcb08f28dd42ddc20dc9882e777)
- release [`1938c61`](https://github.com/ImageMagick/ImageMagick6/commit/1938c614af6aa3ef9da6e8a8b1cd9cdd6f4e4c8c)
- beta release [`93016da`](https://github.com/ImageMagick/ImageMagick6/commit/93016da12e738b82f1405ca89a39845c1dfa81b2)
- if the image type is explicit, use the file extension if possible (https://github.com/ImageMagick/ImageMagick/issues/6242) [`cc11b8b`](https://github.com/ImageMagick/ImageMagick6/commit/cc11b8baba2ddfe4563a6acc6ee87fc327080c6a)
- Corrected implementation of NTRegistryKeyLookup (#204). [`39f6601`](https://github.com/ImageMagick/ImageMagick6/commit/39f66010d2f122ce9aff725b0633c1519394a735)
- add additional checks for casting double to size_t [`ca4b4c6`](https://github.com/ImageMagick/ImageMagick6/commit/ca4b4c6d3471ad2d19ccdf12a7380f0628e3ce77)
- eliminate compiler warnings [`3d18ead`](https://github.com/ImageMagick/ImageMagick6/commit/3d18ead196f19ba71c78080bcae1b9f41aa387c9)
- identify z component of chromaticity [`ba3c9fb`](https://github.com/ImageMagick/ImageMagick6/commit/ba3c9fb3d22fe0eed29a89cd8e72fbafd4cff444)
- Refactor code to make it more readable. [`132deb9`](https://github.com/ImageMagick/ImageMagick6/commit/132deb9175c6dd09b6753789a876eaf695d3e688)
- Also skip writing the exif/tiff resolution properties when the pHYs chunk is written. [`b5b3c7c`](https://github.com/ImageMagick/ImageMagick6/commit/b5b3c7c77d83977b54c966dbccc0ac0730f08f94)
- improved range checking [`0b8553c`](https://github.com/ImageMagick/ImageMagick6/commit/0b8553cd2042438dde215c7e8cd21e1d7307f813)
- Fixed various build errors. [`da8c0b2`](https://github.com/ImageMagick/ImageMagick6/commit/da8c0b219c5fcec572613e85489bac227dcb59fe)
- eliminate compiler exception [`6d61aca`](https://github.com/ImageMagick/ImageMagick6/commit/6d61acac835ba52ecb8d40f7f04f82226a3cacaf)
- separate raqm from complete text layout [`d60b32f`](https://github.com/ImageMagick/ImageMagick6/commit/d60b32fb82fdd59f92df484a7482636688943272)
- eliminate compiler exception [`e93132a`](https://github.com/ImageMagick/ImageMagick6/commit/e93132a43794fc937545b609fcf48c7e3c04a5fd)
- detect presence of alpha channel [`d49d6b2`](https://github.com/ImageMagick/ImageMagick6/commit/d49d6b227a128aa0f9b4b0f2e2c697d44ac6dc65)
- Fixed build. [`e59f2b3`](https://github.com/ImageMagick/ImageMagick6/commit/e59f2b3d07330357774dd86ef46e79cbe2afeaae)
- round crop width properly [`3a5e31d`](https://github.com/ImageMagick/ImageMagick6/commit/3a5e31d8906183ce74486456dda4f9eb8e0da4d0)
- release [`b73b185`](https://github.com/ImageMagick/ImageMagick6/commit/b73b18581307485066dbe58861f211422b2c3223)

## [6.9.12-84](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-83...6.9.12-84) - 2023-04-02

### Commits

- beta release [`519f510`](https://github.com/ImageMagick/ImageMagick6/commit/519f510150994c6890c360463f0fff4ff945009b)
- Use const string instead. [`2fb1217`](https://github.com/ImageMagick/ImageMagick6/commit/2fb1217ae670a0cc764c1a173deacfb837a3369e)
- conditional colormap [`f7d35d8`](https://github.com/ImageMagick/ImageMagick6/commit/f7d35d8ae56d7b7ea8eb70567c4fbff35839f72f)
- Enabled OpenMP in the portable build. [`b76a842`](https://github.com/ImageMagick/ImageMagick6/commit/b76a8421ac5472c488225d530947299324a32b23)
- enable near-lossless compression quality (https://github.com/ImageMagick/ImageMagick/discussions/6204) [`a0bd172`](https://github.com/ImageMagick/ImageMagick6/commit/a0bd1722c7e79c81b68418cafed904df673c3f34)
- uniform copyright [`a767442`](https://github.com/ImageMagick/ImageMagick6/commit/a76744230cb2b74a8d7b1a087fbb34b7ff75e680)
- sharper [`6ee3010`](https://github.com/ImageMagick/ImageMagick6/commit/6ee3010e880f7f7031d1c50188fc9addc1cf9e4e)
- Only write WriteResolutionResourceBlock when dpi is set. [`d95f105`](https://github.com/ImageMagick/ImageMagick6/commit/d95f105ff4b3cd86b887c49b943a8f99a134f7cc)
- Corrected length. [`371a75d`](https://github.com/ImageMagick/ImageMagick6/commit/371a75d3a3768813d441d03eb677100573de6858)
- possible heap buffer overflow (https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-35q2-86c7-9247) [`e30c693`](https://github.com/ImageMagick/ImageMagick6/commit/e30c693b37c3b41723f1469d1226a2c814ca443d)
- cosmetic [`499b59d`](https://github.com/ImageMagick/ImageMagick6/commit/499b59d046ed7860a813ef1fa6fa78ebc10952e7)
- multiply strip size by # of samples [`b5c7565`](https://github.com/ImageMagick/ImageMagick6/commit/b5c7565f3a3aa5a50be4067b1388cbb5d1ea2800)
- release [`0731a37`](https://github.com/ImageMagick/ImageMagick6/commit/0731a3791fc3e270abf8b9209e2402a30518db04)

## [6.9.12-83](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-82...6.9.12-83) - 2023-03-26

### Commits

- beta release [`58beb73`](https://github.com/ImageMagick/ImageMagick6/commit/58beb7316569f896aaa1418e7419bc80412b3eef)
- offset to x1 for west gravity (#https://github.com/ImageMagick/ImageMagick/issues/6163) [`1211145`](https://github.com/ImageMagick/ImageMagick6/commit/121114551d92842679868e069853ce5f6255c0d3)
- optimization [`c2a9773`](https://github.com/ImageMagick/ImageMagick6/commit/c2a977370e4ee5b47cbdb9802ab723689de24568)
- MVG must be explicit [`aeb1e5e`](https://github.com/ImageMagick/ImageMagick6/commit/aeb1e5e73dc72980ee24d36e78837d29ab5f58b6)
- enable left bearing offset for undefined and west gravities [`a6cec4f`](https://github.com/ImageMagick/ImageMagick6/commit/a6cec4f034aa6192e0cf5626f979ce0ebe089594)
- eliminate memory leak when writing the JPS image format [`89c4b1f`](https://github.com/ImageMagick/ImageMagick6/commit/89c4b1f454b71a12c0155c31a6841572fdcd8d6b)
- release [`7406afe`](https://github.com/ImageMagick/ImageMagick6/commit/7406afeefdc94c77ebf497b7f5453a21af315d87)
- fix compiler exception [`6569223`](https://github.com/ImageMagick/ImageMagick6/commit/65692230ba98b5735b911565682010afc67c769f)
- module is a reserved work in C++ (20) [`49c6579`](https://github.com/ImageMagick/ImageMagick6/commit/49c6579c87acfc8630471c6f5abe6117e015d42a)
- release [`5036aa9`](https://github.com/ImageMagick/ImageMagick6/commit/5036aa9ebbe83e3b6f0402e9f3a66c70126c8655)

## [6.9.12-82](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-81...6.9.12-82) - 2023-03-18

### Commits

- beta release [`708c453`](https://github.com/ImageMagick/ImageMagick6/commit/708c453fd0dbb4c181f16088972273c42d7c62a0)
- improve default fatal exception handler [`e8e4389`](https://github.com/ImageMagick/ImageMagick6/commit/e8e43891405b8a54df9cd61ed1e4f5d0bb0be063)
- improve locale exception handling [`1a76965`](https://github.com/ImageMagick/ImageMagick6/commit/1a76965aaf6fd8b2547b7760e2cb0bc61281f3f6)
- terminate loop on page sentinel (#https://github.com/ImageMagick/ImageMagick/issues/6158) [`15c5b01`](https://github.com/ImageMagick/ImageMagick6/commit/15c5b01124557ccca9a619bd435d91ecd73659d3)
- optimization [`ee78ae5`](https://github.com/ImageMagick/ImageMagick6/commit/ee78ae5faaed4636d9ade7f9f0f2f7854bc422a3)
- Update SECURITY.md [`7c881de`](https://github.com/ImageMagick/ImageMagick6/commit/7c881de3dae99f88ae74a4ec85de135190326cbb)
- call SetUnhandledExceptionFilter() in utilities rather than the MagickCore API [`11ceaf0`](https://github.com/ImageMagick/ImageMagick6/commit/11ceaf053ea65a1d2846c7fddafc25c16ce9618d)
- Fixed build. [`9df4c7f`](https://github.com/ImageMagick/ImageMagick6/commit/9df4c7f3ebc68ab81cdc28018cd636e5d06a7990)
- accomodate UTF-8 image file names [`ab93a0b`](https://github.com/ImageMagick/ImageMagick6/commit/ab93a0bb8015b91ef5b51880393b119c534bcc98)
- Newer versions of libtiff require the field_name to be set so we set it to a static dummy string. [`440b988`](https://github.com/ImageMagick/ImageMagick6/commit/440b9882e0e6bcd547942fa4410871f83fb0c51b)
- Removed const. [`5bad64f`](https://github.com/ImageMagick/ImageMagick6/commit/5bad64f99a9ad7ffd34cdf7e962eea37c01a823f)
- beta release [`e389f90`](https://github.com/ImageMagick/ImageMagick6/commit/e389f90499e309cd9051aafab1e5982018050f09)
- release [`04a0e3a`](https://github.com/ImageMagick/ImageMagick6/commit/04a0e3ad18967440c5e4f73e5bda3f867af9c274)

## [6.9.12-81](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-80...6.9.12-81) - 2023-03-11

### Commits

- beta release [`fd996c6`](https://github.com/ImageMagick/ImageMagick6/commit/fd996c61bc7213535026e61aced30205d3554618)
- MagickWandTerminus calls MagickCoreTermines so we don't need to call both of them. [`0cc37c4`](https://github.com/ImageMagick/ImageMagick6/commit/0cc37c450953b3305413da4ae32f9d6cd4d4d6c8)
- Call MagickWandTerminus instead of MagickCoreTerminus. [`42c64e1`](https://github.com/ImageMagick/ImageMagick6/commit/42c64e12221fa19cf07eb31e4b1c47a7dfc95a85)
- release [`6d2ffaf`](https://github.com/ImageMagick/ImageMagick6/commit/6d2ffaff5a03e11c30026f4b7782d6de2666eaad)

## [6.9.12-80](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-79...6.9.12-80) - 2023-03-09

### Commits

- release [`6614dfa`](https://github.com/ImageMagick/ImageMagick6/commit/6614dfa0002158a40bacd9887a5089fd7fedcb06)
- release [`037e2db`](https://github.com/ImageMagick/ImageMagick6/commit/037e2dbc7bb241bb19b48b776eb5760680e42605)

## [6.9.12-79](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-78...6.9.12-79) - 2023-03-09

### Commits

- beta release [`b396ff0`](https://github.com/ImageMagick/ImageMagick6/commit/b396ff0282ed5fefb55a675b63c5d48fa448d83f)
- PNG compression filters range from 0-5 [`7b955d7`](https://github.com/ImageMagick/ImageMagick6/commit/7b955d7c4d5ef8d1081b9297d7dba57a27330682)
- release [`0ed4c1c`](https://github.com/ImageMagick/ImageMagick6/commit/0ed4c1c48d84842d2ba044e602d292702ad4b9ac)

## [6.9.12-78](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-77...6.9.12-78) - 2023-03-08

### Commits

- beta release [`59eb784`](https://github.com/ImageMagick/ImageMagick6/commit/59eb78450cfa6374a1f2f0b3387ab5b41d045a43)
- correct RLE unpack algorithm [`26bf171`](https://github.com/ImageMagick/ImageMagick6/commit/26bf1714ca6bd9013ae5d71a6ab477f0b26b579b)
- Fixed build. [`39145b7`](https://github.com/ImageMagick/ImageMagick6/commit/39145b7b8211d9291b5cdf01a199afc18b21200a)
- properly detect an extra samples alpha channel (https://github.com/ImageMagick/ImageMagick/issues/6058) [`9cf9fe2`](https://github.com/ImageMagick/ImageMagick6/commit/9cf9fe2c66666473e44c11ebdc83931b3b5c3ae2)
- Added missing check to prevent a possible segfault. [`1c44066`](https://github.com/ImageMagick/ImageMagick6/commit/1c44066017868f415cb199c61faf431cc7b2cc9f)
- detect RLE error [`6d66808`](https://github.com/ImageMagick/ImageMagick6/commit/6d668080271196b27359152618438a596fb91740)
- ... [`74e06a8`](https://github.com/ImageMagick/ImageMagick6/commit/74e06a878d297644ea7d46f25275d8c7debabaa7)
- check for negative LUT lookup (https://github.com/ImageMagick/ImageMagick/issues/6070) [`f560fc2`](https://github.com/ImageMagick/ImageMagick6/commit/f560fc2444497f62c9b50cf6314f31fd148b381e)
- Fixed build. [`723af4c`](https://github.com/ImageMagick/ImageMagick6/commit/723af4c3711c6ee37e35a6bf120505de03fc4ddd)
- set font with MAGICK_FONT environment variable [`382281f`](https://github.com/ImageMagick/ImageMagick6/commit/382281f68c6a84f910b3ad8b75dd42743ce3109f)
- valid compression filters are 0 through 9 (https://github.com/ImageMagick/ImageMagick/discussions/6108) [`08e6df4`](https://github.com/ImageMagick/ImageMagick6/commit/08e6df458745bbbb4d256d224546a4738b56a4cb)
- site: fix typo for compare [`a766b33`](https://github.com/ImageMagick/ImageMagick6/commit/a766b33654bdeee510d7392c9dd2b3413ec514cb)
- clone latest documentation [`86a0542`](https://github.com/ImageMagick/ImageMagick6/commit/86a05422d9cce5d3bb66bc8a637a55f246fc8097)
- identify a default font [`8a9176a`](https://github.com/ImageMagick/ImageMagick6/commit/8a9176a52edf81e3f5f197e2ddfb0cc682c9039b)
- Also include optional libraries, incompatible licenses and deprecated code in the daily Windows build. [`1d4c95c`](https://github.com/ImageMagick/ImageMagick6/commit/1d4c95c5a7e7d244b072720645c72c2a77b1ae9b)
- do not permit MVG coder from rendering SVG/MSVG images [`9f0cd40`](https://github.com/ImageMagick/ImageMagick6/commit/9f0cd40be253b6c4b189d9853c3c7eae811a8f6b)
- recursion detection [`75b9ede`](https://github.com/ImageMagick/ImageMagick6/commit/75b9ede7874c50ecb2fc3aa1de29bc769c2e8d31)
- recursion detection framework [`e8c0090`](https://github.com/ImageMagick/ImageMagick6/commit/e8c0090c6d2df7b1553053dca2008e96724204bf)
- recursion detection framework [`060660b`](https://github.com/ImageMagick/ImageMagick6/commit/060660bf45e0771cf0431e5c2749aa51fabf23f8)
- recursion detection [`706d381`](https://github.com/ImageMagick/ImageMagick6/commit/706d381b7eb79927d328c96f7b7faab5dc109368)
- Restore the missing bracket. [`999ee5b`](https://github.com/ImageMagick/ImageMagick6/commit/999ee5b556cf51e8dc84a2fa9b318241c9a6b081)
- recursion detection fail [`1485a4c`](https://github.com/ImageMagick/ImageMagick6/commit/1485a4c2cba8ca32981016fa25e7a15ef84f06f6)
- do not composite SVG to avoid possible recursion [`75aac79`](https://github.com/ImageMagick/ImageMagick6/commit/75aac79108af0c0b0d7fc88b1f09c340b0d62c85)
- release [`41c2222`](https://github.com/ImageMagick/ImageMagick6/commit/41c22229c74587ed0c3c1a74c699b7653959936f)

## [6.9.12-77](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-76...6.9.12-77) - 2023-02-12

### Commits

- beta release [`32913d3`](https://github.com/ImageMagick/ImageMagick6/commit/32913d3aa5c48e13ca703d5e182f0b7413f933a4)
- beta release [`e92bf1a`](https://github.com/ImageMagick/ImageMagick6/commit/e92bf1a83a36eb207465a237d9508138f0423606)
- support filenames with embedded characters (https://github.com/ImageMagick/ImageMagick/issues/6040) [`a39d02e`](https://github.com/ImageMagick/ImageMagick6/commit/a39d02ef700e60419dfdbbc5a0c29cc39184a5e8)
- typecast to unsigned short [`0dd906a`](https://github.com/ImageMagick/ImageMagick6/commit/0dd906a6938bc6e1d1947463cf830d9919c3ffe2)
- cast from char to short [`3bec9a5`](https://github.com/ImageMagick/ImageMagick6/commit/3bec9a592a8c57663e7e48cc1c954b6226cdc7ca)
- Fix EOI marker detection for Exif [`7b7082d`](https://github.com/ImageMagick/ImageMagick6/commit/7b7082d077211e598c3d8bd5725ccbe4673c3fff)
- improve bounds checking [`c8ab721`](https://github.com/ImageMagick/ImageMagick6/commit/c8ab721897b2dbe11ee9643d87ca57091dd04ac4)
- handle undefined EXIF tag (https://github.com/ImageMagick/ImageMagick/issues/6052) [`0f94c92`](https://github.com/ImageMagick/ImageMagick6/commit/0f94c925ca485817229baac754c1f28920fd1d67)
- eliminate compiler warnings [`c8a10ad`](https://github.com/ImageMagick/ImageMagick6/commit/c8a10adfe864fe26164b1490fef34681ef87a32f)
- release [`d863170`](https://github.com/ImageMagick/ImageMagick6/commit/d8631703f925b5ecba4f7735b82c2395292fd1cc)

## [6.9.12-76](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-75...6.9.12-76) - 2023-02-05

### Commits

- beta release [`59c25fd`](https://github.com/ImageMagick/ImageMagick6/commit/59c25fdc011a9ba3c79dd6cb9f42556816e86992)
- fix copyright [`710511f`](https://github.com/ImageMagick/ImageMagick6/commit/710511ff1dda1e2b21dc130114b277be6a4d4e58)
- Corrected the seek implementation (https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=55325). [`21a1784`](https://github.com/ImageMagick/ImageMagick6/commit/21a1784826beff8ab15fe67ca1c7c9fdb062ae1a)
- add support for -list pagesize [`924e07d`](https://github.com/ImageMagick/ImageMagick6/commit/924e07dd1e8b05f617cd3232f600085f54a93cf9)
- Disable LOSSLESS_SUPPORTED checks for libjpeg turbo because they break with their latest code. [`35e05cb`](https://github.com/ImageMagick/ImageMagick6/commit/35e05cb79aabc110c2579643972f8228b1fdd6e4)
- disable setting profile:&lt;filename&gt; property as it is a security risk [`222845f`](https://github.com/ImageMagick/ImageMagick6/commit/222845f6a0848c1e1c567bb1618617e786523bb2)
- eliminate compiler warning [`87d719c`](https://github.com/ImageMagick/ImageMagick6/commit/87d719c194cc9356cdcf5df578bbea25582a290c)
- revert [`23bf431`](https://github.com/ImageMagick/ImageMagick6/commit/23bf43133d5fc525afafdc47398cd92b3b68797d)
- move `-set profile` handler to CLI [`d77c01e`](https://github.com/ImageMagick/ImageMagick6/commit/d77c01e560e973177feed4915ffd7dd1a45fd763)
- add a null byte to the iTXt chunk [`c0c2725`](https://github.com/ImageMagick/ImageMagick6/commit/c0c27250d486b4b0e3bb4f3a6e4229c114477e09)
- support GIMP 2.10+ image files [`a06cfd9`](https://github.com/ImageMagick/ImageMagick6/commit/a06cfd9676f0f7a73df2a29c4d2dfa0f7db0b2fd)
- enforce path-policy when convert a file to a string [`0396815`](https://github.com/ImageMagick/ImageMagick6/commit/0396815fa661d4b98fbb5060b253ae0000aa3e45)
- eliminate compiler warning [`48b46bc`](https://github.com/ImageMagick/ImageMagick6/commit/48b46bc91301b7206bfd4126a459984bd6abe3d4)
- Whitespace. [`86b2f4d`](https://github.com/ImageMagick/ImageMagick6/commit/86b2f4d1de4b6560df37253d1156fcdf3dc8567c)
- remove redundant path policy check [`591e29f`](https://github.com/ImageMagick/ImageMagick6/commit/591e29f0d4c30691c600089bf43249807ec1307b)
- revert [`1c5c8e9`](https://github.com/ImageMagick/ImageMagick6/commit/1c5c8e9a112f6903723f3e436dab14e32ef32abf)
- cosmetic [`3ad2466`](https://github.com/ImageMagick/ImageMagick6/commit/3ad24669727e0bf8bdbbfec429edc66d577db3d4)
- allow SI units with --with-cache configure option [`c987faa`](https://github.com/ImageMagick/ImageMagick6/commit/c987faace29320238d93279d476fafbec60ced96)
- latest automake updates [`016a68d`](https://github.com/ImageMagick/ImageMagick6/commit/016a68da5342ad4b910d9193b2e10a4d8bd5d806)
- latest automake updates [`c508528`](https://github.com/ImageMagick/ImageMagick6/commit/c50852840364b90e4b63da6aab35aa7b82f40bc2)
- eliminate unterminated macro [`b7c7b85`](https://github.com/ImageMagick/ImageMagick6/commit/b7c7b859c579d9c3815ab2fdf2b71a68b066c795)
- cosmetic [`9ea1450`](https://github.com/ImageMagick/ImageMagick6/commit/9ea1450f5210a17f9ae3b24707e08a06ff989ebd)
- Don't use container when creating ChangeLog.md [`465cec6`](https://github.com/ImageMagick/ImageMagick6/commit/465cec6177d7fe7d06c288cfce3524c0cc68f70c)
- improve decompression errors [`1024e92`](https://github.com/ImageMagick/ImageMagick6/commit/1024e92fc5c48734084b01cbf555ffdfb90825ee)
- release [`d67214a`](https://github.com/ImageMagick/ImageMagick6/commit/d67214a9972bba4b3fc9df5ffbd1a481919bd8da)

## [6.9.12-75](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-74...6.9.12-75) - 2023-01-29

### Commits

- beta release [`378756d`](https://github.com/ImageMagick/ImageMagick6/commit/378756d8fe0e18ff62c42c223e0d4f5e17df096b)
- Corrected typo and use if instead of if defined. [`fd5a305`](https://github.com/ImageMagick/ImageMagick6/commit/fd5a3057668145de0ce62a9ffb12ce83cad093b8)
- release [`e4db044`](https://github.com/ImageMagick/ImageMagick6/commit/e4db044175389d6ca37249a1891f3d7b726a895c)

## [6.9.12-74](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-73...6.9.12-74) - 2023-01-28

### Commits

- beta release [`a3b0625`](https://github.com/ImageMagick/ImageMagick6/commit/a3b062524ed5cb8af12c116f7acb3b3d998c469b)
- initialize RLE pixels [`5693f20`](https://github.com/ImageMagick/ImageMagick6/commit/5693f20ad4b486a5c7ea4bf8a77e5049dfbc2c24)
- Replace tabs with spaces. [`a364a0e`](https://github.com/ImageMagick/ImageMagick6/commit/a364a0ed8f7ad4ad4a7e6fcad4330822c81e8ec6)
- wrong byte order [`f0c64eb`](https://github.com/ImageMagick/ImageMagick6/commit/f0c64ebc77b7b13b00788cc7fb7d7e803d18c83a)
- only support WPG postscript embedded images [`3ef877f`](https://github.com/ImageMagick/ImageMagick6/commit/3ef877f78c3f3e868707987b8575c36d0e4f18cf)
- SETJMP_IS_THREAD_SAFE symbol requires namespace prefix (https://github.com/ImageMagick/ImageMagick/discussions/4123) [`2d0250e`](https://github.com/ImageMagick/ImageMagick6/commit/2d0250ef8a245d36d40cab68d24d77e430f7d1d1)
- add MAGICKCORE prefix [`9a920f0`](https://github.com/ImageMagick/ImageMagick6/commit/9a920f024c185d185583d78a50b48a9506a6ba04)
- add MAGICKCORE namespace prefix [`a29febc`](https://github.com/ImageMagick/ImageMagick6/commit/a29febc2278cb4f1a0ebaaf7b9a58b9be70deef4)
- remedy uninitialized value [`bdb8819`](https://github.com/ImageMagick/ImageMagick6/commit/bdb8819aabc33844ae041a0237bbb262f0279df4)
- permit setting colormap with empty pixel cache [`25d201d`](https://github.com/ImageMagick/ImageMagick6/commit/25d201d1320acd67b865fe0e6c181bdd3a9c6831)
- ensure code will compile with an ANSI-C compiler [`2c240b7`](https://github.com/ImageMagick/ImageMagick6/commit/2c240b7ab30f18f9a304ebcd63af07dd521c7458)
- cosmetic [`97db7a5`](https://github.com/ImageMagick/ImageMagick6/commit/97db7a57fef21408361134c525d12d853b7c07a9)
- improve support for PNG iTXt chunk [`3fa447f`](https://github.com/ImageMagick/ImageMagick6/commit/3fa447f9477a2bea8ae5b4ab0d918d35d88d0fb9)
- release [`3d0dc00`](https://github.com/ImageMagick/ImageMagick6/commit/3d0dc0054a0aaff48e77f095de1bc8b60f4656e4)
- Delay release. [`342d607`](https://github.com/ImageMagick/ImageMagick6/commit/342d607f8edd6626e915bfb592562f8e19185fcc)
- Corrected check for define. [`5c8a089`](https://github.com/ImageMagick/ImageMagick6/commit/5c8a0897527ef6eea64ec33b70e5401cf4b56c10)
- release [`cff0e48`](https://github.com/ImageMagick/ImageMagick6/commit/cff0e48a0562a05ded12c223a2b28898cc14ba92)
- release [`ee22c0a`](https://github.com/ImageMagick/ImageMagick6/commit/ee22c0a35e3a499170a53fef9daa7da35c21532a)
- update image signatures [`6e140de`](https://github.com/ImageMagick/ImageMagick6/commit/6e140de3dfaf1c88ad7ea0670c3ba87091d57a35)
- release [`4509b35`](https://github.com/ImageMagick/ImageMagick6/commit/4509b35bb1a692425e5d80da61760e0a09cc2a75)

## [6.9.12-73](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-72...6.9.12-73) - 2023-01-22

### Commits

- beta release [`4836de6`](https://github.com/ImageMagick/ImageMagick6/commit/4836de6c3167320fba188ee4594baafd41e624ff)
- beta release [`64085e4`](https://github.com/ImageMagick/ImageMagick6/commit/64085e4f58cf6cf9d2cc88cc00da9d7ccbac7ed0)
- cosmetic [`a502d4e`](https://github.com/ImageMagick/ImageMagick6/commit/a502d4e612fa7fd9fadc59a73058daabd572a9d5)
- eliminate uninitialised value (https://github.com/ImageMagick/ImageMagick/issues/5916) [`d826ae6`](https://github.com/ImageMagick/ImageMagick6/commit/d826ae64d336d30c0d2c0035e7ee924a719f6547)
- set image background color [`1081508`](https://github.com/ImageMagick/ImageMagick6/commit/10815081ba9d8b0dab3d1fd69c4d3f6adbc8d2f7)
- use define rather than constant [`ba8c549`](https://github.com/ImageMagick/ImageMagick6/commit/ba8c549478de97244ee0231b184a69e6044cc742)
- DCX limited to 1024 frames [`8e9ce89`](https://github.com/ImageMagick/ImageMagick6/commit/8e9ce896d2dd69af514e53cf49b593d0129ff71a)
- bounds check [`a66ac92`](https://github.com/ImageMagick/ImageMagick6/commit/a66ac922a1bbcbcd3971a1636e1912da163d14c4)
- initialize resolution [`7a03db5`](https://github.com/ImageMagick/ImageMagick6/commit/7a03db54319fc53ee4df3718703d948da6607d39)
- use define [`7f4dd8c`](https://github.com/ImageMagick/ImageMagick6/commit/7f4dd8c1cdf8cda38839b5a2d40589ae3e918c20)
- https://github.com/ImageMagick/ImageMagick/pull/5929 [`62f7e61`](https://github.com/ImageMagick/ImageMagick6/commit/62f7e61855f604cd4e176e08947e8716e523ac3e)
- Disable call to -coalesce inside the webp encoder to avoid duplicate coalescing [`7438dc4`](https://github.com/ImageMagick/ImageMagick6/commit/7438dc4eb774c08e227fbca46529eca72986b4ef)
- clone image list, leave coalescing to the user [`b4a43f2`](https://github.com/ImageMagick/ImageMagick6/commit/b4a43f2022c5f847ed53bbbe1403f81295fa082c)
- ignore .Z extention [`a08aeb3`](https://github.com/ImageMagick/ImageMagick6/commit/a08aeb322fd403538eee343a48271783b90dd6fc)
- read blob byte rather than short [`4f38788`](https://github.com/ImageMagick/ImageMagick6/commit/4f38788c5a5455f49ba95e89d92ef24246cfdb37)
- restore image file is there is an exception when reading (https://github.com/ImageMagick/ImageMagick/issues/5952) [`987dcdf`](https://github.com/ImageMagick/ImageMagick6/commit/987dcdf258a35a4b1f5d75918f8874685d6ce2f0)
- eliminate rare memory leak [`cb765ff`](https://github.com/ImageMagick/ImageMagick6/commit/cb765ff97640312eb2bbac9cf8a8add46a392aa8)
- cosmetic [`191d1c0`](https://github.com/ImageMagick/ImageMagick6/commit/191d1c0b9494cae0deed60d086da1d4a7a6bd39a)
- 1-bit images should be colormapped [`8679e6d`](https://github.com/ImageMagick/ImageMagick6/commit/8679e6d5fb7955f9ce2bb7e0977cca9319bcdd84)
- set SetImageOption() for -family option [`56f41a6`](https://github.com/ImageMagick/ImageMagick6/commit/56f41a63bc2de3b71fa6474b138009f88cfef2cb)
- save image orientiation [`ebbbe8e`](https://github.com/ImageMagick/ImageMagick6/commit/ebbbe8eedb40e313133430aca79fa6e211964498)
- Use xlink:href instead of href as suggested by snibgo. [`1439ece`](https://github.com/ImageMagick/ImageMagick6/commit/1439ecec80988aec46c5b3236104694d1ca333ad)
- cosmetic [`6a46672`](https://github.com/ImageMagick/ImageMagick6/commit/6a4667233d11c199b48fecef7788001853e52478)
- missing adjoin flag [`079f7a4`](https://github.com/ImageMagick/ImageMagick6/commit/079f7a44da2f5eb80afeb0e85f4482441ae90630)
- improve BMP error checking (https://github.com/ImageMagick/ImageMagick/issues/5980) [`6b1daae`](https://github.com/ImageMagick/ImageMagick6/commit/6b1daaeb7f79a4cde427289812b4e66cfbd1232b)
- support tga:perserve-orientation option [`ed771d3`](https://github.com/ImageMagick/ImageMagick6/commit/ed771d3f00a2835951871f768f6dd83c16547399)
- coorected initialization of flip_y variable [`2ed5282`](https://github.com/ImageMagick/ImageMagick6/commit/2ed5282de4848c2d667967f3b7948ca524fde48d)
- eliminate possible integer overflow [`1cc6184`](https://github.com/ImageMagick/ImageMagick6/commit/1cc6184bf1960a198323780d33121d1ded949dfa)
- support writing WPG images [`fabd043`](https://github.com/ImageMagick/ImageMagick6/commit/fabd0439f58a6c41cfdf5d701c068a7ced879ea8)
- remove extraneous parameter [`0ab0dd3`](https://github.com/ImageMagick/ImageMagick6/commit/0ab0dd303c1ad81ce12dbf0cf772576f8814719e)
- release [`7a5b323`](https://github.com/ImageMagick/ImageMagick6/commit/7a5b3238592160a48c801b2766b35afae0ddf76e)

## [6.9.12-72](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-71...6.9.12-72) - 2022-12-30

### Commits

- beta release [`850fb00`](https://github.com/ImageMagick/ImageMagick6/commit/850fb00d9296669fd31a7a234242eacc330fcbb3)
- respect the TIFF offset prefix (https://github.com/ImageMagick/ImageMagick/issues/5768) [`a45686d`](https://github.com/ImageMagick/ImageMagick6/commit/a45686d30fb5785d7f0cb8a0e8efdeb75eabfe08)
- slight optimization + cosmetic [`f559bbd`](https://github.com/ImageMagick/ImageMagick6/commit/f559bbdc6e76733c3d1a4b85197f728f77646042)
- remove spurious Exif namespace (https://github.com/ImageMagick/ImageMagick/issues/5768) [`a20d2d3`](https://github.com/ImageMagick/ImageMagick6/commit/a20d2d3d6ca1a2155f24884c126ac42346e1f924)
- release [`55ae040`](https://github.com/ImageMagick/ImageMagick6/commit/55ae040c3f3e89addbfab6408b179095618e49a8)

## [6.9.12-71](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-70...6.9.12-71) - 2022-12-28

### Commits

- beta release [`926e972`](https://github.com/ImageMagick/ImageMagick6/commit/926e972cceeb93415728c98883711b88bc59167a)
- Removed CHANGELOG.md [`bcf8fbd`](https://github.com/ImageMagick/ImageMagick6/commit/bcf8fbde2a1f38f41b1cb562882732f304cd1091)
- Disable shared build for xz. [`ce83eaa`](https://github.com/ImageMagick/ImageMagick6/commit/ce83eaa7c76c8ba707171cbca50bbf47223dff34)
- note those pesky NULL entities [`2e63ad9`](https://github.com/ImageMagick/ImageMagick6/commit/2e63ad94cffc1dd23004a6a41a66e38ea6cad23b)
- rework beta badge [`06642c3`](https://github.com/ImageMagick/ImageMagick6/commit/06642c31c999a36679ffe290929b1a1edb9fc579)
- set character encoding to UTF-8 [`46d0662`](https://github.com/ImageMagick/ImageMagick6/commit/46d06625e225ae4f99ceb63a86cdad4ae8151082)
- support hue colorspace quantization [`d67d59b`](https://github.com/ImageMagick/ImageMagick6/commit/d67d59b80c3bae43677559b117cef34b1d78e217)
- check for EOF [`f334a6f`](https://github.com/ImageMagick/ImageMagick6/commit/f334a6f10234d3d71b596981fb2d3f6dc72513e8)
- latest method signatures [`f2d8a00`](https://github.com/ImageMagick/ImageMagick6/commit/f2d8a00c09885a977b80f10003fac501d3178f87)
- inline method [`17f5dcf`](https://github.com/ImageMagick/ImageMagick6/commit/17f5dcf96d942455ed1920799effc64a16d3576d)
- account for TIFF offset in Exif profile [`f1953d5`](https://github.com/ImageMagick/ImageMagick6/commit/f1953d5f169974d98ff977dce53bf309bdd49e4a)
- release [`32a9cd1`](https://github.com/ImageMagick/ImageMagick6/commit/32a9cd10ed4d13f03ab304caa33304e5ff379dfa)
- release [`f97d790`](https://github.com/ImageMagick/ImageMagick6/commit/f97d79002454c62dd87469138f3e9269e87c8b55)

## [6.9.12-70](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-69...6.9.12-70) - 2022-12-17

### Commits

- beta release [`7ab57d5`](https://github.com/ImageMagick/ImageMagick6/commit/7ab57d516ed17f18a9cf92bc58dbb9f9d62c2d63)
- proper Exif profile handling in HEIC (https://github.com/ImageMagick/ImageMagick/issues/5647) [`d1a8d86`](https://github.com/ImageMagick/ImageMagick6/commit/d1a8d86a124651a1b26323a404e3af4b479f6b76)
- remove spurious exception argument [`2717613`](https://github.com/ImageMagick/ImageMagick6/commit/2717613c12d2503e9e4a2e91aa73e3b9c22a9d1a)
- cosmetic [`0ed7e15`](https://github.com/ImageMagick/ImageMagick6/commit/0ed7e153a56afa6c2f8cf8aac1d978117c226d1e)
- ... [`77d9eea`](https://github.com/ImageMagick/ImageMagick6/commit/77d9eeae68687f0343a19024d1b0abb5854836cb)
- ... [`6520c3f`](https://github.com/ImageMagick/ImageMagick6/commit/6520c3ff9d1c527bd2d8f34d9adbcf30be848b96)
- lastest documentation updates [`723884f`](https://github.com/ImageMagick/ImageMagick6/commit/723884fcf1d23008893bf3123891564595a56daf)
- lastest CSS updates [`509a279`](https://github.com/ImageMagick/ImageMagick6/commit/509a2791d17da1cb577ccfe83e520b70e8f92bea)
- release [`489d716`](https://github.com/ImageMagick/ImageMagick6/commit/489d716835b37e144d1c612969f425f47cb97643)
- release [`23f8e3f`](https://github.com/ImageMagick/ImageMagick6/commit/23f8e3fc084b9f8787fa6d38d6830db10f080125)

## [6.9.12-69](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-68...6.9.12-69) - 2022-12-10

### Commits

- beta release [`2c289b9`](https://github.com/ImageMagick/ImageMagick6/commit/2c289b93ca37888e34b4df05274d86f692282cac)
- Only write the gAMA chunk if the sRGB chunk is written too. However, write the gAMA chunk if gamma is not 1.0/2.2 and no sRGB chunk (https://github.com/ImageMagick/ImageMagick/issues/5850) [`6e952ab`](https://github.com/ImageMagick/ImageMagick6/commit/6e952abf8d5df8367982e036b6a5315c1e1b9b67)
- skip zero-length profiles [`d7563a6`](https://github.com/ImageMagick/ImageMagick6/commit/d7563a60eeb85e8a5afc4070cd254beedbe6855f)
- cosmetic [`e93d13c`](https://github.com/ImageMagick/ImageMagick6/commit/e93d13ca4c700b94eadf1cec428ae688bc730f6f)
- correct Image::compare documentation (https://github.com/ImageMagick/ImageMagick/discussions/5869) [`a707223`](https://github.com/ImageMagick/ImageMagick6/commit/a7072233fede1efd587212eb87a7de47a5087d27)
- support polling of image processing operation progress (https://github.com/ImageMagick/ImageMagick/discussions/5868) [`5f94001`](https://github.com/ImageMagick/ImageMagick6/commit/5f94001561c95b170f68c62365c921396abe250d)
- add checks for null tags when monitoring [`17a7dba`](https://github.com/ImageMagick/ImageMagick6/commit/17a7dba2e2d74c38b8c58ca53629fc8c08960cea)
- eliminate compiler warnings [`febfb42`](https://github.com/ImageMagick/ImageMagick6/commit/febfb42c958c69348a52139e4439662bb58f34b0)
- remove spurious file offset check [`f6213af`](https://github.com/ImageMagick/ImageMagick6/commit/f6213afaa7fb8d71e89e69b4c69d9bf1d5c84e2c)
- release [`370954d`](https://github.com/ImageMagick/ImageMagick6/commit/370954db753ebc771584a32cfc12f8bd7869b446)

## [6.9.12-68](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-67...6.9.12-68) - 2022-12-04

### Commits

- beta release [`d961654`](https://github.com/ImageMagick/ImageMagick6/commit/d9616546f5acecd284074b2f70a46f4284a076f5)
- https://github.com/ImageMagick/ImageMagick/discussions/5718 [`fa7d8a2`](https://github.com/ImageMagick/ImageMagick6/commit/fa7d8a2a2bbf6c00636546e9dd88b7b2a53208d4)
- set color reduction colorspace to that of the remap image [`719244f`](https://github.com/ImageMagick/ImageMagick6/commit/719244f6f7eec479d7081d64680ff43e74653db7)
- image profiles are const @ https://github.com/ImageMagick/ImageMagick/discussions/5743 [`9784c3e`](https://github.com/ImageMagick/ImageMagick6/commit/9784c3e0bcc9e9433f9bc06f5af50dffb96f1418)
- libdps delegate library must be specifically requested @ https://github.com/ImageMagick/ImageMagick/discussions/5742 [`c586a2f`](https://github.com/ImageMagick/ImageMagick6/commit/c586a2f4c850bc074a8c8d91de7efb374bf3c87a)
- cosmetic [`45bd478`](https://github.com/ImageMagick/ImageMagick6/commit/45bd478a15dd24ece2a7468ab2d5a9c6887a4673)
- paramater is double, cast [`c7ee0c9`](https://github.com/ImageMagick/ImageMagick6/commit/c7ee0c96a6d0d3234ea59a0f719df0894b1ae965)
- Added devcontainer for GitHub codespaces. [`89de253`](https://github.com/ImageMagick/ImageMagick6/commit/89de253be24f9a8c8da6676250513de35f0411bb)
- Corrected path. [`4c06386`](https://github.com/ImageMagick/ImageMagick6/commit/4c06386a96cfa34fe74ed16e5ef7416458cf744f)
- Corrected folder. [`50b74f1`](https://github.com/ImageMagick/ImageMagick6/commit/50b74f1cccf3b6db8c8b192293d01f6dc7c74f74)
- Make file executable. [`ed61e6d`](https://github.com/ImageMagick/ImageMagick6/commit/ed61e6d4929702940d3d87e6a126515ba049413b)
- Changed flags. [`40f5968`](https://github.com/ImageMagick/ImageMagick6/commit/40f5968a7e3254db2290df523f822265f2e75149)
- Removed unused variable. [`598df50`](https://github.com/ImageMagick/ImageMagick6/commit/598df508ee8427926273d123f190444c65285928)
- Removed flags. [`623de25`](https://github.com/ImageMagick/ImageMagick6/commit/623de25efcc8c98d078dcd18e396a3479c0dba3a)
- Use shared instead of static build. [`4e253de`](https://github.com/ImageMagick/ImageMagick6/commit/4e253de32beca05018185c31347019b516cb29ee)
- avoid an unlikely divide by zero [`d187913`](https://github.com/ImageMagick/ImageMagick6/commit/d187913aa761a70b9c431ffdd2ed9b17a7bf4257)
- Removed unbound variable. [`f2e2cc8`](https://github.com/ImageMagick/ImageMagick6/commit/f2e2cc84a94303336a38ae8632ca3b52f1bf18e3)
- Corrected flags. [`f9f28b6`](https://github.com/ImageMagick/ImageMagick6/commit/f9f28b6c54f07d46ad9c7eab6ead99b1994574be)
- Reverted changes [`2deaa5a`](https://github.com/ImageMagick/ImageMagick6/commit/2deaa5aef5f637d5c9f2f2e5882e0d76e73ed433)
- More fixed for shared build. [`2d21d6f`](https://github.com/ImageMagick/ImageMagick6/commit/2d21d6f73b19d5599ff22e931f06d0f121205d0a)
- Also set LD_LIBRARY_PATH. [`2b3d452`](https://github.com/ImageMagick/ImageMagick6/commit/2b3d45239d92e39e6a28346360d70c81e2a5b077)
- Silenced warning. [`b1039b6`](https://github.com/ImageMagick/ImageMagick6/commit/b1039b69939ab80b7fa9a23b9d0fed3609b20d4a)
- squash coverity defect [`87cd279`](https://github.com/ImageMagick/ImageMagick6/commit/87cd279013462e126c81ab31d91a75179d0d4d22)
- the Flashpix library now requires you explicitedly enable it when configuring [`cbd6a54`](https://github.com/ImageMagick/ImageMagick6/commit/cbd6a547c00ed2a9a2294a542a0f693877743c94)
- void shift overflow [`137ac77`](https://github.com/ImageMagick/ImageMagick6/commit/137ac775fcf63874dd5e72aa34e02cc223fbb22a)
- Changed version number in file of the portable release. [`534100a`](https://github.com/ImageMagick/ImageMagick6/commit/534100a0ab69f062cd3e0774b04279d26e4f6f8e)
- disable blob support for SVG coder @ https://github.com/ImageMagick/ImageMagick6/issues/192 [`fd4f60b`](https://github.com/ImageMagick/ImageMagick6/commit/fd4f60b85865ad694aae5ad151a4cedb543e0cf9)
- support jxl image type [`5117c49`](https://github.com/ImageMagick/ImageMagick6/commit/5117c49d50f10cf1f0a200d65dd85e767d512781)
- latest autoconf update [`95e6833`](https://github.com/ImageMagick/ImageMagick6/commit/95e6833d7e8594329327ece78aeaaa46af799f15)
- add support for JXL images [`d00d1c5`](https://github.com/ImageMagick/ImageMagick6/commit/d00d1c5035cb1b8e2bf0fa0b7409ea8d442ce315)
- eliminate compiler errors [`b5d5b90`](https://github.com/ImageMagick/ImageMagick6/commit/b5d5b90fa80cd73839da8a22fcd9d326de0bc96b)
- implement suggestions from a static analyzer [`3abec67`](https://github.com/ImageMagick/ImageMagick6/commit/3abec6749a9b0e7ea735957e845cefd7066da390)
- compress binary image [`1ec14cb`](https://github.com/ImageMagick/ImageMagick6/commit/1ec14cb90a7c246ba2e314edc23750f78c1e44f3)
- remove cast [`67f40c8`](https://github.com/ImageMagick/ImageMagick6/commit/67f40c8b0c477e800148065df49a2c5d814b7325)
- update manifest [`3ef8d61`](https://github.com/ImageMagick/ImageMagick6/commit/3ef8d61506b9a8e763efee73787266a4dadcc13c)
- set coder description [`59f5c2e`](https://github.com/ImageMagick/ImageMagick6/commit/59f5c2e7faeafb0ec69339fe1d322f91a52f007d)
- https://github.com/ImageMagick/ImageMagick/issues/5783 [`0a44a52`](https://github.com/ImageMagick/ImageMagick6/commit/0a44a52da4ccfd077a91a138b82a24276d3aa3ef)
- only open X display once when rendering text @ https://github.com/ImageMagick/ImageMagick/discussions/5779 [`e74ff0a`](https://github.com/ImageMagick/ImageMagick6/commit/e74ff0a76c81089f0433bd9b20c8c124dc582a83)
- proper support for XMP profile [`cc4e5a6`](https://github.com/ImageMagick/ImageMagick6/commit/cc4e5a6383961c03d340e0237feedfff83f9af0b)
- proper support for the XMP profile [`03d3481`](https://github.com/ImageMagick/ImageMagick6/commit/03d348175230ed1f9612e97e87388b1dc147d486)
- JxlDecoderGetBoxSizeRaw() require unit64_t parameter [`67d6f79`](https://github.com/ImageMagick/ImageMagick6/commit/67d6f7943a8531a6796be6ac4b10026712076d69)
- support EXIF profile [`4c5f19b`](https://github.com/ImageMagick/ImageMagick6/commit/4c5f19b459ebc41f997cf7b0cb4810bb5eb78bb7)
- one new many parameters [`603a2a9`](https://github.com/ImageMagick/ImageMagick6/commit/603a2a961cb1b419c8f98f18ebd80f558c0aadc7)
- remove support for JXL image format, it was just an experiment! [`6a32d7f`](https://github.com/ImageMagick/ImageMagick6/commit/6a32d7f880a57e97aa47c285a26f7771501c2f15)
- support addition Si prefixes [`547dbc2`](https://github.com/ImageMagick/ImageMagick6/commit/547dbc2f51d40e0cf2fcf6a390e1424e2f91122e)
- Revert "proper support for the XMP profile" [`82f9d42`](https://github.com/ImageMagick/ImageMagick6/commit/82f9d42342de0a33bf93376709edf62bf947c7f5)
- corrects misspellings identified by the check-spelling action, thanks to @jsoref [`057a3d9`](https://github.com/ImageMagick/ImageMagick6/commit/057a3d9350424b63d411390b592fe4fee7df3a98)
- latest web site updates [`b54678d`](https://github.com/ImageMagick/ImageMagick6/commit/b54678d4485d4c7d45cd501ed8500be258373a7e)
- spelling corrections @ https://github.com/ImageMagick/ImageMagick/pull/5789 [`513b180`](https://github.com/ImageMagick/ImageMagick6/commit/513b18040bff4945ce67e77b82d0390d64f093ff)
- eliminate static analysis warnings [`f866c59`](https://github.com/ImageMagick/ImageMagick6/commit/f866c59a83173b226b0543897f357c619a1227ac)
- Chrome, Mozilla, GIMP do not assume sRGB (https://github.com/ImageMagick/ImageMagick/pull/5824) [`0c60e2e`](https://github.com/ImageMagick/ImageMagick6/commit/0c60e2ebb499465f969ec6fbf1243f85cbb3f0e5)
- Fixed build. [`7860ceb`](https://github.com/ImageMagick/ImageMagick6/commit/7860cebd77600816ba4683caf0afac0d088cc264)
- label not centered with gravity (https://github.com/ImageMagick/ImageMagick/issues/5834) [`2a2a6c3`](https://github.com/ImageMagick/ImageMagick6/commit/2a2a6c3281793804458393ef2e6b3c631f593755)
- latest documentation [`e2ccacd`](https://github.com/ImageMagick/ImageMagick6/commit/e2ccacd2b70b65c96b3d9e2c8018253a96f3ca26)
- cosmetic [`c84961c`](https://github.com/ImageMagick/ImageMagick6/commit/c84961c6a3e21cc10622ef3d37100c7bb55ce7b5)
- release [`9e4608c`](https://github.com/ImageMagick/ImageMagick6/commit/9e4608c35b3b0ac54cbb9e507035a1c87953ff09)
- eliminate compiler warnings [`a107c59`](https://github.com/ImageMagick/ImageMagick6/commit/a107c598120e2a6ed8469bc899ac4bdc9cd45cf1)
- release [`9766630`](https://github.com/ImageMagick/ImageMagick6/commit/9766630936aaada8de20bd0799d3b0937e45399b)

## [6.9.12-67](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-66...6.9.12-67) - 2022-11-06

### Merged

- coders: Enable opening https files in mingw [`#201`](https://github.com/ImageMagick/ImageMagick6/pull/201)
- utilities: Enable support for unicode paths in mingw [`#200`](https://github.com/ImageMagick/ImageMagick6/pull/200)

### Commits

- beta release [`e8d6fb4`](https://github.com/ImageMagick/ImageMagick6/commit/e8d6fb4a13e18a267a63083942a2b2c4cd0f870c)
- optionally get author or comment [`41d847b`](https://github.com/ImageMagick/ImageMagick6/commit/41d847bac6500b186c8944b6bb5b0fc3b9815d91)
- cosmetic [`4d002f8`](https://github.com/ImageMagick/ImageMagick6/commit/4d002f8c9e477cd4ccbeb60db52f303bfa0fbf2f)
- eliminate unnecessary file open when globbing (thanks to P Antoine) [`689288c`](https://github.com/ImageMagick/ImageMagick6/commit/689288c0653f68f85c74eaddac65bda55d12f736)
- OCE-2022-70: DoS at Stdin [`be3b2a0`](https://github.com/ImageMagick/ImageMagick6/commit/be3b2a02cbb9c9affa7b0afa0665ed4b4bb0f47b)
- possible DoS @ stdin (OCE-2022-70); possible arbitrary file leak (OCE-2022-72) [`3c5188b`](https://github.com/ImageMagick/ImageMagick6/commit/3c5188b41902a909e163492fb0c19e49efefcefe)
- revert scene check [`4d96ae3`](https://github.com/ImageMagick/ImageMagick6/commit/4d96ae3d8d3a24e6f6a78cd35c9feca77937204f)
- Use new certificate. [`f719528`](https://github.com/ImageMagick/ImageMagick6/commit/f719528738c01a9e2965b7d8ae04f0300940a44a)
- cosmetic [`23682b2`](https://github.com/ImageMagick/ImageMagick6/commit/23682b2e06404ae4b532901fc9a16335abe9c592)
- enhanced delete list parsing [`1b71210`](https://github.com/ImageMagick/ImageMagick6/commit/1b712105afb6dcecb54e55f26e23cec8e4d153f2)
- cosmetic [`1965430`](https://github.com/ImageMagick/ImageMagick6/commit/196543045e30fd8cb4bab4ed8a044e19222057eb)
- support `-delete registry:NAME` to delete images from the system registry [`9ea2c72`](https://github.com/ImageMagick/ImageMagick6/commit/9ea2c725430302f00a8d5e30f2c46535dfcecfcc)
- string optimization [`3e481e0`](https://github.com/ImageMagick/ImageMagick6/commit/3e481e0562d7819053487ad0e035c645278561b9)
- allow for EOF [`8bb5871`](https://github.com/ImageMagick/ImageMagick6/commit/8bb58713b7a8896fe992dcbf175ee283713d8069)
- Fixed build error. [`ed88059`](https://github.com/ImageMagick/ImageMagick6/commit/ed8805979668a4b19091269701093bda38a379f1)
- rotate HLS by 120 degrees (private email from John Z) [`09ca1d6`](https://github.com/ImageMagick/ImageMagick6/commit/09ca1d666185c056b5ea096a2cc1b3acd81394b9)
- blob byte optimization [`6d59262`](https://github.com/ImageMagick/ImageMagick6/commit/6d592628881d1f23c30efcf2b615cb51ae85d314)
- optimize reading blob string [`e90e20b`](https://github.com/ImageMagick/ImageMagick6/commit/e90e20b07e124cc674242c9a5b80ea9729aa100a)
- proper boundary check [`164495d`](https://github.com/ImageMagick/ImageMagick6/commit/164495d62f9c5672c865d49eaaa3efe2145196b3)
- register WebP mime type [`519db89`](https://github.com/ImageMagick/ImageMagick6/commit/519db89c68731980c97c9c4bc0dea973945d85e7)
- fix monochrome colormap [`5f927ba`](https://github.com/ImageMagick/ImageMagick6/commit/5f927ba5be9e1c85f4dfff3d9d04b7b24e058445)
- Fixed build error. [`dddd070`](https://github.com/ImageMagick/ImageMagick6/commit/dddd070428b277fd370e140e6d97782f3ae57c4e)
- set blob EOF flag [`efcac58`](https://github.com/ImageMagick/ImageMagick6/commit/efcac589d30abec140a2ae67311b3da4b8f2dd8c)
- https://github.com/ImageMagick/ImageMagick/pull/5713 [`53ae953`](https://github.com/ImageMagick/ImageMagick6/commit/53ae953ec6366bdde5996581e6f32e84de86f3ca)
- https://github.com/ImageMagick/ImageMagick6/pull/200/ [`9f90498`](https://github.com/ImageMagick/ImageMagick6/commit/9f904987aaffb67c78ca4a7750e8c4da6d7b848e)
- https://github.com/ImageMagick/ImageMagick6/pull/200 [`13dc4f5`](https://github.com/ImageMagick/ImageMagick6/commit/13dc4f58273166ffe79bd9cc12b22e4e9ac7f82b)
- initialize package key [`c4b156b`](https://github.com/ImageMagick/ImageMagick6/commit/c4b156b66f2e090458cf92c0ff63157e9d80756d)
- release [`d8d018c`](https://github.com/ImageMagick/ImageMagick6/commit/d8d018c0248a24c458b34a9f2d1091a1a700c35b)

## [6.9.12-66](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-65...6.9.12-66) - 2022-10-16

### Commits

- beta release [`ab1b97a`](https://github.com/ImageMagick/ImageMagick6/commit/ab1b97a63832d7a40318ca74de27f6d8ec859777)
- eliminate compiler warning [`3d3b982`](https://github.com/ImageMagick/ImageMagick6/commit/3d3b982795fbd3bc4146d15d0609c86081a2bcf2)
- obtain scene from image structure [`f20861f`](https://github.com/ImageMagick/ImageMagick6/commit/f20861fc45695c715cc05417f84c334de1ba88f7)
- prevent undefined shift [`20875a2`](https://github.com/ImageMagick/ImageMagick6/commit/20875a296cd832d3918951191b975f4d1ca364dc)
- fix undefined-shift in ReadTGAImage @ https://oss-fuzz.com/testcase?key=5129864151957504 [`b79a3d6`](https://github.com/ImageMagick/ImageMagick6/commit/b79a3d632a67c4d50b1d4d561c5c617e3300c2bb)
- prevent divide by zero exception [`ca70f7b`](https://github.com/ImageMagick/ImageMagick6/commit/ca70f7b6eb9df217216085763b1a37cb679817c5)
- release [`b05ba50`](https://github.com/ImageMagick/ImageMagick6/commit/b05ba50aef9a02a8a882b6a3684b9532b42f2ad5)

## [6.9.12-65](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-64...6.9.12-65) - 2022-10-08

### Commits

- beta release [`ebaecd5`](https://github.com/ImageMagick/ImageMagick6/commit/ebaecd5d5c09e950ef121d8ce7508aeae4c343c4)
- Mark allow list of characters const. [`33e1d68`](https://github.com/ImageMagick/ImageMagick6/commit/33e1d68cfbf30d8b7f502cfdc10d70ba435014c1)
- Fix HEIF header include path for MINGW [`f7b9bff`](https://github.com/ImageMagick/ImageMagick6/commit/f7b9bff6b562547be560df134627cc7c961cc74d)
- Tiny optimization. [`23d3a0e`](https://github.com/ImageMagick/ImageMagick6/commit/23d3a0e548557b8e5db9c0773369129545aba1c1)
- Removed duplicate check. [`74facca`](https://github.com/ImageMagick/ImageMagick6/commit/74faccac51263f7bdbb33f0a5c7c97d15cb293bd)
- Code style change. [`0dcca29`](https://github.com/ImageMagick/ImageMagick6/commit/0dcca29ecfe9b1124b9eef2be91bd8fb856150d3)
- Use ReadStrip method when bit depth is higher than 8 [`abfc2b2`](https://github.com/ImageMagick/ImageMagick6/commit/abfc2b2c966312caf3234f2cbe7d4b107e79a3d6)
- Fixed incorrect calculation of the extra_samples (#198) [`34e4e2e`](https://github.com/ImageMagick/ImageMagick6/commit/34e4e2e8b9643f73074a8810d4a0114631c82bcd)
- Corrected version format to be compatible with Ghostscript 10.00.0 [`a9db491`](https://github.com/ImageMagick/ImageMagick6/commit/a9db4918a2f317f358f0971176ffd21d6b25a468)
- Correct quotes around the password, the old way no longer works with version 10.00.0 of Ghostscript. [`b4da95b`](https://github.com/ImageMagick/ImageMagick6/commit/b4da95b6b6bc4a09fae1fe1bd9eadf429d28561c)
- Corrected bounds calculation. [`13db223`](https://github.com/ImageMagick/ImageMagick6/commit/13db2233b6d14cbc43a5833ba699c78e8874bff1)
- account for null basename property @ https://github.com/ImageMagick/ImageMagick/issues/5624 [`b0079db`](https://github.com/ImageMagick/ImageMagick6/commit/b0079db3dd78175c08f3ebcd8e96ea6c2cb8b451)
- fix incorrect handling of SQ groups in header @ https://github.com/ImageMagick/ImageMagick/issues/5606 [`2783eaa`](https://github.com/ImageMagick/ImageMagick6/commit/2783eaa6e94f3d73e0718e97233c4a8833f3034b)
- support 1-bit pixels [`09f90b6`](https://github.com/ImageMagick/ImageMagick6/commit/09f90b61ffe604fa6b7b77ac768e3d41e7943938)
- release [`83634ca`](https://github.com/ImageMagick/ImageMagick6/commit/83634ca7654e37428f035113f50ecfb985f19005)

## [6.9.12-64](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-63...6.9.12-64) - 2022-09-24

### Commits

- beta release [`a61afe1`](https://github.com/ImageMagick/ImageMagick6/commit/a61afe1d45dae992ff80d22036f3791ad953dd8d)
- eliminate compiler warning [`0471b6b`](https://github.com/ImageMagick/ImageMagick6/commit/0471b6b90d11d92e9b9a1d447c4b1261e3524b2f)
- check exception signature [`1ef09ad`](https://github.com/ImageMagick/ImageMagick6/commit/1ef09ad78dc4830cdd49b184c7d3195ce2dc5ba4)
- improved JP2 header checking [`5d57f59`](https://github.com/ImageMagick/ImageMagick6/commit/5d57f5967bc78e4b1fb81f36a47671cd56fcf81a)
- prevent integer overflow @ oss-fuzz [`a3b05e5`](https://github.com/ImageMagick/ImageMagick6/commit/a3b05e5118e059d073d5582e1630c08252811f09)
- eliminate use of unitialized variable [`4670eba`](https://github.com/ImageMagick/ImageMagick6/commit/4670eba5acfd8ec22163b9e7ba326d79e2c1702f)
- earlier check for maximum channels [`0b05e1f`](https://github.com/ImageMagick/ImageMagick6/commit/0b05e1fa767f29bfda7e8a264c539f95b4f1c220)
- cast unsigned char to int before 8-bit shift [`8651f94`](https://github.com/ImageMagick/ImageMagick6/commit/8651f94cf3ce14b8581393dab2f9f637bdf027df)
- exit on EOF @ https://github.com/ImageMagick/ImageMagick6/issues/197 [`24b31a8`](https://github.com/ImageMagick/ImageMagick6/commit/24b31a82ce33db3a555adc1d03e602c7e5fcd82a)
- release [`6ca369b`](https://github.com/ImageMagick/ImageMagick6/commit/6ca369be4b07c7e2a7b6c56bb504d9bb88e44cb3)

## [6.9.12-63](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-62...6.9.12-63) - 2022-09-11

### Commits

- beta release [`fff48fd`](https://github.com/ImageMagick/ImageMagick6/commit/fff48fd2f05be1ed83c58b4f27351061c824ad0a)
- heap-buffer-overflow for crafted TIFF image; alert from Hardik [`1c0d1b3`](https://github.com/ImageMagick/ImageMagick6/commit/1c0d1b328b610bc4b47a3f4f43ae533feaa49309)
- incorrect bounds checking for draw affine @ https://github.com/ImageMagick/ImageMagick/issues/5497 [`c5a9368`](https://github.com/ImageMagick/ImageMagick6/commit/c5a9368d871943eceafce143bb87612b2a9623b2)
- repair memory issues for the unit tests [`a0ce171`](https://github.com/ImageMagick/ImageMagick6/commit/a0ce171e29d6d324d9b60e09625761168692220d)
- correct PSNR distortion @ https://github.com/ImageMagick/ImageMagick/issues/5504 [`0f7d057`](https://github.com/ImageMagick/ImageMagick6/commit/0f7d057cc1ac019ef6a02a5228841c9cb709adc5)
- fix PSNR to return the correct location for similarity search @ https://github.com/ImageMagick/ImageMagick/issues/5504 [`ebea224`](https://github.com/ImageMagick/ImageMagick6/commit/ebea22418b6eea391c5a34b22d99a970e6cd453e)
- Fixed build. [`f8039c2`](https://github.com/ImageMagick/ImageMagick6/commit/f8039c2963b160830e5701c9aa5095b8fd760358)
- properly handle a PSNR of 0 (undefined) [`ced007b`](https://github.com/ImageMagick/ImageMagick6/commit/ced007b0df0fa1251830b83a65d42d8694f8e858)
- return normalized PSNR [`8382a97`](https://github.com/ImageMagick/ImageMagick6/commit/8382a978591751070bef4f2be2946b6bb8a6402c)
- Build fixes. [`5ef57c3`](https://github.com/ImageMagick/ImageMagick6/commit/5ef57c31ea701758fec69d240a1650405c468c38)
- log10(0) is -inf [`56eb280`](https://github.com/ImageMagick/ImageMagick6/commit/56eb280b6b0be69a4367c177a4815b44fc4e4899)
- log10(0) is -inf [`49579d6`](https://github.com/ImageMagick/ImageMagick6/commit/49579d674245fb45ac383bb3e4f77574c2691b8b)
- Use CheckMergedImageAlpha method. [`e287944`](https://github.com/ImageMagick/ImageMagick6/commit/e287944ac23d038bf2b1fff17067d1a957c984da)
- Removed define that was only used once. [`9564611`](https://github.com/ImageMagick/ImageMagick6/commit/95646110230fdff39dc7aae32dd56295fa527ff9)
- validate class name [`032425e`](https://github.com/ImageMagick/ImageMagick6/commit/032425e4c4e94e9dee3efc0d47a7c7532b677ac7)
- validate stroke width [`3072a10`](https://github.com/ImageMagick/ImageMagick6/commit/3072a1082750ce43474c97ae971b51f7922721a1)
- render empty labels @ https://github.com/ImageMagick/ImageMagick/issues/5530 [`7f0c40a`](https://github.com/ImageMagick/ImageMagick6/commit/7f0c40aa9527c5c0f8ba5fe8cb2e9e85d3b0836f)
- recognize CSS-style family font list @ https://github.com/ImageMagick/ImageMagick/issues/5531 [`ed48ebb`](https://github.com/ImageMagick/ImageMagick6/commit/ed48ebbfcda5f01be9715c69510ea7449cecec12)
- throw exception for empty label @ https://github.com/ImageMagick/ImageMagick/issues/5530 [`838331d`](https://github.com/ImageMagick/ImageMagick6/commit/838331d2548ace89cc075e9ca829ef507b82779f)
- remove extra space @ https://github.com/ImageMagick/ImageMagick/pull/5513 [`dce2fa2`](https://github.com/ImageMagick/ImageMagick6/commit/dce2fa2e50d2e0c08ac6e087d258dc2bf3a788c9)
- eliminate compiler exception [`e7c2ba5`](https://github.com/ImageMagick/ImageMagick6/commit/e7c2ba5ce78a5d0beffee7f133c062fb61739f06)
- create a single instance of MagickLog10() method in private header [`909d28e`](https://github.com/ImageMagick/ImageMagick6/commit/909d28ecb37dff048d56eaed81593e7de5c1232b)
- initialize directory stack [`c5fb867`](https://github.com/ImageMagick/ImageMagick6/commit/c5fb867cd6287b7d9480ec5d1b150ec84bc1b3f9)
- fix short reallocation @ https://github.com/ImageMagick/ImageMagick/issues/5553 [`d4f33aa`](https://github.com/ImageMagick/ImageMagick6/commit/d4f33aa492bb136e6fc39039d898dda21344b8ad)
- proper overflow check [`01c25ec`](https://github.com/ImageMagick/ImageMagick6/commit/01c25ec1f96cd920bc45433545847103c78e76d0)
- don't transform to sRGB colorspace if already in a compatible colorspace @ https://github.com/ImageMagick/ImageMagick/discussions/5543 [`59953e7`](https://github.com/ImageMagick/ImageMagick6/commit/59953e741c004f84b4a164d430a1be5ca3db2d44)
- release [`4cdfdde`](https://github.com/ImageMagick/ImageMagick6/commit/4cdfdde859087631d22fd7ddf2e170b6fd387766)

## [6.9.12-62](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-61...6.9.12-62) - 2022-08-27

### Commits

- beta release [`5630628`](https://github.com/ImageMagick/ImageMagick6/commit/56306282250c38a60fa99d0d3eec5637c21f6ed3)
- correct normalization for the complex magnitude-phase option [`a30cd69`](https://github.com/ImageMagick/ImageMagick6/commit/a30cd699a99197b858a827012d5ff217a6c85e3f)
- remove legacy codeset [`31186d3`](https://github.com/ImageMagick/ImageMagick6/commit/31186d32a2c49a2a38bf86f4d892ebee18a69998)
- Check for quantum pad overflow (issue notification from hardik) [`e5733f4`](https://github.com/ImageMagick/ImageMagick6/commit/e5733f455c5eb7db0c90e80ce8226e98e80242ba)
- more conservative max pad [`224fae4`](https://github.com/ImageMagick/ImageMagick6/commit/224fae467219526037bff22d8acab0b7a9e00788)
- Add missing closing bracket in txt coder [`3427f44`](https://github.com/ImageMagick/ImageMagick6/commit/3427f44880d037ffddee641318720b0ca69043cf)
- added case HSIColorspace into TrueColor switch statement for ModulateImage [`c720379`](https://github.com/ImageMagick/ImageMagick6/commit/c720379b3f98e981cf8bdb6a861c819a1d1cd807)
- eliminate undefined behavior, fuzz issue from Hardik [`dbd0b82`](https://github.com/ImageMagick/ImageMagick6/commit/dbd0b82db161855412d374d97c9175a2a8c8d5ce)
- check for extra samples when computing pad, alert from Hardik [`85f7481`](https://github.com/ImageMagick/ImageMagick6/commit/85f7481a3b985fa1fda5f9145d96d96152e43d77)
- eliminate pointer overflow, alert from Hardik [`033ed11`](https://github.com/ImageMagick/ImageMagick6/commit/033ed1152f057d1e098f69da4c40ab8d88836738)
- squash heap-buffer-overflow, PoC TIFF from Hardik [`1aea203`](https://github.com/ImageMagick/ImageMagick6/commit/1aea203eb36409ce6903b9e41fe7cb70030e8750)
- release [`0155def`](https://github.com/ImageMagick/ImageMagick6/commit/0155defb30a2f83299fd34bc857a08d6b5286b38)

## [6.9.12-61](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-60...6.9.12-61) - 2022-08-17

### Commits

- ... [`d86fcd3`](https://github.com/ImageMagick/ImageMagick6/commit/d86fcd37750cc1ee791bbdb0ccf04e53d1810e07)
- beta release [`8ceb059`](https://github.com/ImageMagick/ImageMagick6/commit/8ceb059156a5c22f55ae76d140cfef8014c70318)
- Removed ChangeLog.md [`0722fad`](https://github.com/ImageMagick/ImageMagick6/commit/0722fad133a3d9f2cbded5ce1577c84832612884)
- cosmetic [`19a9454`](https://github.com/ImageMagick/ImageMagick6/commit/19a94544ae9ef657c53098a696585a12e6046f15)
- need uintptr_t for pointer arithmetic @ https://github.com/ImageMagick/ImageMagick/discussions/5380 [`19d2899`](https://github.com/ImageMagick/ImageMagick6/commit/19d2899e93cba1a6f71693892163a552288a0901)
- eliminate compile warning [`9be1bec`](https://github.com/ImageMagick/ImageMagick6/commit/9be1bec6543d82e806c34455411aa3ebc8ed0e8f)
- NCC must return a value less or equal to 1 @ https://github.com/dlemstra/Magick.NET/issues/1220 [`3c2b5d2`](https://github.com/ImageMagick/ImageMagick6/commit/3c2b5d20870b124deb2a9f8ae4163558231f869f)
- move exit on timeout from MagickCore to magick utility @ https://github.com/dlemstra/Magick.NET/issues/445 [`78178df`](https://github.com/ImageMagick/ImageMagick6/commit/78178dfa7b05f5a8e92e007b50d908e59e1b04ea)
- cosmetic [`c22883b`](https://github.com/ImageMagick/ImageMagick6/commit/c22883bf26f4c4772ec8deef93f52c1ef7484e0b)
- a zero length line segment is not a point [`d12288f`](https://github.com/ImageMagick/ImageMagick6/commit/d12288f6ec12343647e5a69ce1ded53241322a2d)
- check for quantum buffer overrun only if NDEBUG is defined [`eb9c7e1`](https://github.com/ImageMagick/ImageMagick6/commit/eb9c7e1d8d2c46d04f85daa8e80125726d2e20eb)
- don't set bpp member [`269f03e`](https://github.com/ImageMagick/ImageMagick6/commit/269f03eebdac8101759470a20bc4e21bb2f8a4cd)
- sync results to morphology docs @ https://imagemagick.org/Usage/morphology/ [`0137f53`](https://github.com/ImageMagick/ImageMagick6/commit/0137f53c3295512174944e240b3767998241ae05)
- set explicit format @ https://github.com/ImageMagick/ImageMagick/issues/5444 [`48999c5`](https://github.com/ImageMagick/ImageMagick6/commit/48999c5c3d4c6680bf3374ed056a15296b798ccc)
- release [`5c3e72c`](https://github.com/ImageMagick/ImageMagick6/commit/5c3e72c3d99c7036ae85aad6b9c83efb734f933b)

## [6.9.12-60](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-59...6.9.12-60) - 2022-07-31

### Commits

- beta release [`93a4cb0`](https://github.com/ImageMagick/ImageMagick6/commit/93a4cb0925af6d5bd79e14719d9ff89c513e8418)
- beta release [`70b8287`](https://github.com/ImageMagick/ImageMagick6/commit/70b8287f15f46490d0e6a82f45704f8f4d67699a)
- omp_init_lock() has undefined behavior if the lock is already init'ed @ https://github.com/ImageMagick/ImageMagick/issues/5360 [`43ef18f`](https://github.com/ImageMagick/ImageMagick6/commit/43ef18f86967560c42bced0b9bbcf9cfb8578edd)
- conditionally destroy mutex [`063fbba`](https://github.com/ImageMagick/ImageMagick6/commit/063fbba0b08da3f5d41688bd5dfaa6722899436d)
- lock/unlock mutex assumes an initialized lock [`d978c4f`](https://github.com/ImageMagick/ImageMagick6/commit/d978c4fceb32159034f67db14824937d21d7cca4)
- fix -evaluate Pow 2 issue @ https://github.com/ImageMagick/ImageMagick/issues/5376 [`a723ba4`](https://github.com/ImageMagick/ImageMagick6/commit/a723ba462ffac5414c0a4556479782507c7454f7)
- cosmetic [`3ceef61`](https://github.com/ImageMagick/ImageMagick6/commit/3ceef61345cc8a119dcff5eb13da7a7c891854d0)
- remove uneccessary signature check [`847c4d6`](https://github.com/ImageMagick/ImageMagick6/commit/847c4d6aec929fbc4effab5d5df4841c0af71868)
- remove unneccessary variable [`65bd30e`](https://github.com/ImageMagick/ImageMagick6/commit/65bd30ea06861a7f94f31ebc506b539d4310f631)
- eliminate compiler issues / warnings [`23cccb5`](https://github.com/ImageMagick/ImageMagick6/commit/23cccb5fd4a51638734248451a27d0ee78b20f6a)
- fix cast from provenance-free integer type to pointer type @ https://github.com/ImageMagick/ImageMagick/discussions/5380 [`d289c00`](https://github.com/ImageMagick/ImageMagick6/commit/d289c006ff87efd5263a3976b94829ee0877ed3d)
- ... [`41a1701`](https://github.com/ImageMagick/ImageMagick6/commit/41a1701c024487ddc24b29003142cca806d016c4)
- authenticate distributed cache [`aacc6df`](https://github.com/ImageMagick/ImageMagick6/commit/aacc6dff2217d7f8581795d2932fc340abcd2597)
- eliminate compiler warning [`f3abf56`](https://github.com/ImageMagick/ImageMagick6/commit/f3abf56d494ec139fe8136935cbe2b1e734b9d86)
- divide NCC by the # of channels @ https://github.com/dlemstra/Magick.NET/issues/1220 [`b487617`](https://github.com/ImageMagick/ImageMagick6/commit/b4876171e49c97aaea52b3e8bbbdb071c9c433ab)
- release [`2e15d53`](https://github.com/ImageMagick/ImageMagick6/commit/2e15d53ddf34934cdbbc8dea86c0812e04f17bfb)
- improve distributed cache exception messages [`71fdec1`](https://github.com/ImageMagick/ImageMagick6/commit/71fdec19252c3c409349a89984f7869c5e11f8a5)
- release [`2cabb26`](https://github.com/ImageMagick/ImageMagick6/commit/2cabb261cdcbce931754c0ff87101123ab052d9b)

## [6.9.12-59](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-58...6.9.12-59) - 2022-07-24

### Commits

- beta release [`ecc4153`](https://github.com/ImageMagick/ImageMagick6/commit/ecc4153d3c8998a073e0781b13c11e421933e081)
- beta release [`e6947fa`](https://github.com/ImageMagick/ImageMagick6/commit/e6947fa6a7cacb9b0dc3dcebf9635c6dd151307f)
- respect configure's --disable-assert option [`521d343`](https://github.com/ImageMagick/ImageMagick6/commit/521d343a6016f4a7d8ee8c6eb902427f67c6981b)
- disable assert in ImageMagick specific header [`daae430`](https://github.com/ImageMagick/ImageMagick6/commit/daae430bb05ec03b91bedaecf069d6ec561a339b)
- Added extra checks to make sure we don't go out of bounds when checking spaces. [`427d089`](https://github.com/ImageMagick/ImageMagick6/commit/427d089dd191cdb431ca8405ee84eb5057512fa3)
- eliminate a double free per [`dcb6e1e`](https://github.com/ImageMagick/ImageMagick6/commit/dcb6e1ecacf99993d649cf97d7a29ef876ed3a1d)
- fix quoting for autoconf sendfile check [`897170a`](https://github.com/ImageMagick/ImageMagick6/commit/897170a24e8501d4aaebe251069b80678c417401)
- check for drawing primitive boundaries to prevent overflow [`95a6cc3`](https://github.com/ImageMagick/ImageMagick6/commit/95a6cc383f7249fe23822d52e1a87ebe0102b7ff)
- eliminate unitialized warning [`8eba5c8`](https://github.com/ImageMagick/ImageMagick6/commit/8eba5c8564d366256bc8481995ec8ca2602d2364)
- open blob before checking dimensions to avoid memory leak in [`feb6f92`](https://github.com/ImageMagick/ImageMagick6/commit/feb6f9228dd9dc9a06ed6847a2ccb151c80bf9d5)
- reset alpha channel on pattern coder @ https://github.com/ImageMagick/ImageMagick/discussions/5331 [`2abe2b0`](https://github.com/ImageMagick/ImageMagick6/commit/2abe2b0b804eaaa4648dc9dcd0a0d709a0511d7a)
- release [`a814e68`](https://github.com/ImageMagick/ImageMagick6/commit/a814e6814b7bd4c5ac975e1df4d199b6fdf5435e)
- add svg:decode to list of built-in delegates [`58ad458`](https://github.com/ImageMagick/ImageMagick6/commit/58ad45805c9c59eb80b85716eb0ba02f14b43c29)
- normalize enhancement is equivalent to -contrast-stretch 2x1% [`c478579`](https://github.com/ImageMagick/ImageMagick6/commit/c478579a28522c5fbda4a0c6ee68815bbd54bddb)
- release [`c007bb9`](https://github.com/ImageMagick/ImageMagick6/commit/c007bb9cb5e9ac28a013826c8a8827a3e537f2ca)
- release [`9a003dc`](https://github.com/ImageMagick/ImageMagick6/commit/9a003dce6b409637d4543cbd6647a6d2dc4db4e9)
- its okay for index pointer to be null @ https://github.com/ImageMagick/ImageMagick6/issues/191 [`7172b47`](https://github.com/ImageMagick/ImageMagick6/commit/7172b4756d43931af939ff34825377514fc2758c)
- release [`813e7ca`](https://github.com/ImageMagick/ImageMagick6/commit/813e7ca2e75c43ba32c3bf2ac2f9ff5111443553)

## [6.9.12-58](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-57...6.9.12-58) - 2022-07-09

### Commits

- beta release [`1da2b52`](https://github.com/ImageMagick/ImageMagick6/commit/1da2b52a3629ea0daa9a8af4f28b61b6c6bff4ba)
- release [`87fef5a`](https://github.com/ImageMagick/ImageMagick6/commit/87fef5a8217b52ee69af81ec9742fa362b53e776)
- beta release [`a63a9cd`](https://github.com/ImageMagick/ImageMagick6/commit/a63a9cdc0c4d9eaf112604404e71307b1170f0c0)
- release [`a085128`](https://github.com/ImageMagick/ImageMagick6/commit/a0851283f88ec0bc825804898a162b7d854d12dd)

## [6.9.12-57](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-56...6.9.12-57) - 2022-07-09

### Commits

- beta release [`5f44691`](https://github.com/ImageMagick/ImageMagick6/commit/5f44691a5bf010a322ca661374aaf57dbc95ef70)
- Added extra check because the flag was removed in 0.21-Beta1. [`09e6bf8`](https://github.com/ImageMagick/ImageMagick6/commit/09e6bf834fe3d8468d4d54931c8b17fa9a2f6258)
- release [`748e502`](https://github.com/ImageMagick/ImageMagick6/commit/748e502545cf4ab802757dd43a03fb5619b4dae2)

## [6.9.12-56](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-55...6.9.12-56) - 2022-07-06

### Commits

- beta release [`e304c92`](https://github.com/ImageMagick/ImageMagick6/commit/e304c92801d940c593169e903acb3761f04e3038)
- preserve input depth @ https://github.com/ImageMagick/ImageMagick6/issues/188 [`7dd14de`](https://github.com/ImageMagick/ImageMagick6/commit/7dd14de86de68f4ce88a23691ff30a91607e5894)
- forgot semicolon [`a3da7e2`](https://github.com/ImageMagick/ImageMagick6/commit/a3da7e24a5774fc76405e802fd835a414751b3f6)
- fix "inner" trim issue @ https://github.com/ImageMagick/ImageMagick6/issues/187 [`097f297`](https://github.com/ImageMagick/ImageMagick6/commit/097f2973146cdf14d0802b0f9cffa29d57303581)
- update to latest automake/autoconf release [`a2ebfb6`](https://github.com/ImageMagick/ImageMagick6/commit/a2ebfb639361961bb7344c875f8c6dfbd121ccaf)
- recognize SVG file if it starts with whitespace @ https://github.com/ImageMagick/ImageMagick/issues/5294 [`0b2e1b6`](https://github.com/ImageMagick/ImageMagick6/commit/0b2e1b6afc869c6517db08307aab54b6e8ec5824)
- correct space detection algorithm [`09917a5`](https://github.com/ImageMagick/ImageMagick6/commit/09917a59ca776976f5b630eec28dff7fa0c9032c)
- avoid OMP deadlock @ https://github.com/ImageMagick/ImageMagick/issues/5301 [`82e46b9`](https://github.com/ImageMagick/ImageMagick6/commit/82e46b9dd3f089a21c2f16633d3fb26657ccb1dc)
- release [`4d9149f`](https://github.com/ImageMagick/ImageMagick6/commit/4d9149f16c60fea0445ad99fdcd682a3dc754139)

## [6.9.12-55](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-54...6.9.12-55) - 2022-07-03

### Commits

- beta release [`e76b0f8`](https://github.com/ImageMagick/ImageMagick6/commit/e76b0f83395178375fbd35280f453a6c40ac825c)
- beta release [`d1d0a38`](https://github.com/ImageMagick/ImageMagick6/commit/d1d0a38df6f3770651f2c2ae37801ea9c4a8c8c9)
- prevent undefined-shift [`b962233`](https://github.com/ImageMagick/ImageMagick6/commit/b962233bfde5bdf7b2b8b3e06b00873056cc70f1)
- prevent possible buffer overrun [`4393e83`](https://github.com/ImageMagick/ImageMagick6/commit/4393e83230128de1cb798b67e798101d683380b1)
- We need to remove the stream ourselves when the call to FT_Open_Face fails. [`518a834`](https://github.com/ImageMagick/ImageMagick6/commit/518a834efdbfb1ab22d98d6495494f141b051b9a)
- Added missing call to DestroyString. [`5141d76`](https://github.com/ImageMagick/ImageMagick6/commit/5141d76e2044edfdb3ff117253e8d10461571d82)
- Fixed registry lookup because GhostScript now also writes the patch version to the registry. [`e1703af`](https://github.com/ImageMagick/ImageMagick6/commit/e1703afb9fd998c059b5e5de69823b11584c7fbb)
- Added extra malloc method to avoid early calls to the policy checks on Windows that causes #185. [`cbc47f3`](https://github.com/ImageMagick/ImageMagick6/commit/cbc47f3fb6cb2386fae8f085166e7758a2d7d4d3)
- Removed defines. [`2bdd8d0`](https://github.com/ImageMagick/ImageMagick6/commit/2bdd8d07e07d21eb39a1869d39da1b8ad52fc6c3)
- Only check for dll's in non static build. [`df3c026`](https://github.com/ImageMagick/ImageMagick6/commit/df3c0266e7cb0634e95de32da1bc3a1b03ce8be4)
- Set the client name and path earlier. [`3a6003e`](https://github.com/ImageMagick/ImageMagick6/commit/3a6003ef52fecd163eb05d8253d233d88d0898f4)
- update issues link [`7f248bd`](https://github.com/ImageMagick/ImageMagick6/commit/7f248bd0672e129798e7567c0a7bf5cdd732b87b)
- fix background opacity rounding @ https://github.com/ImageMagick/ImageMagick/issues/5264 [`ecf097c`](https://github.com/ImageMagick/ImageMagick6/commit/ecf097c0825f62f22ba65aab0821405932913b02)
- regression in support of MPEG video after coder name-change to "video" @ https://github.com/ImageMagick/ImageMagick6/issues/181 [`931d1fe`](https://github.com/ImageMagick/ImageMagick6/commit/931d1fe27a594797fff6bb7631e2a03a65b74bf8)
- cosmetic [`fa2c9a4`](https://github.com/ImageMagick/ImageMagick6/commit/fa2c9a46c1e5ebbea3e45ebdd2867d5e527b48a0)
- Also check extension to fix possible stack overflow. [`f0a0274`](https://github.com/ImageMagick/ImageMagick6/commit/f0a0274919a9de07b090c75c34952df510a8c4bd)
- eliminate possible buffer overflow [`2b4eabb`](https://github.com/ImageMagick/ImageMagick6/commit/2b4eabb9d09b278f16727c635e928bd951c58773)
- set group 4 photometric to min-is-white [`877b4dc`](https://github.com/ImageMagick/ImageMagick6/commit/877b4dc4efe10a56199914340ce8fad129d4897f)
- dasharray requires non-zero values [`dda0dcc`](https://github.com/ImageMagick/ImageMagick6/commit/dda0dccb56bf811d1043e29c8d46f92eb43d07cb)
- eliminate compiler warning [`7615041`](https://github.com/ImageMagick/ImageMagick6/commit/7615041cb424617643406fbf0a7040af541c1b12)
- restrict rows/columns to one keyword [`5dcfcf4`](https://github.com/ImageMagick/ImageMagick6/commit/5dcfcf47520a62f908f14d073e3ad902be0ae4c4)
- revert [`8872179`](https://github.com/ImageMagick/ImageMagick6/commit/8872179aad3797098e6964de094ab23e974826ef)
- eliminate uninitialized value warning [`46ee067`](https://github.com/ImageMagick/ImageMagick6/commit/46ee067255c778c53fbb02d019c772c1374528b1)
- port Dirk's version 7 patches to draw.c [`1b9ea43`](https://github.com/ImageMagick/ImageMagick6/commit/1b9ea43c03df4ea4af5f31b24d33a11d9f04b1d5)
- eliminate compiler warning [`349a176`](https://github.com/ImageMagick/ImageMagick6/commit/349a1761c161414ed274eb384dade7c669d2719c)
- eliminate compiler warning [`a59642a`](https://github.com/ImageMagick/ImageMagick6/commit/a59642ab57c44482242fe896eeb9941568cba9d9)
- fix scrambled image @ https://github.com/ImageMagick/ImageMagick/issues/5291 [`15e1459`](https://github.com/ImageMagick/ImageMagick6/commit/15e14592c54d8fcf80586b403b05b033ee865620)
- yikes, misspelled 'length' [`2061c9c`](https://github.com/ImageMagick/ImageMagick6/commit/2061c9c8abbf64e872e5dc067ea6c950ce2cd0b3)
- release [`77717cb`](https://github.com/ImageMagick/ImageMagick6/commit/77717cb8fbc6ea944db357ec8efa23ad283bfcf0)

## [6.9.12-54](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-53...6.9.12-54) - 2022-06-20

### Commits

- beta release [`a31b89a`](https://github.com/ImageMagick/ImageMagick6/commit/a31b89a3f0d848a73b52842e00b0693c2ce5e0e8)
- release [`0509015`](https://github.com/ImageMagick/ImageMagick6/commit/05090154b9ea16c895b84698b202d71867d48add)

## [6.9.12-53](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-52...6.9.12-53) - 2022-06-19

### Commits

- beta release [`2b152c1`](https://github.com/ImageMagick/ImageMagick6/commit/2b152c1243264b25b44c515ca95fa1827aeee423)
- update DOX config files [`d332de8`](https://github.com/ImageMagick/ImageMagick6/commit/d332de8a9943699cbb25e18d5105276367591260)
- update DOX config files [`d628017`](https://github.com/ImageMagick/ImageMagick6/commit/d6280179903bcc156a57e60560ed5c6d0ca68dac)
- update DOX config files [`45110c5`](https://github.com/ImageMagick/ImageMagick6/commit/45110c554e99e81d965d943aac55cdc5ef42d02f)
- only check the shred count once [`6d3db6f`](https://github.com/ImageMagick/ImageMagick6/commit/6d3db6f94b16458b82bfc3774fc107f1ec00a356)
- cosmetic [`8e90ab0`](https://github.com/ImageMagick/ImageMagick6/commit/8e90ab0d47a47e07b34c745dd1db6e91a6cedefc)
- cosmetic [`1671346`](https://github.com/ImageMagick/ImageMagick6/commit/1671346143f77ea68519497dcbf2e6070b915f72)
- system:shred value has precedence over MAGICK_SHRED_PASSES [`a29777d`](https://github.com/ImageMagick/ImageMagick6/commit/a29777d26b4bb6ba4f7824009e1b6f266c639177)
- support shredding memory pools [`e5dbbb0`](https://github.com/ImageMagick/ImageMagick6/commit/e5dbbb0afac0a615320530f9f7988d091d80b916)
- update memory pointer [`ea8c73a`](https://github.com/ImageMagick/ImageMagick6/commit/ea8c73a05b78af7590c604b57322637ff2bf2828)
- first pass is fast for performance, second is crytographically strong [`15e729e`](https://github.com/ImageMagick/ImageMagick6/commit/15e729edcd033360a3d16df8f5974c79f4bdeac5)
- recommend shred value of 1 for performance reasons [`4fe06ac`](https://github.com/ImageMagick/ImageMagick6/commit/4fe06ac897047d4e2e573b08015d084190c95cac)
- only set the # of shred passes one time [`fc9746a`](https://github.com/ImageMagick/ImageMagick6/commit/fc9746a351acbd3139b8446722d15e8ff42f15ba)
- if enabled, shred streams [`2987085`](https://github.com/ImageMagick/ImageMagick6/commit/2987085994d9d8aa1a2c9d92b061c4ce2c3437f4)
- unmap mapped pixels [`5316839`](https://github.com/ImageMagick/ImageMagick6/commit/531683946155f1029876852e6b251f685773c02a)
- default mapped member to false [`79d9c6c`](https://github.com/ImageMagick/ImageMagick6/commit/79d9c6c0c7e9cf2f119fa24cdc6ee1095b4a1223)
- don't shred streaming pixels [`bdd30a8`](https://github.com/ImageMagick/ImageMagick6/commit/bdd30a819918bf6f72619433d03f874bf2c5de4b)
- rework shred passes [`24d66bd`](https://github.com/ImageMagick/ImageMagick6/commit/24d66bdf3e46cf44c58f9ace9a6bde133714a6e1)
- optimize performance [`975e715`](https://github.com/ImageMagick/ImageMagick6/commit/975e715e7cc652e0a6b244cead2724a12539223a)
- eliminate compiler warning [`4466926`](https://github.com/ImageMagick/ImageMagick6/commit/4466926fd4c52d335c3b13aaee8e737f6ae8b286)
- eliminate lint warnings [`af4e64c`](https://github.com/ImageMagick/ImageMagick6/commit/af4e64ce504b84d9504043495d35edd8113f8965)
- eliminate lint warnings [`f200174`](https://github.com/ImageMagick/ImageMagick6/commit/f200174d88b0791d60333f20bcd8913c4d79d5a4)
- support date:timestamp property [`cf7dc08`](https://github.com/ImageMagick/ImageMagick6/commit/cf7dc08636a7679fbdfac7a8f7d4af0f78708578)
- eliminate lint warnings [`4f34e8d`](https://github.com/ImageMagick/ImageMagick6/commit/4f34e8d6deea256c93cabde03775c0b452a03627)
- get timestamp from image-&gt;timestamp member [`5694940`](https://github.com/ImageMagick/ImageMagick6/commit/5694940303da237c8db39b61e278ace408cbf55c)
- eliminate lint warnings [`31d21ce`](https://github.com/ImageMagick/ImageMagick6/commit/31d21ce2b1759bc0c9bcdadf9477e04d4866ca4f)
- support registry:precision define [`31c7d05`](https://github.com/ImageMagick/ImageMagick6/commit/31c7d05623682a99ba83cce14e6b7a399e3d7e18)
- need at least one policy defined [`0f0e899`](https://github.com/ImageMagick/ImageMagick6/commit/0f0e89934bd82a6768bbb8fc0dcf9eb07c52cb87)
- eliminate lint warnings [`1498305`](https://github.com/ImageMagick/ImageMagick6/commit/14983052ab96d4d738480f4e4b1b210f33a70d42)
- eliminate compiler warning [`e3595eb`](https://github.com/ImageMagick/ImageMagick6/commit/e3595ebb4b8633dc76f912706429ff8c4eed449b)
- eliminate compiler warning [`145440f`](https://github.com/ImageMagick/ImageMagick6/commit/145440f0f4c265f13691cf97780a17c218503e05)
- eliminate lint warning [`909d770`](https://github.com/ImageMagick/ImageMagick6/commit/909d77066640baf07e01932b6aa5c719c50f1ccd)
- eliminate lint warnings [`eb27aca`](https://github.com/ImageMagick/ImageMagick6/commit/eb27aca292079c8f5f7c279029c71a6ff7da5fa0)
- eliminate lint warnings [`649b0e8`](https://github.com/ImageMagick/ImageMagick6/commit/649b0e8cfd4926aec5cc7cc0c0c06ca76c364611)
- note, system:precision is deprecated [`28e2fd5`](https://github.com/ImageMagick/ImageMagick6/commit/28e2fd51dd88e0f4367b3b28cd51421c9f20ef64)
- eliminate icc compiler warnings [`6e68635`](https://github.com/ImageMagick/ImageMagick6/commit/6e6863533a0faef62c6b2d601712dfbe0dbb992a)
- Reverted incorrect patch when doing auto-orient of an image that is right-top or left-bottom. [`9e0d7b9`](https://github.com/ImageMagick/ImageMagick6/commit/9e0d7b9aca687ec2b278fa9e0137f404a3e8d99a)
- Only close the file blob when gzopen is successful. [`c5fb917`](https://github.com/ImageMagick/ImageMagick6/commit/c5fb917d4454185c7b65961a4b7ae3c74d03c87d)
- Added method to add utf8 support for gzopen on Windows. [`70c6500`](https://github.com/ImageMagick/ImageMagick6/commit/70c6500391b17560b06ae3d4eebfe6a42e1efb09)
- Only parse SOURCE_DATE_EPOCH once. [`cab56c5`](https://github.com/ImageMagick/ImageMagick6/commit/cab56c5265ea8724fb93d04fcf0ca514df1147da)
- Restored check that did not seem to be necessary. [`f12a028`](https://github.com/ImageMagick/ImageMagick6/commit/f12a028a8e597ab6a4bfcaaeb0834bc805a5052a)
- Fixed copy paste mistake. [`5f5830b`](https://github.com/ImageMagick/ImageMagick6/commit/5f5830bebcd415025460fe2b22118a44b4b3dd7f)
- Also fix incorrect fclose for bzlib. [`429a7e7`](https://github.com/ImageMagick/ImageMagick6/commit/429a7e7775e1a60bda2eb1fd68d0b9f8b0fcfc2c)
- perl_vendorarch is not longer defined [`1afd0cd`](https://github.com/ImageMagick/ImageMagick6/commit/1afd0cd42aeb1cfd0de2da91835962e9a0ea3dd6)
- fix improper close when opening zipped file [`01e6075`](https://github.com/ImageMagick/ImageMagick6/commit/01e6075a17537504d5074579d6f4de61995ea9be)
- Restored setting the file to NULL. [`21240ae`](https://github.com/ImageMagick/ImageMagick6/commit/21240ae99b822b242ce9f52ce741ced7fe3cf656)
- release [`2bc6b3c`](https://github.com/ImageMagick/ImageMagick6/commit/2bc6b3cbbbab34458ff51b5332e313385c7ae5ef)

## [6.9.12-52](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-51...6.9.12-52) - 2022-06-05

### Commits

- release [`e27754a`](https://github.com/ImageMagick/ImageMagick6/commit/e27754aed20fed12e1e5f6e7159f083947130f3c)
- don't keep in repo [`51c8fe2`](https://github.com/ImageMagick/ImageMagick6/commit/51c8fe2c68340d8be7a69d54b40e633a61b37aa4)
- beta release [`f7e9c8c`](https://github.com/ImageMagick/ImageMagick6/commit/f7e9c8c49c43fbcb0fc88f63c7c608a4054bd4e0)
- Set pass when webp:target-size or webp:target-psnr are set. [`f182990`](https://github.com/ImageMagick/ImageMagick6/commit/f182990d0b9d455d67eee01013171b5eb74afc37)
- check for zero-length blobs [`b92fb01`](https://github.com/ImageMagick/ImageMagick6/commit/b92fb01a9a7cc7f66c5f66cc19760c6db2b4b921)
- cosmetic [`0f58c10`](https://github.com/ImageMagick/ImageMagick6/commit/0f58c10811ec7dbe8ba6d31943c554fc06715794)
- Move case statement to make sure that non FloatingPointQuantumFormat will end up in the default case. [`9f248ff`](https://github.com/ImageMagick/ImageMagick6/commit/9f248ff8266aa4a88007dff558d937bd149ffa52)
- Revert to previous commit because the ImageMagick 7 verion of this file was commited by accident. [`872cc9a`](https://github.com/ImageMagick/ImageMagick6/commit/872cc9aa4bdefd04ec66b5022d79af0e2ed96b18)
- Check for zero-length blobs. [`43a7b02`](https://github.com/ImageMagick/ImageMagick6/commit/43a7b02e5ec90a6cdb990968047d26594886020d)
- Added dependabot configuration. [`9413045`](https://github.com/ImageMagick/ImageMagick6/commit/9413045a999b7ae579eaa934ef69bdc542eec7dd)
- Corrected rotation angle for right-top and left-bottom in auto-orient. [`d4ef5f8`](https://github.com/ImageMagick/ImageMagick6/commit/d4ef5f8e4e92440907091cba05e7cb9c75e1156c)
- Bump actions/upload-artifact from 1 to 3 [`bd10637`](https://github.com/ImageMagick/ImageMagick6/commit/bd10637c5dc2d8379febac3e5b17167c89c4e856)
- Bump github/codeql-action from 1 to 2 [`8b0e990`](https://github.com/ImageMagick/ImageMagick6/commit/8b0e990fd560cc982e55351226ac2048a8a9af2f)
- release [`d04b5b0`](https://github.com/ImageMagick/ImageMagick6/commit/d04b5b056b916bea1f032e24f49350fe6970787c)

## [6.9.12-51](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-50...6.9.12-51) - 2022-05-30

### Commits

- beta release [`c4073a5`](https://github.com/ImageMagick/ImageMagick6/commit/c4073a51fdacfaf26781b4aaac39e4751e11adef)
- return previous value when FX statement is null [`d6cb74d`](https://github.com/ImageMagick/ImageMagick6/commit/d6cb74d5e3f970bcb66ed49515eec02ab05ecbae)
- Corrected pragma comments due to repository renames. [`1b57081`](https://github.com/ImageMagick/ImageMagick6/commit/1b57081dfc4084118f55482e37ccad12c21d6d22)
- latest ImageMagick documentation [`68a8ce1`](https://github.com/ImageMagick/ImageMagick6/commit/68a8ce12a4bcef69799d8a9a5cf1cd7ad790d520)
- release [`e89c04d`](https://github.com/ImageMagick/ImageMagick6/commit/e89c04d318562790ea6afc45c73c8d3a8e2ea123)

## [6.9.12-50](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-49...6.9.12-50) - 2022-05-16

### Commits

- beta release [`2225cde`](https://github.com/ImageMagick/ImageMagick6/commit/2225cde3e76dbe3f1aa4cba8f4fcc3c92c2fc229)
- fix temporary file leak [`6e3cf33`](https://github.com/ImageMagick/ImageMagick6/commit/6e3cf33cac68acdadff6ce03a9d88b485c8725b0)
- release [`8bb9411`](https://github.com/ImageMagick/ImageMagick6/commit/8bb9411cd08da1cfdd68f3f9b88007202e5464ff)

## [6.9.12-49](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-48...6.9.12-49) - 2022-05-15

### Merged

- Fix various redefinition warnings in mingw [`#180`](https://github.com/ImageMagick/ImageMagick6/pull/180)
- Fix build with -Werror [`#177`](https://github.com/ImageMagick/ImageMagick6/pull/177)

### Commits

- beta release [`3f25da1`](https://github.com/ImageMagick/ImageMagick6/commit/3f25da103a2139e41d282183b8ffde22e4f09946)
- PDF to PBM no longer returning all white @ https://github.com/ImageMagick/ImageMagick/issues/5134 [`53e7f93`](https://github.com/ImageMagick/ImageMagick6/commit/53e7f93869d6975a29d0868b2b05713d691bc755)
- Test with mingw-w64 using MSYS2 CI [`05a2e00`](https://github.com/ImageMagick/ImageMagick6/commit/05a2e0039414285f36512aa38dccc632593b56d5)
- autotools: Add ws2_32 library with MagickCore for Win32 platform [`2798c67`](https://github.com/ImageMagick/ImageMagick6/commit/2798c671a8754c7efae3d9d717e48897012144f1)
- eliminate compiler warnings [`21ffed7`](https://github.com/ImageMagick/ImageMagick6/commit/21ffed7d95ab949dcdc52ee683dc0965ffd99719)
- latest autoconf/automake config [`1481259`](https://github.com/ImageMagick/ImageMagick6/commit/148125937c46616879d0fb9b59d3a699718e09d5)
- automake/autoconf update [`12bcac5`](https://github.com/ImageMagick/ImageMagick6/commit/12bcac5d47b3d0b04b15cfbbe3af28a68028cd2b)
- automake/autoconf update [`4f055aa`](https://github.com/ImageMagick/ImageMagick6/commit/4f055aa73cf8e6b6bf8e267edd040d4a82e2f08d)
- correct check for Magick++ compliance [`beb34e1`](https://github.com/ImageMagick/ImageMagick6/commit/beb34e12c70a588f16b2d57b6809d7ef85b1a733)
- automake/autoconf remove obselete macros [`e0f009a`](https://github.com/ImageMagick/ImageMagick6/commit/e0f009a8af2f6cddcf5e03e271522422a83462a7)
- set AC_PREREQ() macro [`9192794`](https://github.com/ImageMagick/ImageMagick6/commit/919279480b7e069731dbfd9eef228ede0a7431f0)
- build RPM tweaks [`520c45a`](https://github.com/ImageMagick/ImageMagick6/commit/520c45ae1753d431989cb2de169a7d6698212c53)
- tweak BZIP2 autoconf macro [`ba96c74`](https://github.com/ImageMagick/ImageMagick6/commit/ba96c74c25047731c4257db87f782d87cde883aa)
- release [`d468e47`](https://github.com/ImageMagick/ImageMagick6/commit/d468e47a8edf9c787d97b36064ae17953dfedffa)

## [6.9.12-48](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-47...6.9.12-48) - 2022-05-07

### Commits

- beta release [`79631d0`](https://github.com/ImageMagick/ImageMagick6/commit/79631d042400c496843378ed0196a4b406c4250d)
- eliminate Coverity defect [`7f9f7af`](https://github.com/ImageMagick/ImageMagick6/commit/7f9f7af4df7ae0c520c06dd607f2c4ca75f4ef23)
- eliminate Coverity defect [`65ed243`](https://github.com/ImageMagick/ImageMagick6/commit/65ed243183b20224e724b57df4988bde1b64800f)
- possible memory leak @ https://github.com/ImageMagick/ImageMagick/issues/5121 [`ca7744c`](https://github.com/ImageMagick/ImageMagick6/commit/ca7744c2cd37b11a6a0abe50761aee178027c724)
- conditional logging [`a34e365`](https://github.com/ImageMagick/ImageMagick6/commit/a34e36577496414d2f36c1e491166b72c223dcab)
- release [`d28a02b`](https://github.com/ImageMagick/ImageMagick6/commit/d28a02b076d222169f299dbaa4377f74ae071ec0)

## [6.9.12-47](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-46...6.9.12-47) - 2022-04-30

### Commits

- prep Beta release [`4731b11`](https://github.com/ImageMagick/ImageMagick6/commit/4731b113f0b6d52574ded6c97e54d90a771534d7)
- possible obscure memory leak [`3414d5d`](https://github.com/ImageMagick/ImageMagick6/commit/3414d5dad69969bff4c1377ff58a9df892c6ff6b)
- check event mask before logging [`89f4f49`](https://github.com/ImageMagick/ImageMagick6/commit/89f4f49abdfbd8bc4db32a5f47d9ac32e75df7cd)
- check event mask before logging [`ffff75a`](https://github.com/ImageMagick/ImageMagick6/commit/ffff75a362f35e5112d7bb526c4b33dd6001263f)
- Stop using %GITHUB_WORKSPACE%. [`eed696f`](https://github.com/ImageMagick/ImageMagick6/commit/eed696f455d499f489280995754724ba2f508423)
- Use version 3 of checkout. [`35b49b1`](https://github.com/ImageMagick/ImageMagick6/commit/35b49b1523ab6f2db2dc2903137fe5b5f202e52b)
- Create ChangeLog during the release and daily build. [`47600c7`](https://github.com/ImageMagick/ImageMagick6/commit/47600c7aee4a05f70910c1d46ce21371f243c148)
- Removed ChangeLog.md because we now use the generated one. [`7d85c33`](https://github.com/ImageMagick/ImageMagick6/commit/7d85c334fa9f05105b536af7f3ff5074da3e6a8f)
- Use date of latest change to m4/version.m4 instead. [`cdbb330`](https://github.com/ImageMagick/ImageMagick6/commit/cdbb330ac35dbb1c74a1c83c1b4b59aeedd1fe43)
- The default fetch-depth is 1. [`b23e10c`](https://github.com/ImageMagick/ImageMagick6/commit/b23e10c380cc24687523d2073de6a929a5f464f0)
- improve/optimize logging [`78395b3`](https://github.com/ImageMagick/ImageMagick6/commit/78395b3affd854ff8aa349e42767202d30f574a0)
- squash compuler warning [`6546dc8`](https://github.com/ImageMagick/ImageMagick6/commit/6546dc84eb4097aa82584350858f4d1d94292b8d)
- https://github.com/ImageMagick/ImageMagick/issues/5041 [`2d820fc`](https://github.com/ImageMagick/ImageMagick6/commit/2d820fc2d05aae8e508b11930c5a6b8a496033ae)
- need Changelog.md, referenced by web pages [`58d7b69`](https://github.com/ImageMagick/ImageMagick6/commit/58d7b69e46ec0139669ce73e23b2c1b3a0bd8d5c)
- latest autoconf update [`d74b07a`](https://github.com/ImageMagick/ImageMagick6/commit/d74b07a1e3b4710272ad1980b1697f2f821ab196)
- latest automake update [`9c892ad`](https://github.com/ImageMagick/ImageMagick6/commit/9c892ade2b5bf5daa4e4d07f77c0938a9cb0cd14)
- moved to website repo [`6e57f76`](https://github.com/ImageMagick/ImageMagick6/commit/6e57f765651744dabc51bb4966ccc33af3ef790c)
- optimize thumbnail resizing [`94e60b2`](https://github.com/ImageMagick/ImageMagick6/commit/94e60b24e2497693f1f799b9cf522a0c566234c3)
- revert [`969d70d`](https://github.com/ImageMagick/ImageMagick6/commit/969d70da1c478a69a6d1a30f3c171a7c8d68c812)
- endian_support should be set to true. [`c5a96e0`](https://github.com/ImageMagick/ImageMagick6/commit/c5a96e05be9dc735514d14fe81364b7310212e78)
- Sort commits by date instead. [`185002f`](https://github.com/ImageMagick/ImageMagick6/commit/185002f9227fafe944bc80a2f5f96f23761abc55)
- check for image width/height exceeding INT_MAX [`1fc9d67`](https://github.com/ImageMagick/ImageMagick6/commit/1fc9d6719844e28d9f54e9ad7ffd7e255425ac44)
- eliminate compiler exception [`78e03e7`](https://github.com/ImageMagick/ImageMagick6/commit/78e03e75320121770f9fe77da2dada58df1099bf)
- possible divide by zero [`ea5d25b`](https://github.com/ImageMagick/ImageMagick6/commit/ea5d25b3193ac568d1acd84c3e29ce0695640965)
- more informative exception message [`6a08233`](https://github.com/ImageMagick/ImageMagick6/commit/6a082331cc12f3c870bd78f5d1528b42d1313031)
- optimize logging [`3b18a98`](https://github.com/ImageMagick/ImageMagick6/commit/3b18a98dfb1e614a7a95716b8629326e4901318a)
- eliminate compiler exception [`5ab10bb`](https://github.com/ImageMagick/ImageMagick6/commit/5ab10bb85af2185525dda18e60d0a9482843319e)
- eliminate compiler warning [`7bd8a5c`](https://github.com/ImageMagick/ImageMagick6/commit/7bd8a5cc9be042f4134d9abbb094f921bd3e71f9)
- eliminate compiler exception [`2eba158`](https://github.com/ImageMagick/ImageMagick6/commit/2eba15828209d58ed289821faa79b76be1eb3a25)
- release [`9198dc5`](https://github.com/ImageMagick/ImageMagick6/commit/9198dc51522ac061e56ce0fc2c94a2712038aba4)

## [6.9.12-46](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-45...6.9.12-46) - 2022-04-23

### Commits

- https://github.com/ImageMagick/ImageMagick/issues/4973 [`629154d`](https://github.com/ImageMagick/ImageMagick6/commit/629154d99c33e09c35ed0e2cb147212c5425b6b1)
- bump revision [`657c75f`](https://github.com/ImageMagick/ImageMagick6/commit/657c75f5e25acc6c8e269b704d5ea4e9bec451e7)
- eliminate compiler warning [`ef19c70`](https://github.com/ImageMagick/ImageMagick6/commit/ef19c70f68fa38a7fef0b71b43ccc30708679e94)
- release commits [`3857531`](https://github.com/ImageMagick/ImageMagick6/commit/38575313683062227601929340acf05ceb308150)
- eliminate Coverity defects [`c5c4515`](https://github.com/ImageMagick/ImageMagick6/commit/c5c451591974b4ca4835fd394c5f1da4da6fed11)
- eliminate Coverity defect [`5051477`](https://github.com/ImageMagick/ImageMagick6/commit/50514778fd451dba26ce4bcd821e6dcac0cb702a)
- latest autoconf/automake updates [`4370511`](https://github.com/ImageMagick/ImageMagick6/commit/43705112b251248d1e23bd527fd6e13a8d8e5774)
- Added option to mark the version as beta. [`2f967eb`](https://github.com/ImageMagick/ImageMagick6/commit/2f967ebc78b66a4723d501f5e0f33f82c03952d9)
- Changed triggers for the release build. [`049e01c`](https://github.com/ImageMagick/ImageMagick6/commit/049e01cdae1adef16f9d0da2afc6731dec7606c5)
- Updated .gitignore. [`0c7d4be`](https://github.com/ImageMagick/ImageMagick6/commit/0c7d4bef12ef6499892dfd19f09a9b3c4735d4e2)
- latest autoconf update [`40c0b2c`](https://github.com/ImageMagick/ImageMagick6/commit/40c0b2c432494dcbef76db431913d5095af14dbb)
- fix rare but possible memory leak [`20b1c9f`](https://github.com/ImageMagick/ImageMagick6/commit/20b1c9f59f986c6bd62ccf89736c47cebf4c6e87)
- set threshold policy by default [`5053b93`](https://github.com/ImageMagick/ImageMagick6/commit/5053b9399eae366224843b43085598ee5e2749da)
- encourage Unicode default font [`6c68a06`](https://github.com/ImageMagick/ImageMagick6/commit/6c68a0605bc97a723e48e3b44eae0fbd50ce70c2)
- update website [`a4ec146`](https://github.com/ImageMagick/ImageMagick6/commit/a4ec14613f8693b2ee8279a70b7ca591b1ffc5dd)
- release [`2346033`](https://github.com/ImageMagick/ImageMagick6/commit/2346033ebb1bb76f7cdd04276a96397e4b436bb9)

## [6.9.12-45](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-44...6.9.12-45) - 2022-04-16

### Commits

- prep next release [`df41269`](https://github.com/ImageMagick/ImageMagick6/commit/df41269a8f39e276a0da4c5a2ad1bfc7e938c506)
- do not set ICC properties unless the value is non-null [`5988721`](https://github.com/ImageMagick/ImageMagick6/commit/598872147bfb031a7d24749d8d1b9216e5153582)
- eliminate arbitrary limit on CMS descriptions [`2c452fc`](https://github.com/ImageMagick/ImageMagick6/commit/2c452fcffdf5d0a66287b5c89a7f7f0c721e8582)
- Removed unused assignment. [`44f42c2`](https://github.com/ImageMagick/ImageMagick6/commit/44f42c2521de1f8de17a87ac89d2345235071527)
- Improved freetype error reporting. [`05d5d26`](https://github.com/ImageMagick/ImageMagick6/commit/05d5d26f6cce099ba2e43c727144bac7b303087e)
- Added missing version check. [`93bbd3a`](https://github.com/ImageMagick/ImageMagick6/commit/93bbd3a26b9de035f2578eed05db3896f418ac12)
- Revert local check. [`8126c53`](https://github.com/ImageMagick/ImageMagick6/commit/8126c53d6793c702c960e32731ea08dedf7ba5b5)
- Corrected check. [`17aa89f`](https://github.com/ImageMagick/ImageMagick6/commit/17aa89f702a61cb9aa6026eec0739e3e3ae23661)
- check for empty string not needed [`cbbcfa1`](https://github.com/ImageMagick/ImageMagick6/commit/cbbcfa180ac7c06cd518d2d7ab8d0eb2e22b50f1)
- check to see if ICC property exists before its created [`a5263ab`](https://github.com/ImageMagick/ImageMagick6/commit/a5263ab3e463729adfe714cf1435430e84995672)
- revert [`354943b`](https://github.com/ImageMagick/ImageMagick6/commit/354943bd85df291c82e74650ae007f2af1f5b2da)
- do not permit setting read-only properties (e.g. exif:*) [`98abe54`](https://github.com/ImageMagick/ImageMagick6/commit/98abe54e6b54b4cfeef90ea7a5943cf453b680a3)
- https://github.com/ImageMagick/ImageMagick/pull/5034 [`dc070da`](https://github.com/ImageMagick/ImageMagick6/commit/dc070da861a015d3c97488fdcca6063b44d47a7b)
- https://github.com/ImageMagick/ImageMagick/issues/5028 [`6dca9a7`](https://github.com/ImageMagick/ImageMagick6/commit/6dca9a7c5c99d416e86605220970f3b85064e4a6)
- https://github.com/ImageMagick/ImageMagick/issues/5027 [`6f7a9e2`](https://github.com/ImageMagick/ImageMagick6/commit/6f7a9e23d816478c0dcccea32d38cef4ab517019)
- pending release [`e8700b9`](https://github.com/ImageMagick/ImageMagick6/commit/e8700b9d02223d6e0e47c792ee293bf1989fd024)
- eliminate compiler warning [`8ca2579`](https://github.com/ImageMagick/ImageMagick6/commit/8ca2579216dfbcb3a576ae1876dd8ac9ad68edae)
- future: throw an exception if type cache cannot be acquired [`ae21b8c`](https://github.com/ImageMagick/ImageMagick6/commit/ae21b8c554681a9884a572341ea55419a51f7da1)
- eliminate Coverity defects [`dcc7a67`](https://github.com/ImageMagick/ImageMagick6/commit/dcc7a6748c41c11a7926a4af6ac18f4ceccd48e5)
- https://github.com/ImageMagick/ImageMagick/issues/5037 [`1eb8339`](https://github.com/ImageMagick/ImageMagick6/commit/1eb8339661a982ff8a1cb82f0da34fe0931afc44)
- eliminate Coverity defects [`d6ccd35`](https://github.com/ImageMagick/ImageMagick6/commit/d6ccd350830317daf252202b5daf37e8c7e19678)
- eliminate Coverity defects [`5923cb3`](https://github.com/ImageMagick/ImageMagick6/commit/5923cb343f5787e814b3bc49880b739b08ee9399)
- streaming interface must be allocated on the heap [`f2ab27b`](https://github.com/ImageMagick/ImageMagick6/commit/f2ab27b2279e982ade0d29ceaf418b3c53d3b34a)
- fix memory leak in Freetype stream [`8ead70f`](https://github.com/ImageMagick/ImageMagick6/commit/8ead70f34a83ec16c7e346c3fb105e226b27b229)
- eliminate Coverity defects [`3d50253`](https://github.com/ImageMagick/ImageMagick6/commit/3d5025390e29252b9ca9fadd43e53956b0e3e43e)
- revert [`f49d606`](https://github.com/ImageMagick/ImageMagick6/commit/f49d606db5b3b0e6a45e5fab05ef17bdf047efbf)
- revert [`8c9e882`](https://github.com/ImageMagick/ImageMagick6/commit/8c9e882635e2dad22f9bfa41b82161b1aaebd0bb)
- eliminate Coverity defect [`c64edf6`](https://github.com/ImageMagick/ImageMagick6/commit/c64edf606451d522298a4cd172d9cb652236663d)
- utilitze fstat() blocksize to set stream buffer size [`7462d84`](https://github.com/ImageMagick/ImageMagick6/commit/7462d84b7bc6076522d2763a3d507429642666df)
- revert [`65b99c4`](https://github.com/ImageMagick/ImageMagick6/commit/65b99c4dc37287a8f8c2f264da22f0066da75626)
- eliminate compiler warning [`f82bd6a`](https://github.com/ImageMagick/ImageMagick6/commit/f82bd6a040f159a60a85a36abd3e748ea9da52cf)
- eliminate Coverity defects [`f730f49`](https://github.com/ImageMagick/ImageMagick6/commit/f730f493939fbe42ae80a0b58d2777d56427e8db)
- eliminate leak in Freetype streaming interface [`980bfe2`](https://github.com/ImageMagick/ImageMagick6/commit/980bfe2047986aab0400d517827ab1761ea82733)
- prevent double free in Freetype streaming interface [`212564a`](https://github.com/ImageMagick/ImageMagick6/commit/212564a2693c2e9189d12e11a1d67907ad2cf970)
- eliminate Coverity defects [`6ef3cb2`](https://github.com/ImageMagick/ImageMagick6/commit/6ef3cb2a758a3dd806df968e89a9fd7c51fed4bd)
- fix fill-opacity special case where the fill color alpha is fully transparent [`83bd597`](https://github.com/ImageMagick/ImageMagick6/commit/83bd597344deb87274a774452145654507335690)
- eliminate coverity defects [`68fe465`](https://github.com/ImageMagick/ImageMagick6/commit/68fe465b16694f67f1e09e8c1c7fbaec396e4a41)
- release [`e2d55af`](https://github.com/ImageMagick/ImageMagick6/commit/e2d55af5bad16596e3bb43c10eb47b5bfec435c9)

## [6.9.12-44](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-43...6.9.12-44) - 2022-03-27

### Commits

- ... [`2095de7`](https://github.com/ImageMagick/ImageMagick6/commit/2095de7a1ffeb72fbb8b3dd72e70c2c23c534991)
- https://github.com/ImageMagick/ImageMagick/issues/4974 [`1f860f5`](https://github.com/ImageMagick/ImageMagick6/commit/1f860f52bd8d58737ad883072203391096b30b51)
- https://github.com/ImageMagick/ImageMagick/issues/4975 [`5eb276a`](https://github.com/ImageMagick/ImageMagick6/commit/5eb276ac65c0fbc55546ecbf5f92942f39d7d2ff)
- lastest changes [`70202da`](https://github.com/ImageMagick/ImageMagick6/commit/70202daef0dffb77a48100185724f8eac13d82c4)
- enforce one `id` per MIFF image [`ab0133d`](https://github.com/ImageMagick/ImageMagick6/commit/ab0133d9e5eefbaa8eb8050e1600be63b8734db9)
- latest changes [`34cbd5f`](https://github.com/ImageMagick/ImageMagick6/commit/34cbd5f1249944f8e96b718a9e9632b9b5ac2b2f)
- https://github.com/ImageMagick/ImageMagick/pull/4986 [`29c8abc`](https://github.com/ImageMagick/ImageMagick6/commit/29c8abce0da56b536542f76a9ddfebdaab5b2943)
- reset id [`ee32452`](https://github.com/ImageMagick/ImageMagick6/commit/ee32452ea6b54e3566a82aa60bf2a17de29b48d5)
- reset id [`e87f9fd`](https://github.com/ImageMagick/ImageMagick6/commit/e87f9fdb519be34daeed85f9d9bd98740518d53b)
- over allocate quantum pixel buffer [`db2fd39`](https://github.com/ImageMagick/ImageMagick6/commit/db2fd39c1ba4fc9da61cc874506e28f5822bd82a)
- https://github.com/ImageMagick/ImageMagick/issues/4987 [`7962da1`](https://github.com/ImageMagick/ImageMagick6/commit/7962da1bc92349f205fce473f07ab6c1dffa29e6)
- no suitable delegate utility for CGM or FIG formats [`19b1aa9`](https://github.com/ImageMagick/ImageMagick6/commit/19b1aa98f5e4ba72bf238bceb99fe2855f6dbd16)
- https://github.com/ImageMagick/ImageMagick/issues/4988 [`e6ea587`](https://github.com/ImageMagick/ImageMagick6/commit/e6ea5876e0228165ee3abc6e959aa174cee06680)
- cosmetic [`8192e98`](https://github.com/ImageMagick/ImageMagick6/commit/8192e981094a776529fd37eb1744bc265f73b89b)
- cosmetic [`dfb7339`](https://github.com/ImageMagick/ImageMagick6/commit/dfb73390fdae16eb53000574e2fdcc65e4883061)
- speculative allocation since we don't yet know the quantum type [`cf8f393`](https://github.com/ImageMagick/ImageMagick6/commit/cf8f3935cfcc97a4827fe7f60bb5b1b0de6f7eec)
- pending release [`64ad194`](https://github.com/ImageMagick/ImageMagick6/commit/64ad1943ce394c78a6884bf2064e8d03b5238e05)
- revert [`9d10d1e`](https://github.com/ImageMagick/ImageMagick6/commit/9d10d1e402c71972fbcde2fd3380c94f3ee2989b)
- set quantum extent [`9e2fbee`](https://github.com/ImageMagick/ImageMagick6/commit/9e2fbee19683fca2aca3425fdc45dab8dc4a0054)
- revert [`1811528`](https://github.com/ImageMagick/ImageMagick6/commit/1811528ecccb81cc744a9ec49e1b292edac56aa5)
- pending release [`44a7f86`](https://github.com/ImageMagick/ImageMagick6/commit/44a7f8628ef12e1acf1340cad31c8cd3ffc05d8f)
- release [`b350dd1`](https://github.com/ImageMagick/ImageMagick6/commit/b350dd13b3c748973249f9cb63e431f1e488f2fc)

## [6.9.12-43](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-42...6.9.12-43) - 2022-03-20

### Commits

- ... [`96d197f`](https://github.com/ImageMagick/ImageMagick6/commit/96d197f14932d4ba8a116e06fe306403ea1e32f1)
- https://github.com/ImageMagick/ImageMagick/issues/4927 [`594366f`](https://github.com/ImageMagick/ImageMagick6/commit/594366fd3a5268d0456c4f60c5746a9f586ab035)
- https://github.com/ImageMagick/ImageMagick/issues/4927 [`932cf02`](https://github.com/ImageMagick/ImageMagick6/commit/932cf023db383394c4ec304c95730aed631c57d2)
- no need to check for &lt; 0 [`dead6a8`](https://github.com/ImageMagick/ImageMagick6/commit/dead6a806786eb2712dd76c38e3ff75c2f94997b)
- Changed the format of MAGICK_GIT_REVISION and use this in -version. [`bd49573`](https://github.com/ImageMagick/ImageMagick6/commit/bd495730646575af3c867ed09adc8588061079ab)
- correct date format [`625ff11`](https://github.com/ImageMagick/ImageMagick6/commit/625ff113cc9acf864c56c266471829bb19439299)
- Coders: https://github.com/ImageMagick/ImageMagick/issues/4947 [`78f03b6`](https://github.com/ImageMagick/ImageMagick6/commit/78f03b619d08d7c2e0fcaccab407e3ac93c2ee8f)
- Coders: proper check for out of bounds per https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=45640 [`5468786`](https://github.com/ImageMagick/ImageMagick6/commit/5468786406b323fef6a5fe50bc56dabde3da4130)
- Coders: https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=42549 [`de6ada9`](https://github.com/ImageMagick/ImageMagick6/commit/de6ada9a068b01494bfb848024ed46942da9d238)
- Coders: eliminate compiler warnings [`ee332c5`](https://github.com/ImageMagick/ImageMagick6/commit/ee332c511445a1fb2934f40246c3c958aefd73e9)
- Pull request: https://github.com/ImageMagick/ImageMagick/pull/4963 [`450949e`](https://github.com/ImageMagick/ImageMagick6/commit/450949ed017f009b399c937cf362f0058eacc5fa)
- Coders: PS and EPS %%BoundingBox not being parsed #4961 [`2a67214`](https://github.com/ImageMagick/ImageMagick6/commit/2a67214abc2410931064b1f4e2c01f177d768edf)
- magick: support getentropy() [`d29a057`](https://github.com/ImageMagick/ImageMagick6/commit/d29a057a3689f7b944b879dee92e7d39a33bf3cc)
- build: release [`2d5e8e3`](https://github.com/ImageMagick/ImageMagick6/commit/2d5e8e387e1c6daaf45f8efd1c24ee6a53e70e01)
- getentropy() requires sys/random.h include [`005bac2`](https://github.com/ImageMagick/ImageMagick6/commit/005bac2904c18bc6f03a2ac31bdda51005411355)
- build: pending release [`775c781`](https://github.com/ImageMagick/ImageMagick6/commit/775c7817f3700514173e0655776e0d9465e93d6c)

## [6.9.12-42](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-41...6.9.12-42) - 2022-03-04

### Commits

- ... [`8f1f6c3`](https://github.com/ImageMagick/ImageMagick6/commit/8f1f6c32bfb13ac1e8b8a7ce2f59a28ef06cb18b)
- https://github.com/ImageMagick/ImageMagick/issues/4870 [`8b7b17c`](https://github.com/ImageMagick/ImageMagick6/commit/8b7b17c8fef72dab479e6ca676676d8c5e395dd6)
- https://github.com/ImageMagick/ImageMagick/issues/4876 [`52e5cc1`](https://github.com/ImageMagick/ImageMagick6/commit/52e5cc1988b15b9a6f3d7e9e3b7b72e3a346cfc9)
- ... [`4c2da37`](https://github.com/ImageMagick/ImageMagick6/commit/4c2da37f2bcc98059f44cecf304e8b3c53664bfd)
- canonical copyright notice [`1e5a283`](https://github.com/ImageMagick/ImageMagick6/commit/1e5a28310d73e9c8c29fad113c872351340595a3)
- https://github.com/ImageMagick/ImageMagick/issues/966 [`2db42a9`](https://github.com/ImageMagick/ImageMagick6/commit/2db42a9e1dde7e88dc370deb04a3be48c01dedf5)
- escape \n character [`32a4bf3`](https://github.com/ImageMagick/ImageMagick6/commit/32a4bf395e8201896c0a21f95661766bed41e470)
- https://github.com/ImageMagick/ImageMagick/issues/966 [`d9544e7`](https://github.com/ImageMagick/ImageMagick6/commit/d9544e78bfe55361b7768ddb00eb24b7f33f2137)
- https://github.com/ImageMagick/ImageMagick/issues/4888 [`ba2242d`](https://github.com/ImageMagick/ImageMagick6/commit/ba2242da46bfbd2cc4890486ff147a0113e08735)
- https://github.com/ImageMagick/ImageMagick/issues/4888 [`2eb8b86`](https://github.com/ImageMagick/ImageMagick6/commit/2eb8b8660dac0d647a7045a6af7f3e8fcca1d8f8)
- https://github.com/ImageMagick/ImageMagick/issues/966 [`bb79523`](https://github.com/ImageMagick/ImageMagick6/commit/bb795235696e2ace0f3d0b5703065a4b9a882f04)
- throw exception on reserved filename character (\xff) [`8215fc2`](https://github.com/ImageMagick/ImageMagick6/commit/8215fc2e71513877d3040fbddfd1f16ca54499a7)
- auto-generate the change log from git commit [`553ca1b`](https://github.com/ImageMagick/ImageMagick6/commit/553ca1b6e5bcc7d89af226cecfa6b6197a90a98c)
- Changed trigger for release. [`552bddd`](https://github.com/ImageMagick/ImageMagick6/commit/552bddd79749d8195cf5a1871929076adf9a479e)
- ChangeLog =&gt; ChangeLog.md [`8a6726a`](https://github.com/ImageMagick/ImageMagick6/commit/8a6726af81ac40b41e962cafa8fd014d2659d432)
- Fixed memory leak in ThumbnailImage. [`161f49b`](https://github.com/ImageMagick/ImageMagick6/commit/161f49b3b6a7d3121a566654f12916700d7f2d07)
- pending release [`4f420a4`](https://github.com/ImageMagick/ImageMagick6/commit/4f420a43ce112948baa8de9a1ba56ee7b17afb0f)
- pending release [`dad876f`](https://github.com/ImageMagick/ImageMagick6/commit/dad876ff6b5e873bc59e0661d40e157eb599fcc1)

## [6.9.12-41](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-40...6.9.12-41) - 2022-02-21

### Commits

- ... [`ba6e51f`](https://github.com/ImageMagick/ImageMagick6/commit/ba6e51f8e3b49c3d5015df5c4d152e07a37007aa)
- https://github.com/ImageMagick/ImageMagick/issues/4761 [`77d68d3`](https://github.com/ImageMagick/ImageMagick6/commit/77d68d3e554ecd0e38ceb6a3f1decf65a69362c5)
- https://github.com/ImageMagick/ImageMagick/discussions/4755 [`1e86532`](https://github.com/ImageMagick/ImageMagick6/commit/1e8653229aeea1a6731ca3632bf5963b417312ed)
- https://github.com/ImageMagick/ImageMagick/issues/4843 [`b24793c`](https://github.com/ImageMagick/ImageMagick6/commit/b24793c396083176cbf019a09847ad3ab427e240)
- ... [`cecdf6f`](https://github.com/ImageMagick/ImageMagick6/commit/cecdf6f89642589221edc543144d45c5bde71b77)
- Removed the xtrn coder. [`768f648`](https://github.com/ImageMagick/ImageMagick6/commit/768f648cce36a641b54092d78117435996c74a9a)
- Removed the xtrn coder. [`854e7be`](https://github.com/ImageMagick/ImageMagick6/commit/854e7be5f0ce94c0a431d49a1c82a9eb50916be4)
- ... [`695af8d`](https://github.com/ImageMagick/ImageMagick6/commit/695af8d4be0d25b36129d7b3fdf5a1b991216784)
- fix compiler exception under Cygwin [`32315c9`](https://github.com/ImageMagick/ImageMagick6/commit/32315c92a4e31c0b75fb88548c0bf40242f0e5f1)
- ... [`45d3733`](https://github.com/ImageMagick/ImageMagick6/commit/45d37331ef1a38712740e9bd7090fb855557b7cb)
- remove reference to ImageMagickObject [`d64a152`](https://github.com/ImageMagick/ImageMagick6/commit/d64a15289a17a9d1d9856758f2ba82b75325f370)
- remove references to ImageMagickObject [`1e63c5c`](https://github.com/ImageMagick/ImageMagick6/commit/1e63c5c2d7f2c1d5c6aba0e8935ee855656cbb46)
- ... [`757c88c`](https://github.com/ImageMagick/ImageMagick6/commit/757c88cfe941df0cff8f2fef4681bd2b665c091c)
- pending release [`fd143dc`](https://github.com/ImageMagick/ImageMagick6/commit/fd143dc849b6c191464f40e581b0abe344b6e41e)
- Raise exception when image could not be read but no exception was raised. [`3e15c68`](https://github.com/ImageMagick/ImageMagick6/commit/3e15c68efcb1e6383c93e7dfe38ba6c37e614d1b)
- Whitespace. [`b36de79`](https://github.com/ImageMagick/ImageMagick6/commit/b36de79c6cb913f4423f7eb71901d9f07946f573)
- Removed NTGhostscriptDLL and NTGhostscriptLoadDLL from the private header. [`70b7dfa`](https://github.com/ImageMagick/ImageMagick6/commit/70b7dfaf4d2f75af8b649d542d49374d6f447c11)
- Fixes for installation in a folder that contains non ASCII characters. [`e3d32a2`](https://github.com/ImageMagick/ImageMagick6/commit/e3d32a2bdb9e50ddb2fd5966c847f0726e128815)
- off-by-one fix [`d0a2bc4`](https://github.com/ImageMagick/ImageMagick6/commit/d0a2bc44117217a7619d6ade90af0f40d9321c6e)
- don't over-allocate thread-specific data [`b61069a`](https://github.com/ImageMagick/ImageMagick6/commit/b61069a33bab43a022992b3f7c81a50e06a7b45a)
- pending release [`8a8673a`](https://github.com/ImageMagick/ImageMagick6/commit/8a8673a9bc1a7b915252645f305a65f0c990b491)
- no need for conditional compile [`d5fe059`](https://github.com/ImageMagick/ImageMagick6/commit/d5fe0590573b15208f302d57e0b1c97a60e3d16d)
- rename method to TLS-moniker, thread local storage [`8860c28`](https://github.com/ImageMagick/ImageMagick6/commit/8860c28c64ae2cf5717e309325592c1ccb7cb969)
- cosmetic [`6831beb`](https://github.com/ImageMagick/ImageMagick6/commit/6831bebd3067bddc10e954fe09bc98a3e6947be7)
- cosmetic [`c02d827`](https://github.com/ImageMagick/ImageMagick6/commit/c02d827078d59950e19e169ffeb3d988d0e1185c)
- pending release [`9ce4eba`](https://github.com/ImageMagick/ImageMagick6/commit/9ce4ebad1337a10bc9d6b74bddd57ad7dc3cde70)
- pending release [`b855d8e`](https://github.com/ImageMagick/ImageMagick6/commit/b855d8ec0bb360deb7d80a14b5c1a5a1ffc47ee1)
- https://github.com/ImageMagick/ImageMagick/issues/4865 [`e6d7f78`](https://github.com/ImageMagick/ImageMagick6/commit/e6d7f782fc1b6484c52fe7fb987c06559b489726)
- pending release [`e7418d5`](https://github.com/ImageMagick/ImageMagick6/commit/e7418d54c54b4646505ba95ce6458f352a94debf)
- https://github.com/ImageMagick/ImageMagick/issues/4867 [`8c1bf89`](https://github.com/ImageMagick/ImageMagick6/commit/8c1bf8917a7a23daa6aaa03bb4293fd9ff7859a2)
- pending release [`9b99699`](https://github.com/ImageMagick/ImageMagick6/commit/9b9969944c92ccaf4fa7d34c1c258a794a1e23b9)

## [6.9.12-40](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-39...6.9.12-40) - 2022-02-15

### Commits

- ... [`4fd78b8`](https://github.com/ImageMagick/ImageMagick6/commit/4fd78b838c09c88ff3acf43a0799a002d2f873cf)
- https://github.com/ImageMagick/ImageMagick/issues/4822 [`5a76293`](https://github.com/ImageMagick/ImageMagick6/commit/5a7629343bb280a1a177818e6e40776c7484d649)
- one off when debugging [`cb6374d`](https://github.com/ImageMagick/ImageMagick6/commit/cb6374d6fe7fec6651b1d1dd4ee7ec97c662c610)
- display last debugging character [`e6a76f8`](https://github.com/ImageMagick/ImageMagick6/commit/e6a76f8bfb9a8edfbd4cdc44e79eb080f164cf71)
- alpha is never zero [`ff04a51`](https://github.com/ImageMagick/ImageMagick6/commit/ff04a51f4f89813c319f157c0aa993f36b944815)
- https://github.com/ImageMagick/ImageMagick/issues/4837 [`00e5d3a`](https://github.com/ImageMagick/ImageMagick6/commit/00e5d3a9a033182fcf704e4b1eae9e569fb85244)
- https://github.com/ImageMagick/ImageMagick/issues/4837 [`a339e1f`](https://github.com/ImageMagick/ImageMagick6/commit/a339e1f47dd09d1765e971f7e104d34a2e50785c)
- revert [`dc25885`](https://github.com/ImageMagick/ImageMagick6/commit/dc25885dfb4d516d6ef58ba77bfc47e8799acfed)
- cosmetic [`1da04da`](https://github.com/ImageMagick/ImageMagick6/commit/1da04dabe110e22954b33927567544b33e97b7a7)
- off-by-one fix [`e41e298`](https://github.com/ImageMagick/ImageMagick6/commit/e41e29898936ca76b0def5126771733e0954191e)
- fix unitialized value [`ce4d5cb`](https://github.com/ImageMagick/ImageMagick6/commit/ce4d5cb663cb3d701d63515edbeee561b71eae39)
- https://github.com/ImageMagick/ImageMagick/issues/4841 [`f5aeb09`](https://github.com/ImageMagick/ImageMagick6/commit/f5aeb0989d9889d85b2d66a106a670386872a8c6)
- off-by-one fix [`409d6db`](https://github.com/ImageMagick/ImageMagick6/commit/409d6db86bae76c8f7401dc1c09c4349b8ca8352)
- pending release [`3264d72`](https://github.com/ImageMagick/ImageMagick6/commit/3264d72944d6f2df8f80ecb3d837da1431db37a6)

## [6.9.12-39](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-38...6.9.12-39) - 2022-02-12

### Commits

- ... [`e5ab86b`](https://github.com/ImageMagick/ImageMagick6/commit/e5ab86b9f52a8452fb00099f29a51763a5b114ff)
- possible performance optimization [`1e04814`](https://github.com/ImageMagick/ImageMagick6/commit/1e04814e2e28c9a22f082b5c87cc5cf20642ad0d)
- ... [`bcf9658`](https://github.com/ImageMagick/ImageMagick6/commit/bcf9658a637a7c6993c7203382235fd3fabb7015)
- ... [`fb8b7d6`](https://github.com/ImageMagick/ImageMagick6/commit/fb8b7d60e6469c38b9c16436a7a472d57d9b8562)
- Fixed build error. [`8cb3ec3`](https://github.com/ImageMagick/ImageMagick6/commit/8cb3ec3f676b7b566f0590536894f11fac6cf8b4)
- optimize reading of XPM properties [`cd103b8`](https://github.com/ImageMagick/ImageMagick6/commit/cd103b81ca7814533192f340053b388c6825ec83)
- https://github.com/ImageMagick/ImageMagick/discussions/4813 [`666ab9a`](https://github.com/ImageMagick/ImageMagick6/commit/666ab9ad9552fac12f92d2cf53173bea3d848255)
- Removed methods that have been renamed. [`88f63de`](https://github.com/ImageMagick/ImageMagick6/commit/88f63de88c6242bfdbb669b90f44c1827f71aebf)
- Removed IsAVI check. [`6eb9f96`](https://github.com/ImageMagick/ImageMagick6/commit/6eb9f96e781996b71ead9d25182be0e84bfdb89f)
- cosmetic [`5683607`](https://github.com/ImageMagick/ImageMagick6/commit/56836073a8cc42127b265280dfb0d5dcb4bc915b)
- https://github.com/ImageMagick/ImageMagick/issues/4822 [`0977428`](https://github.com/ImageMagick/ImageMagick6/commit/097742836e252be7aba65c00877722f5eae8e851)
- ... [`e29fbed`](https://github.com/ImageMagick/ImageMagick6/commit/e29fbed480a847fd70671ffb445769cc07f87b40)
- https://github.com/ImageMagick/ImageMagick/issues/4828 [`37ac2f0`](https://github.com/ImageMagick/ImageMagick6/commit/37ac2f0185a2afc88de705937f1e1e57004aa6ba)
- prevent integer overflow [`a69648d`](https://github.com/ImageMagick/ImageMagick6/commit/a69648d9d3eb9855eeb6089a692c689581d85cff)
- Corrected UTF-16 big endian encoding. [`71e590e`](https://github.com/ImageMagick/ImageMagick6/commit/71e590ed3885ef5e2d48918809d8a3a8cfefccba)
- https://github.com/ImageMagick/ImageMagick/issues/4830 [`409d422`](https://github.com/ImageMagick/ImageMagick6/commit/409d42205927c98cbb852ca96e109716f38f04ab)
- update copyright year [`f5cb4ce`](https://github.com/ImageMagick/ImageMagick6/commit/f5cb4ce9319066b5b4740f725d9f0f8a52368be8)
- correct copyright year [`99ef124`](https://github.com/ImageMagick/ImageMagick6/commit/99ef124d080560a9df5a0c177a82c3ccc2ca6ca9)
- pending release [`002c3d7`](https://github.com/ImageMagick/ImageMagick6/commit/002c3d7c493de002eaa605ade574830e7e8d1693)

## [6.9.12-38](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-37...6.9.12-38) - 2022-02-05

### Commits

- check if image extent is NaN [`0608714`](https://github.com/ImageMagick/ImageMagick6/commit/0608714e4b8df32180359ba502990693ccfe3115)
- ... [`0ec8137`](https://github.com/ImageMagick/ImageMagick6/commit/0ec813759359a1a9f4e37a1696bb2f967c917776)
- VID images not permitted when compositing [`f4529c0`](https://github.com/ImageMagick/ImageMagick6/commit/f4529c0dcf3a8f96c438086b28fbef8338cda0b1)
- avoid deep recursion [`513854d`](https://github.com/ImageMagick/ImageMagick6/commit/513854d34c8e505207c4c4a4cb0932ef7770fa05)
- ... [`c726d86`](https://github.com/ImageMagick/ImageMagick6/commit/c726d861a67aadf697eb35b8847f6431b47dec1e)
- https://github.com/ImageMagick/ImageMagick/issues/4793 [`dd65574`](https://github.com/ImageMagick/ImageMagick6/commit/dd655741bb71f7a129757fc0676e8aa328b44dad)
- Corrected setting delay. [`bd7f6d7`](https://github.com/ImageMagick/ImageMagick6/commit/bd7f6d781953b415e7d5f4830feebbe87a54e62f)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=44401 [`e94e616`](https://github.com/ImageMagick/ImageMagick6/commit/e94e616aff39358e09d6ae3180baf3cb59923690)
- https://github.com/ImageMagick/ImageMagick/issues/4807 [`bcbcfeb`](https://github.com/ImageMagick/ImageMagick6/commit/bcbcfeb3b697e8ec1a105dc7c7099f5f9191f172)
- reference https://github.com/ImageMagick/ImageMagick/issues/4807 [`f2ee9a7`](https://github.com/ImageMagick/ImageMagick6/commit/f2ee9a74d52794b4ef9e62e71d4906d5cab9ef27)
- pending release [`fa0b758`](https://github.com/ImageMagick/ImageMagick6/commit/fa0b758566ef994436fc9d9c14b68b433e2dd513)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=44424 [`bbf05a3`](https://github.com/ImageMagick/ImageMagick6/commit/bbf05a3449db3555cc05f4f3cacf172d6a0d35cc)
- release [`b5bb28a`](https://github.com/ImageMagick/ImageMagick6/commit/b5bb28a0ca2e53b668e4057a0cb04166ef781793)

## [6.9.12-37](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-36...6.9.12-37) - 2022-01-29

### Commits

- bump patch level version [`e662b69`](https://github.com/ImageMagick/ImageMagick6/commit/e662b69dd2cb3209339aff3c277493ef18f72a92)
- check for excessive color name length [`1025a9b`](https://github.com/ImageMagick/ImageMagick6/commit/1025a9b0373dd194fc4529424e80396f35b1bbf4)
- restore MPRI URI [`d624f7f`](https://github.com/ImageMagick/ImageMagick6/commit/d624f7f008450eded4f006517e3275647eb69864)
- pending release [`f0b31c1`](https://github.com/ImageMagick/ImageMagick6/commit/f0b31c169c00ad9e688b89e6a17e2678cc91c733)
- permit compositing MPRI images [`4dd4d0d`](https://github.com/ImageMagick/ImageMagick6/commit/4dd4d0df449acb13fb859041b4996af58243e352)
- pending release [`f1e0995`](https://github.com/ImageMagick/ImageMagick6/commit/f1e09958774501f6e39e4b06deed0c351b8158ca)

## [6.9.12-36](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-35...6.9.12-36) - 2022-01-28

### Commits

- It's a new dawn; It's a new day; It's a new life; For ImageMagick [`49ea804`](https://github.com/ImageMagick/ImageMagick6/commit/49ea804be9295c12b457843271042e2e3521750e)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=43967 [`f5f594a`](https://github.com/ImageMagick/ImageMagick6/commit/f5f594abe588bcc6ee870998bc801ede67e5b8b5)
- Added missing version check. [`9cfea23`](https://github.com/ImageMagick/ImageMagick6/commit/9cfea235600550f02b2df61c276c438ab031441e)
- ... [`1ac7d3d`](https://github.com/ImageMagick/ImageMagick6/commit/1ac7d3da9c45ee15ef7421d3ae62943f72f3cdab)
- check for excessive memory request when drawing [`50aeffe`](https://github.com/ImageMagick/ImageMagick6/commit/50aeffee5b880716bc3fbca6edf990a853b04a4d)
- https://github.com/ImageMagick/ImageMagick/issues/4766 [`77fc0b9`](https://github.com/ImageMagick/ImageMagick6/commit/77fc0b952bf505ff10b5abb94b33206f31056e06)
- promote blocksize from int to ssize_t [`ba2e0ef`](https://github.com/ImageMagick/ImageMagick6/commit/ba2e0efa42a0ac656fa4b01beb6500915ee11bcd)
- pending release [`fca98f0`](https://github.com/ImageMagick/ImageMagick6/commit/fca98f0ad524641afd5f0c4bf42852ebaf8c1c27)
- https://github.com/ImageMagick/ImageMagick/issues/4771 [`8e326c6`](https://github.com/ImageMagick/ImageMagick6/commit/8e326c63f27c544e1dbbb1a329256306e93f1a70)
- pending release [`fee44f7`](https://github.com/ImageMagick/ImageMagick6/commit/fee44f7b445cdca56a5ec19a2878608a511098c9)
- PDF unicode title [`bf36be4`](https://github.com/ImageMagick/ImageMagick6/commit/bf36be46887cdc65c8add8c6bfed20a0c4ae290d)
- pending release [`44065d3`](https://github.com/ImageMagick/ImageMagick6/commit/44065d3e7ede7012ab32bb560d838eed9507720d)

## [6.9.12-35](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-34...6.9.12-35) - 2022-01-22

### Commits

- ... [`e8b78e7`](https://github.com/ImageMagick/ImageMagick6/commit/e8b78e7bae67150667f3037932d0b3f1bc00434d)
- improved fix for possible DoS for certain SVG constructs [`84ec305`](https://github.com/ImageMagick/ImageMagick6/commit/84ec30550c3146f525383f18a786a6bbd5028a93)
- cosmetic [`623e681`](https://github.com/ImageMagick/ImageMagick6/commit/623e6813fcfe68729d78cc27b4d9bc77a678c760)
- Removed comment. [`f5bac9b`](https://github.com/ImageMagick/ImageMagick6/commit/f5bac9b20849fc7c540550e15f3ae839faf506fb)
- Fixed Windows build. [`e838900`](https://github.com/ImageMagick/ImageMagick6/commit/e838900d9380feba6900adc7537eea852cd478d5)
- Added checks for invalid PSD channel size. [`e26d718`](https://github.com/ImageMagick/ImageMagick6/commit/e26d718edaf73793c7a0f2f609ecf662fcccd562)
- permit 4GB blocks [`23b4299`](https://github.com/ImageMagick/ImageMagick6/commit/23b42998f5b3345d1915d4222cc2e858badca639)
- https://github.com/ImageMagick/ImageMagick/issues/4629 [`dea9fb3`](https://github.com/ImageMagick/ImageMagick6/commit/dea9fb319c9f4564662e0f1705856854aec01605)
- https://github.com/ImageMagick/ImageMagick/issues/4639 [`2318bfb`](https://github.com/ImageMagick/ImageMagick6/commit/2318bfb4009f8742b4c09007f3c8ba72bac7bf89)
- Fixed possible memory leak. [`e5bee23`](https://github.com/ImageMagick/ImageMagick6/commit/e5bee2335ec13cff0171e9517f862298bb7f0c0a)
- https://github.com/ImageMagick/ImageMagick/issues/4654 [`aee3f00`](https://github.com/ImageMagick/ImageMagick6/commit/aee3f004aa62bafb20dcb7c7c0675ee7d5bf9255)
- Use same checks as in IM7. [`a93c000`](https://github.com/ImageMagick/ImageMagick6/commit/a93c000f4585e9ef3b0a8a8f55bdcc25575e21b7)
- Build ImageMagick on Windows with VisualStudio 2022 instead. [`a9b405b`](https://github.com/ImageMagick/ImageMagick6/commit/a9b405b9e1bd219351d8961c9ccfddbc2a299d3a)
- Allow workflow dispatch. [`809c4ce`](https://github.com/ImageMagick/ImageMagick6/commit/809c4cefefea926887e17f63093a98223c62d857)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=43390 [`2ff94fa`](https://github.com/ImageMagick/ImageMagick6/commit/2ff94fab76c89707ed241d3a85e3881d88d1b032)
- Changed the build of configure to 64-bit. [`f5cb4bb`](https://github.com/ImageMagick/ImageMagick6/commit/f5cb4bb894806c595b08591f7ff755caed117fe6)
- https://github.com/ImageMagick/ImageMagick/issues/4679 [`8854349`](https://github.com/ImageMagick/ImageMagick6/commit/88543494464bf94ef3430ba33bb34c62ba5050d6)
- https://github.com/ImageMagick/ImageMagick/issues/4681 [`21bddc2`](https://github.com/ImageMagick/ImageMagick6/commit/21bddc28dcc31dde7d23b25009e1efbedcbae174)
- eliminate rare memory leak [`cf21bd4`](https://github.com/ImageMagick/ImageMagick6/commit/cf21bd4a4dd173a156c529082b6eb074c6aced71)
- revert [`dada640`](https://github.com/ImageMagick/ImageMagick6/commit/dada640f2732a4ae8e524ac95c1b998cf0102a80)
- ... [`a4d1e39`](https://github.com/ImageMagick/ImageMagick6/commit/a4d1e399130e50698cb1210e95224f7cd301ba8d)
- revert [`46859fd`](https://github.com/ImageMagick/ImageMagick6/commit/46859fda719f814ec7e1fbbc37ed66b6706d4094)
- ... [`bbb86a2`](https://github.com/ImageMagick/ImageMagick6/commit/bbb86a2c59fabc73d0262c70ae71ce80a89b4c5e)
- https://github.com/ImageMagick/ImageMagick/issues/4704 [`25c9e4d`](https://github.com/ImageMagick/ImageMagick6/commit/25c9e4df716f34519d346369892b030ee5155312)
- ... [`f7a43f3`](https://github.com/ImageMagick/ImageMagick6/commit/f7a43f3552a6f47a1258a524ec8ed33250601839)
- https://github.com/ImageMagick/ImageMagick/issues/4660 [`fd1df0b`](https://github.com/ImageMagick/ImageMagick6/commit/fd1df0b69806c4d820c277759b5171795502dd70)
- https://github.com/ImageMagick/ImageMagick/issues/4704 [`9002280`](https://github.com/ImageMagick/ImageMagick6/commit/90022807243230deea06b9dcc874d2a41c611631)
- eliminate C++ compiler warnings [`08dd651`](https://github.com/ImageMagick/ImageMagick6/commit/08dd6515f47bf4276797b46b9c81e016c7c46993)
- fuzzy equality check [`0256b55`](https://github.com/ImageMagick/ImageMagick6/commit/0256b550e7fd2bcec82802f4c349f6e64ad1d06a)
- zero papersize geometry [`4382359`](https://github.com/ImageMagick/ImageMagick6/commit/4382359ee5d87266c25646f68da20d4229d771bd)
- AVIF is supported by the HEIC coder [`2287dca`](https://github.com/ImageMagick/ImageMagick6/commit/2287dca493099e423ca751bf55a3f114fc848a96)
- pending release [`aff974e`](https://github.com/ImageMagick/ImageMagick6/commit/aff974eb0da8eaee7edf3acbe945a2d8bb4a4c8e)
- Added move to use the installed version of Strawberry Perl instead. [`d68e6fa`](https://github.com/ImageMagick/ImageMagick6/commit/d68e6faf1d817c9b4db97b1643226dfce2a90dfc)
- pending release [`d02bc00`](https://github.com/ImageMagick/ImageMagick6/commit/d02bc0072070ef2f33ee6d8acca436a720b9861b)

## [6.9.12-34](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-33...6.9.12-34) - 2021-12-22

### Commits

- ... [`39b8934`](https://github.com/ImageMagick/ImageMagick6/commit/39b8934f42179a4a79b41d3fa141b8fac7064ea2)
- ... [`8093989`](https://github.com/ImageMagick/ImageMagick6/commit/8093989a6bf0ea36a2e81d61400e47c9cdba3032)
- Set the colorspace after the width and height of the image have been checked. [`3fd8496`](https://github.com/ImageMagick/ImageMagick6/commit/3fd8496d027b4b03e622cbf093e0b28d1e30d4ac)
- Corrected method call. [`05259b5`](https://github.com/ImageMagick/ImageMagick6/commit/05259b51165aa26f9ec265e201315391a5a958b4)
- check for unbalanced parenthesis [`6fdd03b`](https://github.com/ImageMagick/ImageMagick6/commit/6fdd03b7fef68cfdb1c0f87d5e0e72a29f2d0336)
- https://github.com/ImageMagick/ImageMagick/issues/4626 [`c10351c`](https://github.com/ImageMagick/ImageMagick6/commit/c10351c16b8d2cabd11d2627a02de522570f6ceb)
- pending release [`0b0cbf7`](https://github.com/ImageMagick/ImageMagick6/commit/0b0cbf7b0f5c2ddcd41c85fc2da64d4771f80018)

## [6.9.12-33](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-32...6.9.12-33) - 2021-12-18

### Commits

- ... [`3deb899`](https://github.com/ImageMagick/ImageMagick6/commit/3deb89958f6787deca910570ff5fb8d27210b554)
- https://github.com/ImageMagick/ImageMagick/security/code-scanning/31 [`094e143`](https://github.com/ImageMagick/ImageMagick6/commit/094e143714873a2903093ea6c128af267ef8c997)
- revert [`7cbce51`](https://github.com/ImageMagick/ImageMagick6/commit/7cbce514e6a0f530b5f50b960f6d95c62c9416f5)
- Improved adjustment of page offset when resizing an image. [`accf336`](https://github.com/ImageMagick/ImageMagick6/commit/accf33670091ef833b45ef5bb913812e16469333)
- Corrected the built-in video encoder and decoder. [`91320cc`](https://github.com/ImageMagick/ImageMagick6/commit/91320cc53f6c5e8b59b5e22e0042d62b230344ba)
- improved adjustment of page offset when resizing an image [`c8bb427`](https://github.com/ImageMagick/ImageMagick6/commit/c8bb4278eb7be195cc45ba08e617987cf34dad1e)
- https://github.com/ImageMagick/ImageMagick/issues/4558 [`fb428af`](https://github.com/ImageMagick/ImageMagick6/commit/fb428af466701e487cfd0f657c78e1f74da4c12b)
- Corrected method name. [`15aadb7`](https://github.com/ImageMagick/ImageMagick6/commit/15aadb7691a3a8cd47cbbae9ca3ec58c01acc3c3)
- Swapped the Sync8BimProfile and the SyncExifProfile methods. [`77b718c`](https://github.com/ImageMagick/ImageMagick6/commit/77b718c3f5d5e39710d227f2bb6a7fb65abd4c57)
- Corrected typecast. [`87ce0d8`](https://github.com/ImageMagick/ImageMagick6/commit/87ce0d8fa8446b142938f1be63cf3e6b866697cf)
- Also sync the exif profile inside the 8bim profile. [`3be80bc`](https://github.com/ImageMagick/ImageMagick6/commit/3be80bc9c9b5e49a6266b680e38d39d5ecaeaadb)
- Restored debug message. [`2ab41fb`](https://github.com/ImageMagick/ImageMagick6/commit/2ab41fbf336faf0fbb9d3217b72c6f6336b7767b)
- https://github.com/ImageMagick/ImageMagick/issues/4587 [`526a3d1`](https://github.com/ImageMagick/ImageMagick6/commit/526a3d19790b753e4d7f63515dc667a3472f9eda)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=42504 [`9f7310b`](https://github.com/ImageMagick/ImageMagick6/commit/9f7310b7a3c80f132c548ffb8f29eea7dabae8c2)
- ... [`add9cb1`](https://github.com/ImageMagick/ImageMagick6/commit/add9cb14e14eef02806715d97abcf5d04a3e55dd)
- pending release [`a518f31`](https://github.com/ImageMagick/ImageMagick6/commit/a518f310bc77991712a53f6984f9f0edce706174)

## [6.9.12-32](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-31...6.9.12-32) - 2021-12-04

### Commits

- ... [`60be1a6`](https://github.com/ImageMagick/ImageMagick6/commit/60be1a6c9698fc970c087b5384da19829b8fb386)
- https://github.com/ImageMagick/ImageMagick/issues/4501 [`fa5c3aa`](https://github.com/ImageMagick/ImageMagick6/commit/fa5c3aa6c111b8c4c83d945e992da95200dbdba6)
- revert memory leak patch [`e735d88`](https://github.com/ImageMagick/ImageMagick6/commit/e735d88c251a4c7ef60c39ae3322fc7b4cbb50f9)
- https://github.com/ImageMagick/ImageMagick/issues/4501 [`936332e`](https://github.com/ImageMagick/ImageMagick6/commit/936332e6b6a5e6105f02b2d9232bcbeafa681eb3)
- https://github.com/ImageMagick/ImageMagick/issues/4501 [`2a29e35`](https://github.com/ImageMagick/ImageMagick6/commit/2a29e35480271e14a0961492867e9d246e64cc05)
- eliminate compiler warning [`63f5b43`](https://github.com/ImageMagick/ImageMagick6/commit/63f5b4329181e70cff1a646229dc3b3ba5a40d69)
- pending release [`be1bc1d`](https://github.com/ImageMagick/ImageMagick6/commit/be1bc1d9650b4530a037d7c2d58d1a5a4b73f04e)
- ... [`c611e8f`](https://github.com/ImageMagick/ImageMagick6/commit/c611e8f5102bbcf20ac0a4fd3e7e719779c60fd9)
- ASAN returns false positives for OMP [`976dba6`](https://github.com/ImageMagick/ImageMagick6/commit/976dba67f1a4352d838a2a9f823812892f8230b5)
- pending release [`3bf73bf`](https://github.com/ImageMagick/ImageMagick6/commit/3bf73bf7e3f846dd6d3e20b843e8a34e8f4f7589)
- pending release [`9e8e460`](https://github.com/ImageMagick/ImageMagick6/commit/9e8e460e7ef26ab6f5666c7292f7b82752a09b7d)
- https://github.com/ImageMagick/ImageMagick/issues/4512 [`4c0fcf3`](https://github.com/ImageMagick/ImageMagick6/commit/4c0fcf39fd51f2c89832767e1befaeda7ff86097)
- pending release [`1832b1d`](https://github.com/ImageMagick/ImageMagick6/commit/1832b1d334ca00e66ad6ff5f115750692cb6b3b7)
- Added check for invalid size. [`94f76dd`](https://github.com/ImageMagick/ImageMagick6/commit/94f76dd2f760241bec51e7d66873e77a58d812ba)
- https://github.com/ImageMagick/ImageMagick/issues/4535 [`9a7d07d`](https://github.com/ImageMagick/ImageMagick6/commit/9a7d07d8b22098210a47cabb99cb58de599bb5ba)
- Added missing checks for the return value of the exr methods. [`5beeab8`](https://github.com/ImageMagick/ImageMagick6/commit/5beeab8a1297dbae1f05f88aeffe26278b744a6f)
- close input file if early exit on exception [`fd51385`](https://github.com/ImageMagick/ImageMagick6/commit/fd513853ac20e6ae784a795fff41cacfe8b54e73)
- https://github.com/ImageMagick/ImageMagick/discussions/4529 [`e35c98c`](https://github.com/ImageMagick/ImageMagick6/commit/e35c98c5ab111284b198d0022ed479d0e6ecef3c)
- pending release [`b5525d6`](https://github.com/ImageMagick/ImageMagick6/commit/b5525d640ea48befa9cfb4e154672d4076f06aec)

## [6.9.12-31](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-30...6.9.12-31) - 2021-11-21

### Commits

- eliminate possible divide by zero [`8c80027`](https://github.com/ImageMagick/ImageMagick6/commit/8c80027ca8d6c84c3ed815059bbf353eb8dc2d58)
- ... [`9e6a637`](https://github.com/ImageMagick/ImageMagick6/commit/9e6a63782e4d22786b82b1db6575181724fdb4f1)
- Removed unnecessary define. [`6722a79`](https://github.com/ImageMagick/ImageMagick6/commit/6722a798f2b4385a293555675be8967890448b38)
- Corrected OpenCL define checks. [`149fb8a`](https://github.com/ImageMagick/ImageMagick6/commit/149fb8a345ccb58cc70d3252be5d0f7cf6850d64)
- pending release [`4976493`](https://github.com/ImageMagick/ImageMagick6/commit/49764932cdb7e0ac966828ce15a819d85ccbeae3)

## [6.9.12-30](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-29...6.9.12-30) - 2021-11-20

### Commits

- ... [`3b2a005`](https://github.com/ImageMagick/ImageMagick6/commit/3b2a005a5a58698d9cb99e48d46ce19d19abfd39)
- https://github.com/ImageMagick/ImageMagick6/issues/168 [`9a70911`](https://github.com/ImageMagick/ImageMagick6/commit/9a70911bc8b3c6f3a49bb54766cfba0e69f2a2fe)
- https://github.com/ImageMagick/ImageMagick6/issues/168 [`7599dd9`](https://github.com/ImageMagick/ImageMagick6/commit/7599dd92e8ad19993a2eb27a2b5103d853bce57f)
- mitigate UBSAN alerts [`1219eac`](https://github.com/ImageMagick/ImageMagick6/commit/1219eac5d3bfb796753597f37412df567f629c08)
- mitigate UBSAN alerts [`99841ed`](https://github.com/ImageMagick/ImageMagick6/commit/99841edc96458bad24754b587de79693da67224b)
- mitigate UBSAN alerts [`a4dec0c`](https://github.com/ImageMagick/ImageMagick6/commit/a4dec0cbdeb1ed2acf79e8efe664cdb2348e524b)
- destroy image list rather than just the first image [`c42cd7c`](https://github.com/ImageMagick/ImageMagick6/commit/c42cd7c143e501aff4d624a2591e7f26ee5d5ce9)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=41172 [`5f77de4`](https://github.com/ImageMagick/ImageMagick6/commit/5f77de42c37c184e6db6bbbad52a34070c5a7a2d)
- https://github.com/ImageMagick/ImageMagick/issues/4495 [`d46d0c6`](https://github.com/ImageMagick/ImageMagick6/commit/d46d0c647aa67bcfffec5dbd456c24b9c66de66e)
- check for NULL index channel [`f63a211`](https://github.com/ImageMagick/ImageMagick6/commit/f63a2117ba05da426d996c0aee92e5b0c7b1f852)
- check if indexes are null [`23bd057`](https://github.com/ImageMagick/ImageMagick6/commit/23bd0570ebb0b845aa62e0c66dd7d822594201ea)
- eliminate compiler warning [`7864d48`](https://github.com/ImageMagick/ImageMagick6/commit/7864d48ddb52c490484a890eea21717cab01c61c)
- check for NULL indexes [`3644f40`](https://github.com/ImageMagick/ImageMagick6/commit/3644f40f41d1bf1134e1d6fcd1f227436d045945)
- check for NULL indexes [`e008625`](https://github.com/ImageMagick/ImageMagick6/commit/e00862551327e0b2c4362d6d8f1b78bb4f3496af)
- pending release [`506ae2c`](https://github.com/ImageMagick/ImageMagick6/commit/506ae2c2e2d4bbb07d4ba4075d06aadccbc675fd)
- less aggressive sanity check [`dda7d0b`](https://github.com/ImageMagick/ImageMagick6/commit/dda7d0bb7d4f675f652fea20dff66778fb2bc88b)
- pending release [`1864067`](https://github.com/ImageMagick/ImageMagick6/commit/1864067f7083a965bc4c4f3ac36ab6976d80a831)

## [6.9.12-29](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-28...6.9.12-29) - 2021-11-14

### Commits

- ... [`c66229f`](https://github.com/ImageMagick/ImageMagick6/commit/c66229fb1a73213f392752050d49084d32032aec)
- latest docs [`f624d40`](https://github.com/ImageMagick/ImageMagick6/commit/f624d406e79ce1d5f600a1ff569bf02d6eccf4b2)
- Use CheckMergedImageAlpha when layer size is zero. [`b614db7`](https://github.com/ImageMagick/ImageMagick6/commit/b614db76102d0f4c38149d2b6c63e091bc975b6b)
- ... [`4efb23e`](https://github.com/ImageMagick/ImageMagick6/commit/4efb23ee93a2026434e5b0253ddb9c3622c1b1ab)
- pending release [`4dbdd3b`](https://github.com/ImageMagick/ImageMagick6/commit/4dbdd3bd7d4cb95bc883010d70d0e31d69308536)
- ... [`8867bad`](https://github.com/ImageMagick/ImageMagick6/commit/8867bada8703071aa5356240d677b2ac1069ff3e)
- ... [`04c02b3`](https://github.com/ImageMagick/ImageMagick6/commit/04c02b3ad4ae57a28c87a094fd72f153b6dc49bb)
- Corrected detection of the CMYK colorspace. [`af56076`](https://github.com/ImageMagick/ImageMagick6/commit/af56076082b5703d65f754a501876d082743a0ab)
- Improved detection of %%. [`cddc5be`](https://github.com/ImageMagick/ImageMagick6/commit/cddc5be6a7150e9c47fd155b402fc896e1d9d0b6)
- early exit on exception [`b272aca`](https://github.com/ImageMagick/ImageMagick6/commit/b272acab91444f2115099fe51ee6c91bb4db5d50)
- https://github.com/ImageMagick/ImageMagick/issues/4452 [`ba084f6`](https://github.com/ImageMagick/ImageMagick6/commit/ba084f6bda2edbacf1df824bb214728234ffaa86)
- pending release [`efe0cae`](https://github.com/ImageMagick/ImageMagick6/commit/efe0caec013e87837c29a83e57e5ea7397ce8645)

## [6.9.12-28](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-27...6.9.12-28) - 2021-10-29

### Commits

- ... [`dd1dc33`](https://github.com/ImageMagick/ImageMagick6/commit/dd1dc3392ee1ec775f9d53d2fe306e458dadaef2)
- ... [`e10fc76`](https://github.com/ImageMagick/ImageMagick6/commit/e10fc76ab4c7850547271a73d1b1c7ebebb691be)
- Fix stack overflow when parsing malicious ps image file. [`f74b2b1`](https://github.com/ImageMagick/ImageMagick6/commit/f74b2b19d13df6b61b5ede33aa7249dcb0f496a5)
- cosmetic [`d480691`](https://github.com/ImageMagick/ImageMagick6/commit/d480691c7d0ad3f16ff94148e781cbaff05ed1be)
- pending release [`af2ee30`](https://github.com/ImageMagick/ImageMagick6/commit/af2ee30d2201829812864d7d8aadee0e46cd5d91)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=40451 [`ba7e11c`](https://github.com/ImageMagick/ImageMagick6/commit/ba7e11c5ea554317c28977ff6e5afc4f050a7ae1)
- pending release [`f59af4f`](https://github.com/ImageMagick/ImageMagick6/commit/f59af4f713acf87b7279e68c01ac9579fea8793a)
- pending release [`0ca0004`](https://github.com/ImageMagick/ImageMagick6/commit/0ca000449de02d87e3fccba10255472417a4d3dc)
- ... [`4b5c30c`](https://github.com/ImageMagick/ImageMagick6/commit/4b5c30c0b879dc4c670c27f53721df60896724c2)
- pending release [`1898d52`](https://github.com/ImageMagick/ImageMagick6/commit/1898d52023601f8ea5bdb583f9dd2b3a435572cb)

## [6.9.12-27](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-26...6.9.12-27) - 2021-10-25

### Commits

- ... [`60fcc24`](https://github.com/ImageMagick/ImageMagick6/commit/60fcc24991c45628286b8a88ccd5983d4979626d)
- pending release [`b6fe79f`](https://github.com/ImageMagick/ImageMagick6/commit/b6fe79f95ebd91a0439cbb7adb4602c4d4aa154e)

## [6.9.12-26](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-25...6.9.12-26) - 2021-10-24

### Commits

- :1 [`cc76510`](https://github.com/ImageMagick/ImageMagick6/commit/cc765107a9c7e19607e7fd18feb89a22a563ebb4)
- ... [`c4b9474`](https://github.com/ImageMagick/ImageMagick6/commit/c4b94746cb97fc81b0b552e14f4e462449e567b5)
- Corrected versions in ChangeLog. [`7e972cc`](https://github.com/ImageMagick/ImageMagick6/commit/7e972cc7157ddaf638c8301945058970af0c114f)
- Correct more version numbers. [`b0a8b26`](https://github.com/ImageMagick/ImageMagick6/commit/b0a8b2655487ee5b6248897e5c955b8a44bfc790)
- https://github.com/ImageMagick/ImageMagick/issues/4372 [`2466e9a`](https://github.com/ImageMagick/ImageMagick6/commit/2466e9a94e42b2511ef7016259a72a714808f9fe)
- eliminate compiler warning [`8afbdbc`](https://github.com/ImageMagick/ImageMagick6/commit/8afbdbc36fe128383b4fce3374c080ac34177b15)
- https://github.com/ImageMagick/ImageMagick/issues/4378 [`c661299`](https://github.com/ImageMagick/ImageMagick6/commit/c661299cd1ff36d8783641cb4cffdffb0fd9041d)
- https://github.com/ImageMagick/ImageMagick/issues/4379 [`199a858`](https://github.com/ImageMagick/ImageMagick6/commit/199a8586fd1ab273b25dae3f75ff131f4b302ceb)
- ... [`6fe9741`](https://github.com/ImageMagick/ImageMagick6/commit/6fe9741ec186b9893bc87d39e83d0d705fe0fad5)
- adjust metrics is no longer sensitive to gravity [`6dc9251`](https://github.com/ImageMagick/ImageMagick6/commit/6dc9251f0dcc11d29dbb90f430431b553df46f35)
- test release [`01e79c2`](https://github.com/ImageMagick/ImageMagick6/commit/01e79c207608bb7eacd4b6710663213773684dcd)
- fix stack overflow when parsing malicious tiff image [`85a370c`](https://github.com/ImageMagick/ImageMagick6/commit/85a370c79afeb45a97842b0959366af5236e9023)
- pending release [`fd247de`](https://github.com/ImageMagick/ImageMagick6/commit/fd247de75a1f271474294cc97c09f291e58f2be3)
- ... [`7671137`](https://github.com/ImageMagick/ImageMagick6/commit/76711376db504e9c786426e9381021889b00590e)
- pending release [`adf4467`](https://github.com/ImageMagick/ImageMagick6/commit/adf446722724ea7cad8ebc6046e87df82aae4f05)
- slight performance optimization [`627cf43`](https://github.com/ImageMagick/ImageMagick6/commit/627cf4307b93d5185fe877db8ebb51236043f350)
- Revert adjustment of the y1 value [`122366e`](https://github.com/ImageMagick/ImageMagick6/commit/122366e570731f71c90e82f219c43d78864597a3)
- revert optimization [`07c8384`](https://github.com/ImageMagick/ImageMagick6/commit/07c838431ab2cd620daf1d43e35f8a3f0b23b7a5)
- pending release [`a85dee3`](https://github.com/ImageMagick/ImageMagick6/commit/a85dee3187419ab8c8dc1385b0be9bd9c51c731c)
- https://oss-fuzz.com/testcase-detail/6308942275805184 [`5c82207`](https://github.com/ImageMagick/ImageMagick6/commit/5c822075c884a488242d8d5558964a087cc9db99)
- pending release [`3430fb8`](https://github.com/ImageMagick/ImageMagick6/commit/3430fb87b5714e3d50717497be71a0531600da76)
- pending release [`175f33e`](https://github.com/ImageMagick/ImageMagick6/commit/175f33e13311562f51ae7b1631af65bb0ee29676)

## [6.9.12-25](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-24...6.9.12-25) - 2021-10-10

### Commits

- ... [`cfcd23e`](https://github.com/ImageMagick/ImageMagick6/commit/cfcd23ee92152228ba36ac12d6fc0a6ec34d41c0)
- https://github.com/ImageMagick/ImageMagick/discussions/4311 [`f6fdd03`](https://github.com/ImageMagick/ImageMagick6/commit/f6fdd03216d401b7e3b558218f7805b61d2cecc5)
- ... [`24961a9`](https://github.com/ImageMagick/ImageMagick6/commit/24961a9e25ac31b7ddd42eb8f1c130717971da16)
- https://github.com/ImageMagick/ImageMagick/issues/4314 [`c8bba5b`](https://github.com/ImageMagick/ImageMagick6/commit/c8bba5bf458c63486417c6f0084ce383c89d78b1)
- don't adjust metrics if gravity is undefined [`79c537c`](https://github.com/ImageMagick/ImageMagick6/commit/79c537c7bdfe0f71b4354ace4d9c9976c29b4c4a)
- Moved using namespace std after ImageMagick header files to fix issues when enabling ISO C++ 17 and ISO C17 [`2c96ab5`](https://github.com/ImageMagick/ImageMagick6/commit/2c96ab5d098fcf3d2002378355bc2ad3eaccaddf)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=39708 [`5569c6c`](https://github.com/ImageMagick/ImageMagick6/commit/5569c6cc38ea99d9cba667deaddf09ba1ec42005)
- fix ANSI compiler error [`94119fe`](https://github.com/ImageMagick/ImageMagick6/commit/94119febc83c74913017289e5060e1e5ccf378d4)
- ... [`48e52d0`](https://github.com/ImageMagick/ImageMagick6/commit/48e52d0ef0ce365a5a6e7c4d20cff582be835786)
- pending release [`af67f12`](https://github.com/ImageMagick/ImageMagick6/commit/af67f1234b95fcad2fc28560fb8136defc16108a)

## [6.9.12-24](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-23...6.9.12-24) - 2021-10-03

### Commits

- ... [`f4277c4`](https://github.com/ImageMagick/ImageMagick6/commit/f4277c460e804659535de8e2d8dd9507ab50bb2f)
- ... [`92194b2`](https://github.com/ImageMagick/ImageMagick6/commit/92194b2ac097619013e2be312b0121c0f75911a9)
- https://github.com/ImageMagick/ImageMagick/discussions/4227 [`1c5e41a`](https://github.com/ImageMagick/ImageMagick6/commit/1c5e41a934fd40ce86f37ecee6b54a6940183f1e)
- check return status [`cca5a6a`](https://github.com/ImageMagick/ImageMagick6/commit/cca5a6a3f9eacd6c5db570f90dcd3b73a30b2f59)
- ignore zero-length profiles [`94cc6fd`](https://github.com/ImageMagick/ImageMagick6/commit/94cc6fd1c2f3ad739903726ec7e63d31a2b3d747)
- Silence warning. [`32bda8b`](https://github.com/ImageMagick/ImageMagick6/commit/32bda8bb2132fad29eb6e175d3da92e45f9c25af)
- Fixed build error. [`78e0310`](https://github.com/ImageMagick/ImageMagick6/commit/78e03105e90cd4ac5cbe2970a31a13f66c1270bf)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=39091 [`a96f221`](https://github.com/ImageMagick/ImageMagick6/commit/a96f221bfa150943d0f63b6b44910c9abd8988b2)
- https://github.com/ImageMagick/ImageMagick/issues/4278 [`4748ccc`](https://github.com/ImageMagick/ImageMagick6/commit/4748ccc31888db1e8610084b611710e7e2dadbfe)
- Revert patch because this breaks font rendering for other fonts. [`c55ddb1`](https://github.com/ImageMagick/ImageMagick6/commit/c55ddb1d646b1540afafd918be89eef69d83b467)
- Use same code as IM7. [`770902f`](https://github.com/ImageMagick/ImageMagick6/commit/770902feba3806065e77e477d3b796a185e23a82)
- Correction of the bounds measurements. [`fd9443b`](https://github.com/ImageMagick/ImageMagick6/commit/fd9443b46cb0254f1a6908be2738950d402169ab)
- Adjust the x1 offset of the bounds to make sure a font is rendered inside the canvas. [`1746362`](https://github.com/ImageMagick/ImageMagick6/commit/17463624f35b293f5e1689b8039bcdae96bdd8d1)
- Whitespace. [`d338817`](https://github.com/ImageMagick/ImageMagick6/commit/d3388174b0603040fd78d681fa85cf1080bef493)
- cosmetic [`d2b4807`](https://github.com/ImageMagick/ImageMagick6/commit/d2b4807f8eefb98f150901f941f6a1eea892f867)
- Correct replacement of spaces that use more than one octet. [`1d59719`](https://github.com/ImageMagick/ImageMagick6/commit/1d597191bd1f45d05ff041c89b7e3f8759e9eaf5)
- Added extra check to prevent replacing a non-breaking space with a newline. [`6e82f6f`](https://github.com/ImageMagick/ImageMagick6/commit/6e82f6f182f585ecc1cc70cd3fe7c5adb6c6c5ea)
- Space pointer was still pointing to the old string. [`96f65f4`](https://github.com/ImageMagick/ImageMagick6/commit/96f65f410afee03d45563c5a5fe01f4496d9b581)
- Cosmetic. [`7467737`](https://github.com/ImageMagick/ImageMagick6/commit/74677375e48303e8d3355a1cd63bdd5ee0e90269)
- argument is const [`4137ebc`](https://github.com/ImageMagick/ImageMagick6/commit/4137ebce1e559a483bb50c6aab283a30a938d63d)
- pending release [`c15d3ae`](https://github.com/ImageMagick/ImageMagick6/commit/c15d3aef8ffe50174763ef00c5780e3d6c774232)

## [6.9.12-23](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-22...6.9.12-23) - 2021-09-18

### Commits

- ... [`a9b45b4`](https://github.com/ImageMagick/ImageMagick6/commit/a9b45b47282987cd0df488ed597e7b95179960c9)
- Don't set the resolution when the cropbox is used. [`de18836`](https://github.com/ImageMagick/ImageMagick6/commit/de18836f1e1ded1395df589e5977c1aa762b486c)
- Added link to advisory. [`bd43241`](https://github.com/ImageMagick/ImageMagick6/commit/bd432413b03d7eb01ad5dcb14127910b7f80ff4c)
- Give the buffer a proper size instead of "over allocating". [`ecd4719`](https://github.com/ImageMagick/ImageMagick6/commit/ecd4719848da7562d3724e6f1b7bf24d1b72f1fc)
- Added missing null checks. [`c7039d2`](https://github.com/ImageMagick/ImageMagick6/commit/c7039d20a2fe018f041e40459d722188293012c5)
- https://github.com/ImageMagick/ImageMagick/issues/4235 [`eef08cc`](https://github.com/ImageMagick/ImageMagick6/commit/eef08ccf4da69848a6f475806f23711577f62c9e)
- pending release [`54a7092`](https://github.com/ImageMagick/ImageMagick6/commit/54a70929c2ad8df2321d4b3fc9c7d1b986ddaa2b)
- Added missing bom. [`bd9fb58`](https://github.com/ImageMagick/ImageMagick6/commit/bd9fb58de3d9e3847054ccc7ff5caba72cd5877d)
- pending release [`4230c6e`](https://github.com/ImageMagick/ImageMagick6/commit/4230c6e6ab33f8ccaff98529284a6285dc10ec61)

## [6.9.12-22](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-21...6.9.12-22) - 2021-09-12

### Commits

- ... [`75e8372`](https://github.com/ImageMagick/ImageMagick6/commit/75e83721e27b60c7354cb3ec58205a9458999dd5)
- ... [`a6f6ee2`](https://github.com/ImageMagick/ImageMagick6/commit/a6f6ee269de56892b35ffbc03ab1accb4f593be9)
- Added yml to the .editorconfig [`06c089b`](https://github.com/ImageMagick/ImageMagick6/commit/06c089b3fe5438882d54cc2ad4dbc7394b852643)
- Use yaml template instead. [`edf63d3`](https://github.com/ImageMagick/ImageMagick6/commit/edf63d36a7af9468aa07ca2a4c7b9a98db67c1ec)
- Removed travis CI link. [`c3b1c13`](https://github.com/ImageMagick/ImageMagick6/commit/c3b1c1334809ad132dddbdfac91618b144fce796)
- Changed build status link [`412d49b`](https://github.com/ImageMagick/ImageMagick6/commit/412d49b2b2a733401a469b7e658a1113e720c550)
- Added donate badge. [`a3d7d3f`](https://github.com/ImageMagick/ImageMagick6/commit/a3d7d3f1926d060f8acb4417deed015a01efad01)
- https://github.com/ImageMagick/ImageMagick/issues/4059 [`9d97e95`](https://github.com/ImageMagick/ImageMagick6/commit/9d97e95150ed3cd7ddfc478248e48b9c0d40f56b)
- Minor optimization when nothing will change. [`bfbf998`](https://github.com/ImageMagick/ImageMagick6/commit/bfbf9988fd9350a6a4da03daa011539204eecdee)
- Removed newline. [`8cc488a`](https://github.com/ImageMagick/ImageMagick6/commit/8cc488aaca954aa26406678a0032f40561a3c9b4)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=38401 [`61c3f46`](https://github.com/ImageMagick/ImageMagick6/commit/61c3f4697b2915b10123c11b09f6cf58abe0c07e)
- Moved RSVG rendering to a separate method. [`1dc463e`](https://github.com/ImageMagick/ImageMagick6/commit/1dc463eb50f48b9bd4f06530021f4fe52376e5d4)
- Moved MSVG rendering to a separate method. [`a39da2b`](https://github.com/ImageMagick/ImageMagick6/commit/a39da2b112d2f36d78c5d79a821216385be7f8f3)
- Added extra policy check. [`899d06f`](https://github.com/ImageMagick/ImageMagick6/commit/899d06fb1a97083bddda51cc88abc0f79841667e)
- Fixed incorrect check when module is used as the domain in policy.xml that would allow the use of a disabled module. [`8cd2fcd`](https://github.com/ImageMagick/ImageMagick6/commit/8cd2fcd33460826628a7590dc3ce74d7785e1598)
- Added missing policy checks in RegisterStaticModules. [`69ea558`](https://github.com/ImageMagick/ImageMagick6/commit/69ea5587de17ef89476be47a3cb7f855c0355a74)
- Added early exists. [`005af2a`](https://github.com/ImageMagick/ImageMagick6/commit/005af2a1557c8b49bf1116c380435c8064f9f70c)
- Use AllPolicyRights instead. [`b60e171`](https://github.com/ImageMagick/ImageMagick6/commit/b60e17133b982d28816386b83174c2bc06dd39bd)
- Revert break to make it possible to use and allow list. [`10c0f5b`](https://github.com/ImageMagick/ImageMagick6/commit/10c0f5b31bbea82ebd219a0da201a99a2e874c52)
- Use the correct rights. [`428e685`](https://github.com/ImageMagick/ImageMagick6/commit/428e68597fa904d0bdc133d878e12acd7dc60fa3)
- Clean up the remaining PDF files if reading one of the files fails. [`3177df6`](https://github.com/ImageMagick/ImageMagick6/commit/3177df671ee3904bdfe09c05d297fa1580253e98)
- pending release [`83b8cb1`](https://github.com/ImageMagick/ImageMagick6/commit/83b8cb1d99f0f842be50007572c7ecdb588e292d)
- Also set RGB channels when reading the image (#167). [`4282b98`](https://github.com/ImageMagick/ImageMagick6/commit/4282b98eb645351ddf122faa67c94610718595dc)
- Added missing call to ConstrainColormapIndex. [`02ce9e1`](https://github.com/ImageMagick/ImageMagick6/commit/02ce9e1bbba067b2ebcc18d07456a22570cbf5f2)
- pending release [`be2ebac`](https://github.com/ImageMagick/ImageMagick6/commit/be2ebac260ba43ede0b3beb5820a5d6492c35481)
- https://github.com/ImageMagick/ImageMagick/issues/2579 [`843fd11`](https://github.com/ImageMagick/ImageMagick6/commit/843fd110d7d3b0fa5e00c553290739fde2778ab1)
- pending release [`9146746`](https://github.com/ImageMagick/ImageMagick6/commit/9146746f54a24775225e541edc58364ab13e0126)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=38573 [`c4bdacf`](https://github.com/ImageMagick/ImageMagick6/commit/c4bdacff93e145dc1dd282cca3b04127ceb71bf4)
- check for EOF [`b3bc44a`](https://github.com/ImageMagick/ImageMagick6/commit/b3bc44a3211edfa701075e3a178bb434050bb785)
- check for EOF [`ae88f07`](https://github.com/ImageMagick/ImageMagick6/commit/ae88f07cd31bdbb671270349abdc48d9ca6463fb)
- pending release [`f48b623`](https://github.com/ImageMagick/ImageMagick6/commit/f48b6233e976f56a499a49c55b5f3f26c11451f5)

## [6.9.12-21](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-20...6.9.12-21) - 2021-09-04

### Commits

- ... [`397b5c3`](https://github.com/ImageMagick/ImageMagick6/commit/397b5c32487efdc5eb7daf206c6317fb670bad16)
- ./configure --help no longer lists -disable-assert twice [`0aab306`](https://github.com/ImageMagick/ImageMagick6/commit/0aab3061aad8211bcec1eb0f4e479414c8a9a3f1)
- https://github.com/ImageMagick/ImageMagick/issues/4121 [`6ba45df`](https://github.com/ImageMagick/ImageMagick6/commit/6ba45df1e4c67d9897262a7ff5706eb404f2ea7f)
- tweak the bilevel image type [`473c7cd`](https://github.com/ImageMagick/ImageMagick6/commit/473c7cd850bdc40c2d1e8e72c4d3b073f1079138)
- https://github.com/ImageMagick/ImageMagick/issues/4105 [`3afc3bc`](https://github.com/ImageMagick/ImageMagick6/commit/3afc3bc9d97ec424bd92ab5c74f090586d91fa0b)
- Minor changes to the formatting of the parentheses. [`278a93e`](https://github.com/ImageMagick/ImageMagick6/commit/278a93e8940eff474a083b42dde39a0c7da1c85e)
- Use different values per channel for scale and translate. [`109e236`](https://github.com/ImageMagick/ImageMagick6/commit/109e236860e35212a90b5eb6b93a6662ca208233)
- Add -dPrinted=false to the Ghostscript options (#4019) [`5f82ea4`](https://github.com/ImageMagick/ImageMagick6/commit/5f82ea411e7e1190f2f7aed8a0b1c97a42b6bd58)
- Added .editorconfig [`afad655`](https://github.com/ImageMagick/ImageMagick6/commit/afad65584be6d6d25902599b44f4c20c9a747692)
- Use link for the Windows build instructions instead. [`d8da2c5`](https://github.com/ImageMagick/ImageMagick6/commit/d8da2c53bdc4a738017a8ba346ab523935878faa)
- Add -HDRI to the quantum in the version string when HDRI is enabled. [`423a801`](https://github.com/ImageMagick/ImageMagick6/commit/423a8014dfa4705ebd8ec057ea78d99c224871d7)
- https://oss-fuzz.com/testcase-detail/6502669439598592 [`995de33`](https://github.com/ImageMagick/ImageMagick6/commit/995de330310dd35531165d9471fe4d31e0fa79ae)
- pending release [`9eb3b4e`](https://github.com/ImageMagick/ImageMagick6/commit/9eb3b4ea7b66e515283c0f9b5158c0c2f368c324)
- initialize buffer before calling TIFFGetField() [`ce2f067`](https://github.com/ImageMagick/ImageMagick6/commit/ce2f0676f8766343ae2322ace7311a53c7ae6d97)
- Use UTC date as requested in #166. [`e0967ea`](https://github.com/ImageMagick/ImageMagick6/commit/e0967eae28b4594f08c0a443ee53ac15390cff4a)
- pending release [`c4ed7a2`](https://github.com/ImageMagick/ImageMagick6/commit/c4ed7a29cf8695a67341175a329532947bc50b54)

## [6.9.12-20](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-19...6.9.12-20) - 2021-08-22

### Commits

- ... [`aebaac6`](https://github.com/ImageMagick/ImageMagick6/commit/aebaac62a29393e35d3c20715056cb74f6792e13)
- timeb.h is deprecated [`827ba53`](https://github.com/ImageMagick/ImageMagick6/commit/827ba5310372558385feb91a03afda829928a25e)
- eliminate compiler warning [`1c9bcc6`](https://github.com/ImageMagick/ImageMagick6/commit/1c9bcc67803f7130afda8f2caa8bd8a5f1999dde)
- reset image structure magick member [`e2045ec`](https://github.com/ImageMagick/ImageMagick6/commit/e2045ec83b5f709decf50c762ceac843e749d52e)
- optimize on grayscale detection [`e38fce1`](https://github.com/ImageMagick/ImageMagick6/commit/e38fce1ef0f7b569ec664a4b228335e34e037ae0)
- grayscale images were not being written properly [`84e8b18`](https://github.com/ImageMagick/ImageMagick6/commit/84e8b18294907a1232b216d89a60008341dfbc5a)
- check if colorspace is incompatible before transforming it to sRGB [`fdf7e64`](https://github.com/ImageMagick/ImageMagick6/commit/fdf7e64ed09666a0c8f3588b47d302b01a7cdeaa)
- reduce memory moves [`0132164`](https://github.com/ImageMagick/ImageMagick6/commit/0132164f33ea82daf732f3923c2fb141cb834dcc)
- ... [`92a2023`](https://github.com/ImageMagick/ImageMagick6/commit/92a2023362cf5b2e31df3b9331015a3093deb65f)
- heap-based buffer overflow in TIFF coder (alert from Hunter Mitchell) [`e1fbcdf`](https://github.com/ImageMagick/ImageMagick6/commit/e1fbcdf3aad96d51db65c1601117396eac665a6d)
- heap-based buffer overflow in TIFF coder (alert from Hunter Mitchell) [`35b88c9`](https://github.com/ImageMagick/ImageMagick6/commit/35b88c9166bc1b3ce8893f52217bae00d8e2c532)
- heap-based buffer overflow in TIFF coder (alert from Hunter Mitchell) [`f90a091`](https://github.com/ImageMagick/ImageMagick6/commit/f90a091c7dd12cc53b0999bf49d1c80651534eea)
- eliminate improper assertion [`78c72ee`](https://github.com/ImageMagick/ImageMagick6/commit/78c72ee91c93c4d10f89de781a711bf4e53dfcd9)
- Whitespace [`4d1d0a6`](https://github.com/ImageMagick/ImageMagick6/commit/4d1d0a6a6adc8433126ec912c87336c797f92735)
- Only run the OpenCL benchmark when OpenCL is enabled. [`a04e6c4`](https://github.com/ImageMagick/ImageMagick6/commit/a04e6c49bdc19d9918d5a588ea3fd95f39dcd379)
- mean is already computed, don't compute it again [`b1a8609`](https://github.com/ImageMagick/ImageMagick6/commit/b1a86095382b696ffef5a286b3cdb2ecf1599683)
- the -format option now respects the -channel argument [`6dc7e94`](https://github.com/ImageMagick/ImageMagick6/commit/6dc7e946ad28bc74f0385f32409382d2c290f6c2)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=36990 [`9aa9170`](https://github.com/ImageMagick/ImageMagick6/commit/9aa91709d2b9ec1b98398e081e2fb67bb7e1718e)
- https://github.com/ImageMagick/ImageMagick/issues/4059 [`63037e7`](https://github.com/ImageMagick/ImageMagick6/commit/63037e7bbf33574513126f5aef0acf3416146a93)
- https://github.com/ImageMagick/ImageMagick/issues/4059 [`37b4985`](https://github.com/ImageMagick/ImageMagick6/commit/37b49851335e9df91de7cdf763d27768c85c69e3)
- https://github.com/ImageMagick/ImageMagick/issues/4059 [`54df923`](https://github.com/ImageMagick/ImageMagick6/commit/54df923634871204a7a371b9523ab63d67cc37d1)
- https://github.com/ImageMagick/ImageMagick/issues/4059 [`41c9434`](https://github.com/ImageMagick/ImageMagick6/commit/41c9434f427bcbba9163f4550cd034a6d8363fb9)
- Use &amp; instead. [`8a23eb2`](https://github.com/ImageMagick/ImageMagick6/commit/8a23eb2603186c704f30d4b2f17bdefa5d6822d3)
- stop parsing after exception [`44c3bfc`](https://github.com/ImageMagick/ImageMagick6/commit/44c3bfc788dd4c94682093d480c514ab38543a2f)
- stop parsing on exception [`b915afb`](https://github.com/ImageMagick/ImageMagick6/commit/b915afb73148a8da5bca4a018a43c0432873d7fc)
- pending release [`bf9a427`](https://github.com/ImageMagick/ImageMagick6/commit/bf9a4278c183d2713894d0ff1d4e97232cd2d70e)
- pending release [`4e5510e`](https://github.com/ImageMagick/ImageMagick6/commit/4e5510e020300678a4ea20a4e35348444981cba5)
- Use new solution that is already upgrade to VS2019. [`b9ca6d9`](https://github.com/ImageMagick/ImageMagick6/commit/b9ca6d96820f7f2278515f6bfb26b72c42e1338b)
- pending release [`d49be7f`](https://github.com/ImageMagick/ImageMagick6/commit/d49be7fbb7667ec214cd00a16145d7f4e3f1606e)
- pending release [`1e43b29`](https://github.com/ImageMagick/ImageMagick6/commit/1e43b291a5825520860b92acb3f7b52ba6145805)
- pending release [`0f1b20c`](https://github.com/ImageMagick/ImageMagick6/commit/0f1b20cf7eaa687847c1da3356961eb44e807911)

## [6.9.12-19](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-18...6.9.12-19) - 2021-07-18

### Commits

- ... [`45df407`](https://github.com/ImageMagick/ImageMagick6/commit/45df407647856e7b5750767e49885b2f32a29c36)
- https://github.com/ImageMagick/ImageMagick/issues/3896 [`f939ee0`](https://github.com/ImageMagick/ImageMagick6/commit/f939ee00031464bd30cc69dcab8777f39ee8fbb8)
- ... [`3b491b8`](https://github.com/ImageMagick/ImageMagick6/commit/3b491b852a6f692ebc3ace6fee8ceb7ceb0adde9)
- remove virtual canvas offset from similarity image [`1f974fd`](https://github.com/ImageMagick/ImageMagick6/commit/1f974fd9eb285da31989e97d51fca67648643ef2)
- ... [`b847557`](https://github.com/ImageMagick/ImageMagick6/commit/b847557488c072763c2a0ecf62d0cfac5748353b)
- ... [`d09e86f`](https://github.com/ImageMagick/ImageMagick6/commit/d09e86f7d23784a2e8156ad7341a4221f0034d83)
- ... [`d881b80`](https://github.com/ImageMagick/ImageMagick6/commit/d881b800c7f768bb5926e0ad730401bd866865cc)
- Fixed writing the iptc information when it is not stored as long. [`f4feb3e`](https://github.com/ImageMagick/ImageMagick6/commit/f4feb3eef7d1013f90babd21dee51736a21be1b2)
- https://github.com/ImageMagick/ImageMagick/issues/3951 [`e924a55`](https://github.com/ImageMagick/ImageMagick6/commit/e924a55afa85eff1780ad78d875f6429a50c4c11)
- call wand genesis / terminus rather than core [`c4f26fb`](https://github.com/ImageMagick/ImageMagick6/commit/c4f26fbfd50bdb47397977758dc770f92b35a4bd)
- pending release [`c0e73a4`](https://github.com/ImageMagick/ImageMagick6/commit/c0e73a46b330d6f58dd0f5bb5ecf7c9287812acb)
- revert; keep CoreGenesis/CoreTerminus pairs; destroy wand ids [`2f3cc2c`](https://github.com/ImageMagick/ImageMagick6/commit/2f3cc2cf8339f1defd4215efcb320119de6ac1df)
- install wand.h header that defines DestroyWandIDs() [`c2d788c`](https://github.com/ImageMagick/ImageMagick6/commit/c2d788c52ab9824c938af0a85ae83281d4c9c0a4)
- pending release [`5b9a9db`](https://github.com/ImageMagick/ImageMagick6/commit/5b9a9dbbe0c5b1654ff3185dee96fae0f0514295)
- call MagickWandGenesis()/MagickWandTerminus() [`64aef14`](https://github.com/ImageMagick/ImageMagick6/commit/64aef14cc75b3bc0af31bc417060d79dfb6194e0)
- pending release [`1015767`](https://github.com/ImageMagick/ImageMagick6/commit/1015767a1429e3fa67b63853dc67d625171812c1)
- pending release [`e28afaa`](https://github.com/ImageMagick/ImageMagick6/commit/e28afaa4eb6f184689c218debe9ba4874b9f727b)

## [6.9.12-18](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-17...6.9.12-18) - 2021-07-17

### Merged

- uses the PerceptibleReciprocal() to prevent the divide-by-zero from occurring [`#3194`](https://github.com/ImageMagick/ImageMagick6/pull/3194)

### Commits

- ... [`74f450e`](https://github.com/ImageMagick/ImageMagick6/commit/74f450e153dccb64bc254fca89318b00f6dd0eda)
- Use the new issue templates. [`7c853af`](https://github.com/ImageMagick/ImageMagick6/commit/7c853afa3be12dfff22b34f0d2ddaf15180e66d9)
- system() is not supported under IOS [`b9f3577`](https://github.com/ImageMagick/ImageMagick6/commit/b9f3577b509808187fcb9b4a8955d6327bcd0e09)
- Removed checklist. [`bc06359`](https://github.com/ImageMagick/ImageMagick6/commit/bc06359cf59e33b88ba0199f01ed4b5f1bbe8f6b)
- Make it more clear that no memory is leaking. [`7f0b16c`](https://github.com/ImageMagick/ImageMagick6/commit/7f0b16c0578766a578cdaa686e891b4812d17848)
- The predictor tag should only be set for specific compression types. [`96c9b70`](https://github.com/ImageMagick/ImageMagick6/commit/96c9b7032d4b5cc3703cc32a1d59ab8c64a6a289)
- set imaginary component of the complex conjugate to -Ai [`f6b610f`](https://github.com/ImageMagick/ImageMagick6/commit/f6b610f6370b5140b86e50854a0b72dfc4d0dff0)
- Added raqm to the autolinking list. [`756685f`](https://github.com/ImageMagick/ImageMagick6/commit/756685f4111943499a530c4bcf84b55964b8ba00)
- Added option to peek in the byte buffer. [`63bc851`](https://github.com/ImageMagick/ImageMagick6/commit/63bc85166df5b0c14562687252d8050cee1a73fb)
- Fixed parsing the spot colors of a postscript document. [`ce84a88`](https://github.com/ImageMagick/ImageMagick6/commit/ce84a88592408d25533cd63a58ba7ee1b2b7c4cd)
- prevent blow up when standard deviation is 0 [`033df67`](https://github.com/ImageMagick/ImageMagick6/commit/033df67ae2d4ef2dc13952bfc48cbc5bef4b1686)
- optimize grayscale detection [`ec9feab`](https://github.com/ImageMagick/ImageMagick6/commit/ec9feabc987df9781c4e89f2ce014b75b02bfd0d)
- check for zero demoninator [`e110b81`](https://github.com/ImageMagick/ImageMagick6/commit/e110b81fd38b2e15dc7495699de53df51f4ade91)
- https://github.com/ImageMagick/ImageMagick/issues/3925 [`cd274e4`](https://github.com/ImageMagick/ImageMagick6/commit/cd274e439e7bb49d18b1be7617d89f3be91b3188)
- Corrected getting the image dimensions when identifying a postscript file. [`d624b59`](https://github.com/ImageMagick/ImageMagick6/commit/d624b590d2b1a4dd2d9f6794d6c388ca7b9069db)
- Fixed copy paste mistake. [`0416173`](https://github.com/ImageMagick/ImageMagick6/commit/0416173677748e027ac772fa2094174a0a91b6d3)
- proper cast [`4ce1321`](https://github.com/ImageMagick/ImageMagick6/commit/4ce1321c497e76e07d6c785840a2c6a0d2c6dbd8)
- pending release [`83e0280`](https://github.com/ImageMagick/ImageMagick6/commit/83e0280d488f14cf73f1e85cbf6857a56438f2db)

## [6.9.12-17](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-16...6.9.12-17) - 2021-06-25

### Commits

- ... [`801ffbd`](https://github.com/ImageMagick/ImageMagick6/commit/801ffbdc1a221e7a9947d22efb81101ce7fb2289)
- ... [`c1cb4d2`](https://github.com/ImageMagick/ImageMagick6/commit/c1cb4d26d533aa137cc5280aa6370f8d61150a1c)
- ... [`8c99db4`](https://github.com/ImageMagick/ImageMagick6/commit/8c99db4d683f3fd1a4a89b85b3dc5c4b2c7295f4)
- fix memory corruption in ConcatenateStringInfo [`7b5d5d9`](https://github.com/ImageMagick/ImageMagick6/commit/7b5d5d943fec12ccd167a6fed11758c609cb3275)
- pending release [`fdb4ff6`](https://github.com/ImageMagick/ImageMagick6/commit/fdb4ff6575cb1012397a9a9e03f45924d56fd8fa)

## [6.9.12-16](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-15...6.9.12-16) - 2021-06-20

### Commits

- ... [`dafa983`](https://github.com/ImageMagick/ImageMagick6/commit/dafa983fea7c9b0160c375435c53e83bc436b3c8)
- ... [`8aea6ca`](https://github.com/ImageMagick/ImageMagick6/commit/8aea6ca9f5363b4f5d6caaaa1df2c87a4bc43c82)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=35322 [`40f9bcd`](https://github.com/ImageMagick/ImageMagick6/commit/40f9bcd0f47d24eae4a9c3d542273af586938695)
- https://github.com/ImageMagick/ImageMagick/issues/3844 [`fdf3836`](https://github.com/ImageMagick/ImageMagick6/commit/fdf38365635ec2e31d1c5294f1fb22a34917f2d4)
- pending release [`17d7b4b`](https://github.com/ImageMagick/ImageMagick6/commit/17d7b4bad2ca7fc7374164f1c40cb6f8282c4afb)
- ver allocate memory, typically used when concatentating strings [`73a59dc`](https://github.com/ImageMagick/ImageMagick6/commit/73a59dcd4eaae3a0cec565abda9c0dcb070c734a)
- ... [`d259da5`](https://github.com/ImageMagick/ImageMagick6/commit/d259da5de84df842780e79b5994a8d95b16c488c)
- Revert patch that automatically changes the image orientation. [`086c8ee`](https://github.com/ImageMagick/ImageMagick6/commit/086c8eebf8df72086f2370b1e5c9ec72becaf89a)
- Use the same typecast as in ImageMagick 7. [`d02e016`](https://github.com/ImageMagick/ImageMagick6/commit/d02e016daae2768e7abfc034c4b81d8fb3863617)
- pending release [`25aa96d`](https://github.com/ImageMagick/ImageMagick6/commit/25aa96dee935a052bd0b0893780bb5ea6bc4ecb4)
- pending release [`46762e1`](https://github.com/ImageMagick/ImageMagick6/commit/46762e1b539aba1bfc7f39f6027a23a7cf84d276)

## [6.9.12-15](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-14...6.9.12-15) - 2021-06-12

### Commits

- ... [`ece4978`](https://github.com/ImageMagick/ImageMagick6/commit/ece4978c35d73eee4eda064b8f429a6ad42a3bec)
- https://github.com/ImageMagick/ImageMagick/issues/3765 [`a8c277e`](https://github.com/ImageMagick/ImageMagick6/commit/a8c277e07d1a0c92179f830e9399ee7b8cc15931)
- Fixed memory leak when it failed to apply ICC color profile [`1d4b8f4`](https://github.com/ImageMagick/ImageMagick6/commit/1d4b8f499985f5b576b53b7b478a9c5ab82116d1)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=35024 [`cde1733`](https://github.com/ImageMagick/ImageMagick6/commit/cde173361e901f957e56640fe03f59e78d92168b)
- Write the number of channels of the color profile instead of the image (#2070). [`af88978`](https://github.com/ImageMagick/ImageMagick6/commit/af88978d2d35a047e1d7daa5a24df69e032db65a)
- Corrected writing the icc profile in a PDF file. [`5a73bdc`](https://github.com/ImageMagick/ImageMagick6/commit/5a73bdcc68d2b1a1a14df1324e0178778f7b9030)
- When the compression is OJPEG the colorspace should not be changed to YCbCr. [`24fa0a8`](https://github.com/ImageMagick/ImageMagick6/commit/24fa0a82bdde4bec9d85ba9a59aebc5d83f17743)
- https://github.com/ImageMagick/ImageMagick/issues/3818 [`4512ff0`](https://github.com/ImageMagick/ImageMagick6/commit/4512ff04e3bb51874129d4857734e235f52b974d)
- ... [`637a850`](https://github.com/ImageMagick/ImageMagick6/commit/637a850cf7f3d87e35041b82ee6305503b996ea6)
- https://github.com/ImageMagick/ImageMagick/issues/3786 [`ed858f9`](https://github.com/ImageMagick/ImageMagick6/commit/ed858f9af9797ddd07c818c0c84cfe1121d7fd9b)
- https://github.com/ImageMagick/ImageMagick/discussions/3813 [`dabbe44`](https://github.com/ImageMagick/ImageMagick6/commit/dabbe4450429779f526b9eb3ba29df9ff0653689)
- pending release [`15126f0`](https://github.com/ImageMagick/ImageMagick6/commit/15126f081300bac271947eb5dc21ecda6e85b070)
- https://github.com/ImageMagick/ImageMagick/issues/3818 [`b21457a`](https://github.com/ImageMagick/ImageMagick6/commit/b21457a7eb9cb4c2f7c497b36a8efdab71beb4e6)
- pending release [`f1893ff`](https://github.com/ImageMagick/ImageMagick6/commit/f1893ff113904f1062fbec74345e01fc708d0dba)

## [6.9.12-14](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-12...6.9.12-14) - 2021-05-31

### Commits

- ... [`14ea894`](https://github.com/ImageMagick/ImageMagick6/commit/14ea8946956a0b2be3c2c4acc73442ddfddee95a)
- https://github.com/ImageMagick/ImageMagick/discussions/3583 [`d780ce0`](https://github.com/ImageMagick/ImageMagick6/commit/d780ce0a931d809e4452b7b3c8181806baeb1e8c)
- ... [`5e392ec`](https://github.com/ImageMagick/ImageMagick6/commit/5e392ec12363fdfd8fe9b5d98bbead89f560dd78)
- ... [`e53f1fd`](https://github.com/ImageMagick/ImageMagick6/commit/e53f1fd02a97f521c4b26faf439b7b4bb55af58c)
- Added missing status checks. [`7b2c55c`](https://github.com/ImageMagick/ImageMagick6/commit/7b2c55c2280323956b7c70909775fc81cecf98bd)
- Fixed reading and writing the XMP chunk in a WebP image. [`62b736a`](https://github.com/ImageMagick/ImageMagick6/commit/62b736a9a6d7e736fabaaf728c8ecaaacadc2c7d)
- https://github.com/ImageMagick/ImageMagick/issues/3653 [`8e9b75e`](https://github.com/ImageMagick/ImageMagick6/commit/8e9b75ea13bf007724d5e6dd5625f9af7d6098fa)
- ... [`a792ea6`](https://github.com/ImageMagick/ImageMagick6/commit/a792ea62e0d72b86c2bb8502dec17f6e6d15c227)
- The image type should not be changed when the image already has the correct type. [`8f74220`](https://github.com/ImageMagick/ImageMagick6/commit/8f74220f4f1dfdb0841f055402f19e219348af56)
- update CSS [`502d738`](https://github.com/ImageMagick/ImageMagick6/commit/502d73855661295eec94519ea83a1c31a1804d1a)
- https://github.com/ImageMagick/ImageMagick/issues/3676 [`9d8e861`](https://github.com/ImageMagick/ImageMagick6/commit/9d8e86156f0f2c949623bfbd5c78d6c89a7c5467)
- pending release [`f4efad9`](https://github.com/ImageMagick/ImageMagick6/commit/f4efad954ad505c71d17fa40f94af691d1492555)
- Removed travis build. [`bdff671`](https://github.com/ImageMagick/ImageMagick6/commit/bdff671dc524e5faae69fa9dfe53b6af7d7d6ffc)
- https://github.com/ImageMagick/ImageMagick/pull/3685/ [`2ac82aa`](https://github.com/ImageMagick/ImageMagick6/commit/2ac82aa7f502c779cbabd7f7c06d39eedcbfb042)
- Moved definition of the define to this header file. [`5e2af4c`](https://github.com/ImageMagick/ImageMagick6/commit/5e2af4c542d0fee760eb9e2e0e3acd333156da0f)
- https://github.com/ImageMagick/ImageMagick/issues/3687 [`274d848`](https://github.com/ImageMagick/ImageMagick6/commit/274d8481b11054b0c15c3b118e0fd2bb57919119)
- pending release [`8947663`](https://github.com/ImageMagick/ImageMagick6/commit/89476634dafdafdf86573f75c6a34743d5805641)
- The path should not end in a backslash according to the MSDN documentation. [`8533847`](https://github.com/ImageMagick/ImageMagick6/commit/8533847ff7cfd9fb7de549d383179a65a7019ae9)
- Always use a wildcard in NTOpenDirectory. [`8305ee3`](https://github.com/ImageMagick/ImageMagick6/commit/8305ee3125b1d6cb9e6fb6978fae5a6ee6cb19f6)
- pending release [`6f1745f`](https://github.com/ImageMagick/ImageMagick6/commit/6f1745f5d593df4c3b98ec763c6b690abc1dec97)
- Silence mingw warnings. [`a4ec89d`](https://github.com/ImageMagick/ImageMagick6/commit/a4ec89d233d6d5e03d558b14989322db7ec5f413)
- Removed unused variable. [`5b44db7`](https://github.com/ImageMagick/ImageMagick6/commit/5b44db70ca28b8f88ab5f9104570e85c4e16e74f)
- ... [`abd606b`](https://github.com/ImageMagick/ImageMagick6/commit/abd606b33eae106296b660e047adfc1e933ef900)
- NULL color name is acceptable [`d5a3cf7`](https://github.com/ImageMagick/ImageMagick6/commit/d5a3cf7270d1ef509ef61a55f51e33c1e894854b)
- https://github.com/ImageMagick/ImageMagick/issues/3690 [`2f1c004`](https://github.com/ImageMagick/ImageMagick6/commit/2f1c00490617ce067d8319866c8022411d17f2a4)
- eliminate heap buffer overflow vulnerability, thanks to ZhangJiaxing (@r0fm1a) from Codesafe Team of Legendsec at Qi'anxin Group [`b307bca`](https://github.com/ImageMagick/ImageMagick6/commit/b307bcadcdf6ea6819951ac1786b7904f27b25c6)
- ... [`1b85287`](https://github.com/ImageMagick/ImageMagick6/commit/1b85287582cd72bcb128800d50878dd33a37ae65)
- https://github.com/ImageMagick/ImageMagick/pull/3749 [`6ba4b42`](https://github.com/ImageMagick/ImageMagick6/commit/6ba4b42dc9269f301952c1ec2dd0fb782834e00d)
- https://github.com/ImageMagick/ImageMagick/pull/3749 [`3233cab`](https://github.com/ImageMagick/ImageMagick6/commit/3233cab9b2a623626fe6d414b49dbe1a5b732a2d)
- update copyright [`e65639e`](https://github.com/ImageMagick/ImageMagick6/commit/e65639eace3619b600881c0722a9f5f28b2d0f46)
- ... [`c75ae77`](https://github.com/ImageMagick/ImageMagick6/commit/c75ae771a00c38b757c5ef4b424b51e761b02552)
- pending release [`7f8bf2f`](https://github.com/ImageMagick/ImageMagick6/commit/7f8bf2fe0325f577ab518fda227d068237065ac6)

## [6.9.12-12](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-11...6.9.12-12) - 2021-05-09

### Commits

- ... [`5ec7ae6`](https://github.com/ImageMagick/ImageMagick6/commit/5ec7ae6d969667bb78d238649dd422e8f8441436)
- ... [`dd9b62d`](https://github.com/ImageMagick/ImageMagick6/commit/dd9b62d7ca80ffe5eebb34befc727ab3e59dc10b)
- https://github.com/ImageMagick/ImageMagick/issues/3520 [`8aa401e`](https://github.com/ImageMagick/ImageMagick6/commit/8aa401e00e229f0cb55ac733b9aa03c8bab884f5)
- https://github.com/ImageMagick/ImageMagick/issues/3520 [`ed78be2`](https://github.com/ImageMagick/ImageMagick6/commit/ed78be2e62accb8ac0747fd2a72c9c52758b2f3a)
- pending release [`0d11539`](https://github.com/ImageMagick/ImageMagick6/commit/0d11539c266133971246eb2d0d49e626a43bcdf0)
- support dither:diffusion-amount define for Riemersma dithering [`0d0f402`](https://github.com/ImageMagick/ImageMagick6/commit/0d0f402452dda40667926548882d18d2d336e141)
- improve exception testing [`94026fb`](https://github.com/ImageMagick/ImageMagick6/commit/94026fbfb045d27576799d84ee63320ba7cbc7aa)
- ... [`a5fec66`](https://github.com/ImageMagick/ImageMagick6/commit/a5fec668b59d0a725d96d56fae1b4864073f5b86)

## [6.9.12-11](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-10...6.9.12-11) - 2021-05-04

### Commits

- Add full threshold map [`c9753f9`](https://github.com/ImageMagick/ImageMagick6/commit/c9753f9113014a3d0283e8e4332447e7d1e5ed52)
- fix names [`fbb8139`](https://github.com/ImageMagick/ImageMagick6/commit/fbb8139444e7d2debede07ceec91295243fb7619)
- ... [`3df3254`](https://github.com/ImageMagick/ImageMagick6/commit/3df32542e617b7df3291dded38a4825e926d8335)
- Use ExceptionInfo instead of letting libraw print to stderr. [`8462661`](https://github.com/ImageMagick/ImageMagick6/commit/8462661321389bab113b76bc74e0c27448914792)
- Replace tabs with spaces. [`b9d006e`](https://github.com/ImageMagick/ImageMagick6/commit/b9d006e0089fad6afab71528d34f00aa401e4023)
- Generate threshold-map.h instead. [`d4c3361`](https://github.com/ImageMagick/ImageMagick6/commit/d4c33614def7874b55607238f8fd83c8bbddea48)
- Corrected typo. [`3d0d0e0`](https://github.com/ImageMagick/ImageMagick6/commit/3d0d0e0564339cf93da53852fa50005b55890e87)
- Another attempt. [`816071e`](https://github.com/ImageMagick/ImageMagick6/commit/816071e70ea0dff2ec939dcb8a6b818f25e83d4f)
- Use magick instead of MagickCore. [`38f6779`](https://github.com/ImageMagick/ImageMagick6/commit/38f67793a6c37263e4aaffd8b9ef3c2510859836)
- ... [`c46cd9f`](https://github.com/ImageMagick/ImageMagick6/commit/c46cd9fe551b567fb7b40bba052d3502d00f0f30)
- fix Makefile separator exception [`0d00ae7`](https://github.com/ImageMagick/ImageMagick6/commit/0d00ae7e3afb9e5022bb00ba042b5e5ee71c6bc3)
- improve method name [`5d112e0`](https://github.com/ImageMagick/ImageMagick6/commit/5d112e0673ccc6f1632f6ff63c62d5a0bf6225e7)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=33831 [`307f11e`](https://github.com/ImageMagick/ImageMagick6/commit/307f11e997b452a2a0a24abcf52eff16f4e11119)
- https://github.com/ImageMagick/ImageMagick/issues/3468 [`5c22ac6`](https://github.com/ImageMagick/ImageMagick6/commit/5c22ac68a5077995db1ce40ddf37ea6ba14e3e29)
- ... [`2316ca6`](https://github.com/ImageMagick/ImageMagick6/commit/2316ca67f6a6997b131aef292d33a1c38ee5cccf)
- cosmetic [`f944c0e`](https://github.com/ImageMagick/ImageMagick6/commit/f944c0efc98c5c6f7d6858666d6e3b207ad73e03)
- ... [`b3f69a1`](https://github.com/ImageMagick/ImageMagick6/commit/b3f69a17a508788164a973ed8b9f10264b776f8b)
- Corrected check in the TIFF decoder. [`a260de2`](https://github.com/ImageMagick/ImageMagick6/commit/a260de22e0676d0497ff780f0ccdbb795c05141b)
- ... [`e670f7f`](https://github.com/ImageMagick/ImageMagick6/commit/e670f7fc527eafe79134eb81786179f1760d9ec7)
- https://github.com/ImageMagick/ImageMagick/issues/3520 [`caee165`](https://github.com/ImageMagick/ImageMagick6/commit/caee16574b1cce8f45cf01f63ea7a8988cbfe5fd)
- pending release [`1ba0774`](https://github.com/ImageMagick/ImageMagick6/commit/1ba077420bd1a69c5dd5daed2c4a8736240ef256)
- revert comments [`7d8a3b7`](https://github.com/ImageMagick/ImageMagick6/commit/7d8a3b762f3a9b1171d904da52293fe43cd8e0cb)
- pending release [`930161d`](https://github.com/ImageMagick/ImageMagick6/commit/930161d603e2b65f363a10ba142e2ac732e28302)

## [6.9.12-10](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-9...6.9.12-10) - 2021-04-28

### Merged

- Fix line endings in Geometry.h to LF. [`#149`](https://github.com/ImageMagick/ImageMagick6/pull/149)
- Fix incorrect client_data pointer being set in libjpeg context. [`#152`](https://github.com/ImageMagick/ImageMagick6/pull/152)

### Fixed

- Fix incorrect client_data pointer being set in libjpeg context. (#152) [`#150`](https://github.com/ImageMagick/ImageMagick6/issues/150) [`#151`](https://github.com/ImageMagick/ImageMagick6/issues/151)

### Commits

- ... [`c770f50`](https://github.com/ImageMagick/ImageMagick6/commit/c770f508dea2e72791845e745696092f3e794a58)
- ... [`99cbc9f`](https://github.com/ImageMagick/ImageMagick6/commit/99cbc9f2542b9857c8abe580870b2b7a59e60731)
- check image is not NULL before dereferencing [`5ee7e3e`](https://github.com/ImageMagick/ImageMagick6/commit/5ee7e3eae5a0f4c06969c5b99a0a605901c0eac1)
- pending release [`370ce4c`](https://github.com/ImageMagick/ImageMagick6/commit/370ce4c7e2f6c04a672ca0b5ebb05acb490e31e9)
- pending release [`fea001e`](https://github.com/ImageMagick/ImageMagick6/commit/fea001e31a471c1e6605aa6e6ae97fb554a0e784)

## [6.9.12-9](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-8...6.9.12-9) - 2021-04-24

### Commits

- ... [`99b82fe`](https://github.com/ImageMagick/ImageMagick6/commit/99b82feded146a666b808c977db248c0e78bc757)
- ... [`6fd9c48`](https://github.com/ImageMagick/ImageMagick6/commit/6fd9c48d18522fc739988c635b4f230f5a9553a9)
- Corrected ChangeLog. [`165f89f`](https://github.com/ImageMagick/ImageMagick6/commit/165f89f5c3cdd05a49c08c001187c8ccfb5d6e58)
- ... [`fb64736`](https://github.com/ImageMagick/ImageMagick6/commit/fb647360465898972581c5a44d92f05040c61bbf)
- ... [`969b02d`](https://github.com/ImageMagick/ImageMagick6/commit/969b02d7a66e0d74a5290183e334995586e4a3dd)
- ... [`181125f`](https://github.com/ImageMagick/ImageMagick6/commit/181125f67ecf9ac57adef1db861181d8d6adbe70)
- Corrected typo. [`c8c3cf8`](https://github.com/ImageMagick/ImageMagick6/commit/c8c3cf8a1d7f93de7127606e5ccc0f2068216322)
- ... [`878f631`](https://github.com/ImageMagick/ImageMagick6/commit/878f6315caa7d8b9f0c616147e71a2f2b25b1756)
- cosmetic [`3832fa1`](https://github.com/ImageMagick/ImageMagick6/commit/3832fa11c51785a611e7a7cc9c57073221ed7833)
- cosmetic [`47e1eab`](https://github.com/ImageMagick/ImageMagick6/commit/47e1eabbc7736a08aed1ec225a07357f65d19ede)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=33466 [`6cf7fd8`](https://github.com/ImageMagick/ImageMagick6/commit/6cf7fd8e84aedcdfb125120b230f5a1dcf781169)
- https://github.com/ImageMagick/ImageMagick/issues/3571 [`68a0f3f`](https://github.com/ImageMagick/ImageMagick6/commit/68a0f3f8b8e90190c78bc65403fc81192fb3da59)
- pending release [`e9740ab`](https://github.com/ImageMagick/ImageMagick6/commit/e9740ab2ea9ce835003966551ceebcae4ce16ff1)

## [6.9.12-8](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-7...6.9.12-8) - 2021-04-17

### Commits

- latest automake/autoconf [`1fb5916`](https://github.com/ImageMagick/ImageMagick6/commit/1fb5916a9010c993a6e77613310828e950c8959f)
- ... [`24030ed`](https://github.com/ImageMagick/ImageMagick6/commit/24030ed4a3009bac808989e4142942074308bd33)
- https://github.com/ImageMagick/ImageMagick/issues/3540 [`cd7f9fb`](https://github.com/ImageMagick/ImageMagick6/commit/cd7f9fb7751b0d59d5a74b12d971155caad5a792)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=33232 [`e699f55`](https://github.com/ImageMagick/ImageMagick6/commit/e699f559dfa912cf979893ab2cde9a0695218c30)
- https://github.com/ImageMagick/ImageMagick/issues/3537 [`5b0acdb`](https://github.com/ImageMagick/ImageMagick6/commit/5b0acdb5047fd322ea9ba3cbf7fe0718e3cda0af)
- https://github.com/ImageMagick/ImageMagick/issues/3549 [`0962d40`](https://github.com/ImageMagick/ImageMagick6/commit/0962d402b0af0d31d7267bb82f5460c53c54518e)
- https://github.com/ImageMagick/ImageMagick/issues/3520 [`0fcebd3`](https://github.com/ImageMagick/ImageMagick6/commit/0fcebd3e7a382830a8e56b98b3f67e06b4beadb3)
- write tiff colormapped images with an alpha channel as PHOTOMETRIC_RGB [`270494f`](https://github.com/ImageMagick/ImageMagick6/commit/270494f4ba392f230b2e816667416e5ac638e275)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=33350 [`0eccd35`](https://github.com/ImageMagick/ImageMagick6/commit/0eccd3556a8c456239a49f9064381ddc3e28476e)
- pending release [`e06e7ff`](https://github.com/ImageMagick/ImageMagick6/commit/e06e7ffbf1fa16039754558eac75a917bd827393)
- pending release [`e65db11`](https://github.com/ImageMagick/ImageMagick6/commit/e65db11090a270d7200adac080f623a7e75b1e96)

## [6.9.12-7](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-6...6.9.12-7) - 2021-04-11

### Merged

- fix perl syntax [`#144`](https://github.com/ImageMagick/ImageMagick6/pull/144)

### Commits

- ... [`b9a79ba`](https://github.com/ImageMagick/ImageMagick6/commit/b9a79ba19226ea0d5f81b61bb06b4b84f1bb7bcd)
- add a nonce to the signature generation [`d9600ec`](https://github.com/ImageMagick/ImageMagick6/commit/d9600ec25644b74d8be1bd432f280b2467c5e175)
- https://github.com/ImageMagick/ImageMagick/issues/3469 [`89f9691`](https://github.com/ImageMagick/ImageMagick6/commit/89f9691ab4fdfbb8cacbe6718a0e3b911982b0ff)
- https://github.com/ImageMagick/ImageMagick/issues/3469 [`75c05e1`](https://github.com/ImageMagick/ImageMagick6/commit/75c05e1a2b1763712a6d9ca9de237c0d9198647e)
- constrain sub-image list [`c4392ae`](https://github.com/ImageMagick/ImageMagick6/commit/c4392aee303fba6d5e813f8c2ae1b67c19b438cb)
- pending release [`e183af8`](https://github.com/ImageMagick/ImageMagick6/commit/e183af8ec3d8ce2d36e55beda63535052ff429ed)
- https://github.com/ImageMagick/ImageMagick/issues/3520 [`d4f04b4`](https://github.com/ImageMagick/ImageMagick6/commit/d4f04b4dfb783996b8f48c28d64c04ca8b8cd542)
- https://github.com/ImageMagick/ImageMagick6/issues/145 [`bc7f4f5`](https://github.com/ImageMagick/ImageMagick6/commit/bc7f4f54206f2053a45959e07704c7fc657e07aa)
- pending release [`b37dd2c`](https://github.com/ImageMagick/ImageMagick6/commit/b37dd2c732634c98c0beef253f3e03216cdb3fc0)
- https://github.com/ImageMagick/ImageMagick6/security/code-scanning/5?query=ref%3Arefs%2Fheads%2Fmain [`822e476`](https://github.com/ImageMagick/ImageMagick6/commit/822e4768034198ff0bcc41b551462295ca5baec6)
- https://github.com/ImageMagick/ImageMagick/issues/3520 [`bec4e2d`](https://github.com/ImageMagick/ImageMagick6/commit/bec4e2dabf96dd93ef0ca7bb384521acdcb4be1e)
- https://github.com/ImageMagick/ImageMagick/issues/3520 [`4c0a1d5`](https://github.com/ImageMagick/ImageMagick6/commit/4c0a1d5b7a230b84e2d420c592ce7bc355ebd785)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=33137 [`d94de13`](https://github.com/ImageMagick/ImageMagick6/commit/d94de132dce98a02dce3451dfc014d2286fa0d43)
- pending release [`8608fb1`](https://github.com/ImageMagick/ImageMagick6/commit/8608fb14228480364cda4080c1b2d3ed118d8b8d)
- ... [`e3ad231`](https://github.com/ImageMagick/ImageMagick6/commit/e3ad2313517d78a96b5bcfce1cd4ce37c9df8dba)
- ... [`0dbacf8`](https://github.com/ImageMagick/ImageMagick6/commit/0dbacf8c67e2788f3d13b6d9b442b72bfad2d055)
- revert patch [`3415a1d`](https://github.com/ImageMagick/ImageMagick6/commit/3415a1db1c4dfd8dc096f45c80f647e047da0cd8)
- pending release [`a14972b`](https://github.com/ImageMagick/ImageMagick6/commit/a14972b0323163a8a41e4e34213da2b277bce372)

## [6.9.12-6](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-5...6.9.12-6) - 2021-04-03

### Commits

- ... [`312df44`](https://github.com/ImageMagick/ImageMagick6/commit/312df44858c91c2b43c07f7bd7b61cea7332d31f)
- revert patch [`7703d3b`](https://github.com/ImageMagick/ImageMagick6/commit/7703d3b2c13e56cc7fe7ca004228e4e2d9b8067f)
- https://github.com/ImageMagick/ImageMagick/issues/3469 [`f8e4322`](https://github.com/ImageMagick/ImageMagick6/commit/f8e4322d169b0db00ca438c68bed0f4b5c5cabb5)
- https://github.com/ImageMagick/ImageMagick/issues/3469 [`fbecaf0`](https://github.com/ImageMagick/ImageMagick6/commit/fbecaf01e52c45465d2cfad8272bc578e469c953)
- pending release [`328bd1a`](https://github.com/ImageMagick/ImageMagick6/commit/328bd1a082a497239938910b4bff8b9bcc2cf768)
- Added missing null check. [`3f8f861`](https://github.com/ImageMagick/ImageMagick6/commit/3f8f8611b5cc7ba945eacc17ad801840b423c2c6)
- pending release [`0e74340`](https://github.com/ImageMagick/ImageMagick6/commit/0e74340c0adaa4370e971079c654fe405b57e607)
- https://github.com/ImageMagick/ImageMagick/security/code-scanning/30 [`cbc076e`](https://github.com/ImageMagick/ImageMagick6/commit/cbc076e95697faed2cfb1abcd60693b859135330)
- pending release [`7aab092`](https://github.com/ImageMagick/ImageMagick6/commit/7aab092ac4e77ec6d96fcfe74c53eaf3e6cf159d)
- prevent undefined-behavior issue reported by Hardik [`798838f`](https://github.com/ImageMagick/ImageMagick6/commit/798838f31c0112c10491bf2cf2a4d084be90e26f)
- pending release [`0f40ca2`](https://github.com/ImageMagick/ImageMagick6/commit/0f40ca207b30abfdd9e7c8868e6005c137c032b7)
- ... [`f2a5d86`](https://github.com/ImageMagick/ImageMagick6/commit/f2a5d8646472e4bc5cd0a18546db0a29d3b7795c)
- ... [`6c4bc78`](https://github.com/ImageMagick/ImageMagick6/commit/6c4bc786e900ef6ac08483d1cbe963ed3210eddf)
- pending release [`fd23993`](https://github.com/ImageMagick/ImageMagick6/commit/fd23993f35fbfb48353bdcf16da1767f13eb4e71)

## [6.9.12-5](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-4...6.9.12-5) - 2021-03-28

### Commits

- ... [`9a4bc34`](https://github.com/ImageMagick/ImageMagick6/commit/9a4bc34b4b985e7cf604dc58691e64c576d8c3bd)
- ... [`3e34aa8`](https://github.com/ImageMagick/ImageMagick6/commit/3e34aa8bdf295e0a9d1630eab6c45cbdc2d90d4f)
- fix c++ compiler exception [`0ec46fc`](https://github.com/ImageMagick/ImageMagick6/commit/0ec46fc805a5e7a4056b9614c7a994bfb39e53b0)
- eliminate C++ compile exception [`adda0fe`](https://github.com/ImageMagick/ImageMagick6/commit/adda0fe816d5098691aeec1b690d5178d4fe2a17)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=32322 [`c8f2595`](https://github.com/ImageMagick/ImageMagick6/commit/c8f25953ad1dd38a8b2d92738f0f742ad7e0bce7)
- latest beta release [`4981820`](https://github.com/ImageMagick/ImageMagick6/commit/498182048b243c1a20891edb69545832c8d17d80)
- Throw exception when no exception was raised but status was false (#3432). [`512668d`](https://github.com/ImageMagick/ImageMagick6/commit/512668dfd92b20d0d08b91d62b422d8262573281)
- https://github.com/ImageMagick/ImageMagick/issues/3428 [`4f47d5f`](https://github.com/ImageMagick/ImageMagick6/commit/4f47d5f43e7a776cb615433867945f86a556ae51)
- eliminate compiler warning [`6a5d357`](https://github.com/ImageMagick/ImageMagick6/commit/6a5d3575487487f2703383338bd17c8c25068f19)
- Disable OpenCL by default. [`9a5b074`](https://github.com/ImageMagick/ImageMagick6/commit/9a5b07493a639c063caaac334b2e664c2484df7d)
- fix handling of non-square images with -fft option [`ffa0d49`](https://github.com/ImageMagick/ImageMagick6/commit/ffa0d49a7556be8f5e9ebf9c14096e5a6102bff8)
- pending release [`8dc8e09`](https://github.com/ImageMagick/ImageMagick6/commit/8dc8e090e29c15161de42b62935b706a11e53477)
- pending release [`0be2e6a`](https://github.com/ImageMagick/ImageMagick6/commit/0be2e6a5063613c1ed795a863916ccc4481514ce)

## [6.9.12-4](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-3...6.9.12-4) - 2021-03-20

### Commits

- ... [`b7ed95d`](https://github.com/ImageMagick/ImageMagick6/commit/b7ed95d47f9a22fac2ab45769d7144fa988429ed)
- ... [`06d7298`](https://github.com/ImageMagick/ImageMagick6/commit/06d729858570caa124a24887cf723fe9679881d4)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=31872 [`2a56e44`](https://github.com/ImageMagick/ImageMagick6/commit/2a56e447a4a60a4b89fc8be0410a6db39d5e3de3)
- ... [`6d5f5d8`](https://github.com/ImageMagick/ImageMagick6/commit/6d5f5d8892fa316aad710521792d23fc7c783734)
- ... [`b13e1a8`](https://github.com/ImageMagick/ImageMagick6/commit/b13e1a86fdfc92aa7aa04bedbfa2e43f8c216667)
- https://github.com/ImageMagick/ImageMagick/discussions/3389 [`df6b526`](https://github.com/ImageMagick/ImageMagick6/commit/df6b5268be37616ab479b833fa78951a3bd4e8a1)
- ... [`fa69ed6`](https://github.com/ImageMagick/ImageMagick6/commit/fa69ed6f43ca120d9dfb5570330602de6badcf90)
- ... [`2204eb5`](https://github.com/ImageMagick/ImageMagick6/commit/2204eb57ae00b005b39165a47b8984eac01600a5)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=28891 [`f940ecb`](https://github.com/ImageMagick/ImageMagick6/commit/f940ecb921b7ab83da320334349f0cde1ff7f3e6)
- ... [`8a98e9f`](https://github.com/ImageMagick/ImageMagick6/commit/8a98e9ff9ee7455551aff6981b5d8503c507bfbc)
- avoid omp deadlock [`99ac197`](https://github.com/ImageMagick/ImageMagick6/commit/99ac1977da0883b78cd4e9b763f267e8bce389e8)
- pending release [`9b40562`](https://github.com/ImageMagick/ImageMagick6/commit/9b405621909fa2e67170178f795a115ddbe9e1db)
- ... [`21991f7`](https://github.com/ImageMagick/ImageMagick6/commit/21991f726e6a7505bf14f593033cc75533c8b783)
- pending release [`4ef5c73`](https://github.com/ImageMagick/ImageMagick6/commit/4ef5c73c83203e93b60a092e3bc74697a3310c7f)

## [6.9.12-3](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-2...6.9.12-3) - 2021-03-06

### Commits

- ... [`522b4a3`](https://github.com/ImageMagick/ImageMagick6/commit/522b4a3e5bd272873cdc81aa5fdffdc4c520d588)
- ... [`0370b8e`](https://github.com/ImageMagick/ImageMagick6/commit/0370b8e16fd3d7900005040d1663d676268ab1b3)
- slight adjustment to D65 illuminant [`1df11cf`](https://github.com/ImageMagick/ImageMagick6/commit/1df11cf4efb748e55d7366f46c6e3a847a742487)
- ... [`c51b249`](https://github.com/ImageMagick/ImageMagick6/commit/c51b2495fcfddc4b77908e2034ca1877c3b4a8bf)
- ... [`c498edc`](https://github.com/ImageMagick/ImageMagick6/commit/c498edcef55dea47d6c3c4f2636c467343299ec2)
- https://github.com/ImageMagick/ImageMagick/issues/3331 [`4eafab8`](https://github.com/ImageMagick/ImageMagick6/commit/4eafab89a2742865d770857a9d7434993f65ae6b)
- https://github.com/ImageMagick/ImageMagick/issues/3332 [`072d7b1`](https://github.com/ImageMagick/ImageMagick6/commit/072d7b10dbe74d1cf4ec0d008990c1a28c076f9e)
- https://github.com/ImageMagick/ImageMagick/issues/3333 [`366c970`](https://github.com/ImageMagick/ImageMagick6/commit/366c9708a7ca1256ee03d0d4addb2690ed42273f)
- https://github.com/ImageMagick/ImageMagick/issues/3334 [`1b3585f`](https://github.com/ImageMagick/ImageMagick6/commit/1b3585fb7adb4ced6609d58ce9c9feb43dffeaaf)
- https://github.com/ImageMagick/ImageMagick/issues/3335 [`ad492c7`](https://github.com/ImageMagick/ImageMagick6/commit/ad492c7ed4cf1cf285a7f6e2ee5a1e7cf24e73b2)
- https://github.com/ImageMagick/ImageMagick/issues/3336 [`5d33b8d`](https://github.com/ImageMagick/ImageMagick6/commit/5d33b8df73b0b1e40ee3fb7a334d28d929ae903c)
- https://github.com/ImageMagick/ImageMagick/issues/3337 [`4bf64fd`](https://github.com/ImageMagick/ImageMagick6/commit/4bf64fdd786728f372e8a701a663caa2774e7a23)
- https://github.com/ImageMagick/ImageMagick/issues/3338 [`4b5e026`](https://github.com/ImageMagick/ImageMagick6/commit/4b5e026c704d777efe9c2ead5dd68ca4fe3b2aa1)
- https://github.com/ImageMagick/ImageMagick/issues/3339 [`9a94877`](https://github.com/ImageMagick/ImageMagick6/commit/9a94877f7823b0b8a41d50638dd105229d91fa89)
- ... [`aa77b65`](https://github.com/ImageMagick/ImageMagick6/commit/aa77b657b123bf92843f96c610b85e1a389e8226)
- https://github.com/ImageMagick/ImageMagick/issues/3340 [`448f927`](https://github.com/ImageMagick/ImageMagick6/commit/448f9271ef479569fc46583b9aa4ddc5c962d867)
- pending release [`4a83315`](https://github.com/ImageMagick/ImageMagick6/commit/4a833158dd16e127e3ca042baed6b449630ec5e2)

## [6.9.12-2](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-1...6.9.12-2) - 2021-02-27

### Commits

- ... [`d945f43`](https://github.com/ImageMagick/ImageMagick6/commit/d945f43d0a103ec4af50816aab54ab3d3b574543)
- pending release [`588d323`](https://github.com/ImageMagick/ImageMagick6/commit/588d3230ca82c14f2de6e1e894311d9d4fcdb05d)
- check that image exists before we destroy it [`3418473`](https://github.com/ImageMagick/ImageMagick6/commit/34184739956fd739735d364ec5b15c2ee89568cf)
- ... [`4c08b0d`](https://github.com/ImageMagick/ImageMagick6/commit/4c08b0d598c753b5e0e5cc99be5c47c62323c6e0)
- pending release [`7d56434`](https://github.com/ImageMagick/ImageMagick6/commit/7d564341fe48bcab733188573e0e7d41674ad80c)
- pending release [`627cbd7`](https://github.com/ImageMagick/ImageMagick6/commit/627cbd7ea1e15ea2c9c0b7789e71b4e3a4aba962)
- fix compiler exception [`2e0bf51`](https://github.com/ImageMagick/ImageMagick6/commit/2e0bf51d81f5b9e5669699ace345330270991d00)
- pending release [`a9c2639`](https://github.com/ImageMagick/ImageMagick6/commit/a9c26392e18cf38d50621ab1719539cb7bf79a61)
- pending release [`c5e7a8b`](https://github.com/ImageMagick/ImageMagick6/commit/c5e7a8bbe66dd101d81f2bb16be232bfdb2d6d45)
- possible divide by zero + clear buffers [`e53e24b`](https://github.com/ImageMagick/ImageMagick6/commit/e53e24b078f7fa586f9cc910491b8910f5bdad2e)
- ... [`c8d0040`](https://github.com/ImageMagick/ImageMagick6/commit/c8d0040f8505ee16266dd57b3abda80d7f19fead)
- https://github.com/ImageMagick/ImageMagick/issues/3296 [`f1e68d2`](https://github.com/ImageMagick/ImageMagick6/commit/f1e68d22d1b35459421710587a0dcbab6900b51f)
- https://github.com/ImageMagick/ImageMagick/issues/3297 [`841138c`](https://github.com/ImageMagick/ImageMagick6/commit/841138cc282722a80e06977d683405a0cf1d78ef)
- cosmetic [`63d4768`](https://github.com/ImageMagick/ImageMagick6/commit/63d47686efceeeb4ee68daa01614aab76eecf07c)
- pending release [`309cf43`](https://github.com/ImageMagick/ImageMagick6/commit/309cf4397c0d3d9963af04aa9a56fe406446c656)
- https://github.com/ImageMagick/ImageMagick/issues/3317 [`bbb2dff`](https://github.com/ImageMagick/ImageMagick6/commit/bbb2dff98d0e97a0fe3f7e187855476c4590eed2)
- pending release [`abad074`](https://github.com/ImageMagick/ImageMagick6/commit/abad074de78b7a71afe8785b046885e0d16d75ce)
- https://github.com/ImageMagick/ImageMagick/issues/3320 [`b365302`](https://github.com/ImageMagick/ImageMagick6/commit/b3653027e9dc93d03917db602b83d15e70fee575)
- https://github.com/ImageMagick/ImageMagick/issues/3321 [`64c0cc2`](https://github.com/ImageMagick/ImageMagick6/commit/64c0cc234280544dabacc2b28017521851deebde)
- pending release [`eb69a8a`](https://github.com/ImageMagick/ImageMagick6/commit/eb69a8adc86a9b6a43d81f39b20a33f6a74d0013)

## [6.9.12-1](https://github.com/ImageMagick/ImageMagick6/compare/6.9.12-0...6.9.12-1) - 2021-02-21

### Commits

- ... [`7854805`](https://github.com/ImageMagick/ImageMagick6/commit/7854805a0e012213dad5b813e0de78799348f255)
- https://github.com/ImageMagick/ImageMagick/pull/3241 [`a19d95d`](https://github.com/ImageMagick/ImageMagick6/commit/a19d95d36f92b4266364fa6bbcea3e2cc0da712d)
- ... [`90510e0`](https://github.com/ImageMagick/ImageMagick6/commit/90510e0d208d498650ff6400fd405bdf1711e082)
- https://github.com/ImageMagick/ImageMagick/issues/3242 [`68ce241`](https://github.com/ImageMagick/ImageMagick6/commit/68ce2418726f566e43624f2ef1906d86746c8c2e)
- ... [`ea03af8`](https://github.com/ImageMagick/ImageMagick6/commit/ea03af8be5183f7a2fda2afad06e4e9a0a75893b)
- https://github.com/ImageMagick/ImageMagick/issues/3258 [`d285259`](https://github.com/ImageMagick/ImageMagick6/commit/d2852597c575cad62a65ed6edeeb8f5a36077add)
- ... [`268dc9f`](https://github.com/ImageMagick/ImageMagick6/commit/268dc9f87749044cc2de2e384128e6a4aed06669)
- ... [`f27cfb1`](https://github.com/ImageMagick/ImageMagick6/commit/f27cfb112338057f8fac5d6b016b3c69fb119b84)
- https://github.com/ImageMagick/ImageMagick/issues/3259 [`e6a300e`](https://github.com/ImageMagick/ImageMagick6/commit/e6a300ef2da27bcf767fdc9f43aea9bb73054b33)
- pending release [`05fc76c`](https://github.com/ImageMagick/ImageMagick6/commit/05fc76c3de140ab0ee5438b6be2d52bd5d8c323a)

## [6.9.12-0](https://github.com/ImageMagick/ImageMagick6/compare/6.9.11-62...6.9.12-0) - 2021-02-13

### Commits

- ... [`efb5ce8`](https://github.com/ImageMagick/ImageMagick6/commit/efb5ce8710604e7b86014a70e91d0372a3930b5b)
- bump minor release [`9f1d23f`](https://github.com/ImageMagick/ImageMagick6/commit/9f1d23fa325165a3426ba401b552e65397384e96)
- ... [`37d7edf`](https://github.com/ImageMagick/ImageMagick6/commit/37d7edfc6b4f7270a9539c14541a7d1d7358b6f2)
- cosmetic [`c8922ae`](https://github.com/ImageMagick/ImageMagick6/commit/c8922ae40e995f93654eeeeb90266867e4a00154)
- ... [`5d2e553`](https://github.com/ImageMagick/ImageMagick6/commit/5d2e553ff197322676b36c32da7079d2f6e41633)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=30839 [`6f604e9`](https://github.com/ImageMagick/ImageMagick6/commit/6f604e9cc06ea1291b6932fa7786c3a01306c424)
- ... [`dfd1d7f`](https://github.com/ImageMagick/ImageMagick6/commit/dfd1d7f43c68c4449a1e8666ea6087ff4ff17a05)
- ... [`0824c17`](https://github.com/ImageMagick/ImageMagick6/commit/0824c17ef4405641322bab4c9d717a30b6c80162)
- ... [`d886aa5`](https://github.com/ImageMagick/ImageMagick6/commit/d886aa509b6258e5312d28d4c106803491f31d92)
- https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=30896 [`b322ab0`](https://github.com/ImageMagick/ImageMagick6/commit/b322ab0074a86cc62073a2b577ef21907f3111d7)
- update docs [`dab48ba`](https://github.com/ImageMagick/ImageMagick6/commit/dab48bafd2924a7349df9bdc1ce8c36fab893bc2)
- pending release [`769536d`](https://github.com/ImageMagick/ImageMagick6/commit/769536d06c3dc2171aac1ddd36a01edfa16b1977)
