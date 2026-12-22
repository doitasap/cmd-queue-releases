# 서드파티 고지 (Third-Party Notices)

CmdQ 는 아래 서드파티 구성요소를 포함하거나 링크한다. 각 구성요소는 자신의 라이선스를
따르며, 이 파일은 그 라이선스들이 요구하는 고지를 한곳에 모은 것이다. CmdQ 자체의
라이선스는 [LICENSE](LICENSE) 를 참조한다.

이 파일은 배포물(DMG)과 배포 저장소에 함께 포함된다 — 고지 의무는 사본마다 발생하므로
소스 저장소에만 두어서는 이행되지 않는다.

---

## 1. 번들 폰트 — D2Coding · Pretendard

앱은 D2Coding 폰트를 `src/assets/fonts/D2Coding.ttf` 로 번들해 배포한다. 한글 글자폭이
라틴의 정확히 2배(1000:500)라 대화형 터미널의 East Asian Wide 배치와 일치하기 때문이다.

```
Copyright (c) 2015-2016 NHN Corporation. All rights reserved.
Font designed by FONTRIX Inc.

D2Coding is a registered trademark of NHN Corporation.

This Font Software is licensed under the SIL Open Font License, Version 1.1.
```

- 배포처: https://github.com/naver/d2codingfont
- 예약 폰트 이름(Reserved Font Name): `D2Coding`

앱은 UI 본문 글꼴로 Pretendard Variable 을 `src/assets/fonts/PretendardVariable.woff2` 로 번들해
배포한다. 배포본 v1.3.9 의 `dist/web/variable/woff2/PretendardVariable.woff2` 를 고치지 않고 그대로
넣었다(서브셋·이름 변경 없음). CDN 에서 받지 않으므로 오프라인에서도 같은 글꼴로 그려진다.

```
Copyright (c) 2021, Kil Hyung-jin (https://github.com/orioncactus/pretendard),
with Reserved Font Name Pretendard.

This Font Software is licensed under the SIL Open Font License, Version 1.1.
```

- 배포처: https://github.com/orioncactus/pretendard
- 예약 폰트 이름(Reserved Font Name): `Pretendard`

OFL 1.1 조건 2 는 폰트를 소프트웨어와 함께 번들·재배포할 때 **사본마다 위 저작권 고지와
라이선스 전문이 포함될 것**을 요구한다. 두 폰트 모두 같은 OFL 1.1 이므로 그 전문을 아래에 한 번
그대로 싣는다.

### SIL Open Font License 1.1 전문

```
-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded,
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```

---

## 2. Rust 의존성 — MPL-2.0

아래 크레이트는 Mozilla Public License 2.0 이다. 이 앱은 해당 크레이트를 **수정하지 않고
링크만** 하므로, MPL-2.0 §3.3(Distribution of a Larger Work)에 따라 앱 전체를
PolyForm Perimeter 로 배포하면서 해당 크레이트에 대해서만 MPL 의 고지·소스 제공 요구를
지킨다.

| 크레이트 | 버전 | 소스 |
|---|---|---|
| `cssparser` | 0.36.0 | https://crates.io/crates/cssparser/0.36.0 |
| `cssparser-macros` | 0.6.1 | https://crates.io/crates/cssparser-macros/0.6.1 |
| `dtoa-short` | 0.3.5 | https://crates.io/crates/dtoa-short/0.3.5 |
| `option-ext` | 0.2.0 | https://crates.io/crates/option-ext/0.2.0 |
| `selectors` | 0.36.1 | https://crates.io/crates/selectors/0.36.1 |

각 크레이트의 소스는 위 crates.io 주소에서 해당 버전 그대로 내려받을 수 있으며, MPL-2.0
전문은 https://mozilla.org/MPL/2.0/ 에 있다. 수정본을 배포하게 되면 그 시점에 수정된 파일의
소스를 같은 라이선스로 제공해야 한다.

버전 목록은 `src-tauri/Cargo.lock` 기준이다. 의존성을 갱신하면 이 표도 함께 갱신한다.

---

## 3. 그 밖의 의존성

Rust 570 개, npm 패키지의 라이선스를 전수 조회한 결과 GPL·AGPL 만으로 배포되는 패키지는 0 건이다.
GPL 계열을 선택지 중 하나로 둔 이중 라이선스 패키지는 아래 목록처럼 GPL 이 아닌 쪽을 택한다
(npm `elkjs` 가 이에 해당한다). 다만 나머지가 고지 의무에서 자유롭다는 뜻은 아니다. MIT 는 "위 저작권 고지와 이 허가 고지를 소프트웨어의 모든
사본 또는 상당 부분에 포함할 것"을 요구하고, Apache-2.0 은 §4(a) 에서 라이선스 사본 동봉을,
§4(d) 에서 NOTICE 파일이 있으면 그 내용의 전달을 요구한다. 이 앱은 npm 의존성 코드를 번들에
인라인해 배포하므로 그 의무가 실제로 발생하며, 해당 고지는 아래 4 절에서 이행한다.

- `r-efi` — `MIT OR Apache-2.0 OR LGPL-2.1-or-later` → MIT 를 택한다.
- `ignore`·`globset` — `Unlicense OR MIT` → MIT 를 택한다.
- npm `dompurify` — `MPL-2.0 OR Apache-2.0` → Apache-2.0 을 택한다.
- npm `elkjs` — `EPL-2.0 OR GPL-3.0-or-later` → EPL-2.0 을 택한다(4.7 참조).

조사 근거와 판단 과정은 이 저장소의 아키텍처 결정 기록(ADR-0001)에 정리되어 있다.

---

## 3-1. 번들 실행 파일 — whisper.cpp (MIT)

릴리스 앱은 회의 녹음 받아쓰기를 위해 whisper.cpp 의 `whisper-cli` 를 실행 파일
(`Contents/MacOS/whisper-cli`)로 함께 배포한다. 정적 링크로 빌드하므로 그 안의 ggml 코드도
같은 라이선스를 따른다.

```
MIT License

Copyright (c) 2023-2026 The ggml authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

- 배포처: https://github.com/ggml-org/whisper.cpp (빌드 태그는 `scripts/build-whisper-sidecar.sh` 의 `WHISPER_TAG`)
- 받아쓰기 모델(OpenAI Whisper 가중치, MIT)은 앱에 넣지 않고 사용자가 앱에서 내려받는다.

---

## 4. npm 의존성 — MIT·ISC·BSD-3-Clause·Apache-2.0·EPL-2.0 등

`vite.config.ts` 에는 `rollupOptions.external` 설정이 없다. 그래서 Vite 는 프로덕션 npm
의존성의 코드를 `dist/assets/*.js` 에 인라인해 컴파일하고, 그 `dist/` 가
`src-tauri/tauri.conf.json` 의 `frontendDist` 로 앱에 들어간다. 아래 패키지의 코드는 배포물에
그대로 실려 나가므로 각 라이선스가 요구하는 고지를 이 절에서 이행한다.

`@types/pako`·`@types/raf`·`@types/trusted-types` 3 건과, `mermaid` 가 끌어오는 `@types/d3`·
`@types/d3-*` 30 건·`@types/geojson` 은 타입 선언 전용 패키지라 런타임 코드가 번들에 포함되지
않으므로 아래 목록에서 제외한다.

### 4.1 MIT 를 적용하는 패키지

저작권 고지는 각 패키지에 동봉된 라이선스 파일(`LICENSE`·`LICENSE.md`·`LICENSE.txt`·
`LICENSE_MIT`·`LICENSE-MIT.txt`·`license.txt`·`LICENSE.spdx`)에서 그대로 옮긴 것이다.

| 패키지 | 버전 | 라이선스 | 저작권 고지 |
|---|---|---|---|
| `@antfu/install-pkg` | 2.1.0 | MIT | Copyright (c) 2021 Anthony Fu `<https://github.com/antfu>` |
| `@babel/runtime` | 7.29.7 | MIT | Copyright (c) 2014-present Sebastian McKenzie and other contributors |
| `@braintree/sanitize-url` | 7.1.2 | MIT | Copyright (c) 2017 Braintree |
| `@iconify/types` | 2.0.0 | MIT | Copyright (c) 2021 - 2022 Vjacheslav Trushkin / Iconify OÜ |
| `@iconify/utils` | 3.1.8 | MIT | Copyright (c) 2021-PRESENT Vjacheslav Trushkin |
| `@mermaid-js/parser` | 2.0.1 | MIT | Copyright (c) 2023 Yokozuna59 |
| `@tauri-apps/api` | 2.11.1 | `Apache-2.0 OR MIT` → MIT | Copyright (c) 2017 - Present Tauri Apps Contributors |
| `@tauri-apps/plugin-autostart` | 2.5.1 | `MIT OR Apache-2.0` → MIT | 2019-2022, The Tauri Programme in the Commons Conservancy |
| `@tauri-apps/plugin-dialog` | 2.7.2 | `MIT OR Apache-2.0` → MIT | 2019-2022, The Tauri Programme in the Commons Conservancy |
| `@tauri-apps/plugin-opener` | 2.5.4 | `MIT OR Apache-2.0` → MIT | 2019-2022, The Tauri Programme in the Commons Conservancy |
| `@upsetjs/venn.js` | 2.0.0 | MIT | Copyright (c) 2013 Ben Frederickson<br>Copyright (c) 2021 Samuel Gratzl |
| `@xterm/addon-fit` | 0.10.0 | MIT | Copyright (c) 2019, The xterm.js authors (https://github.com/xtermjs/xterm.js) |
| `@xterm/addon-unicode11` | 0.8.0 | MIT | Copyright (c) 2019, The xterm.js authors (https://github.com/xtermjs/xterm.js) |
| `@xterm/addon-web-links` | 0.11.0 | MIT | Copyright (c) 2017, The xterm.js authors (https://github.com/xtermjs/xterm.js) |
| `@xterm/xterm` | 5.5.0 | MIT | Copyright (c) 2017-2019, The xterm.js authors (https://github.com/xtermjs/xterm.js)<br>Copyright (c) 2014-2016, SourceLair Private Company (https://www.sourcelair.com)<br>Copyright (c) 2012-2013, Christopher Jeffrey (https://github.com/chjj/) |
| `base64-arraybuffer` | 1.0.2 | MIT | Copyright (c) 2012 Niklas von Hertzen |
| `canvg` | 3.0.11 | MIT | Copyright (c) 2010 - present Gabe Lerner (gabelerner@gmail.com) - https://github.com/canvg/canvg |
| `commander` | 7.2.0 | MIT | Copyright (c) 2011 TJ Holowaychuk `<tj@vision-media.ca>` |
| `commander` | 15.1.0 | MIT | Copyright (c) 2011 TJ Holowaychuk `<tj@vision-media.ca>` |
| `core-js` | 3.49.0 | MIT | Copyright (c) 2013–2025 Denis Pushkarev (zloirock.ru)<br>Copyright (c) 2025–2026 CoreJS Company (core-js.io) |
| `cose-base` | 1.0.3 | MIT | Copyright (c) 2019 - present, iVis@Bilkent. |
| `cose-base` | 2.2.0 | MIT | Copyright (c) 2019 - present, iVis@Bilkent. |
| `css-line-break` | 2.1.0 | MIT | Copyright (c) 2017 Niklas von Hertzen |
| `cytoscape` | 3.35.1 | MIT | Copyright (c) 2016-2026, The Cytoscape Consortium. |
| `cytoscape-cose-bilkent` | 4.1.0 | MIT | Copyright (c) 2016-2018, The Cytoscape Consortium. |
| `cytoscape-fcose` | 2.2.0 | MIT | Copyright (c) 2018 - present, iVis-at-Bilkent. |
| `dagre-d3-es` | 7.0.14 | MIT | Original dagre-d3 copyright: Copyright (c) 2013 Chris Pettitt<br>Original dagre copyright: Copyright (c) 2012-2014 Chris Pettitt<br>Original graphlib copyright: Copyright (c) 2012-2014 Chris Pettitt<br>Copyright (c) 2022-2024 Thibaut Lassalle, David Newell, Alois Klink, Sidharth Vinod and dagre-es contributors |
| `dayjs` | 1.11.23 | MIT | Copyright (c) 2018-present, iamkun |
| `es-toolkit` | 1.54.0 | MIT | Copyright (c) 2024 Viva Republica, Inc.<br>(`NOTICE` 의 Lodash 고지) Copyright OpenJS Foundation and other contributors `<https://openjsf.org/>`, Based on Underscore.js, copyright Jeremy Ashkenas, DocumentCloud and Investigative Reporters & Editors `<http://underscorejs.org/>` |
| `fast-png` | 6.4.0 | MIT | Copyright (c) 2015 Michaël Zasso |
| `fflate` | 0.8.3 | MIT | Copyright (c) 2026 Arjun Barrett |
| `hachure-fill` | 0.5.2 | MIT | Copyright (c) 2023 Preet Shihn |
| `html2canvas` | 1.4.1 | MIT | Copyright (c) 2012 Niklas von Hertzen |
| `iconv-lite` | 0.6.3 | MIT | Copyright (c) 2011 Alexander Shtuchkin |
| `import-meta-resolve` | 4.2.0 | MIT | Copyright (c) Titus Wormer `<mailto:tituswormer@gmail.com>`<br>Copyright Node.js contributors. All rights reserved.<br>Copyright Joyent, Inc. and other Node contributors. All rights reserved. |
| `iobuffer` | 5.4.0 | MIT | Copyright (c) 2015 Michaël Zasso |
| `jspdf` | 4.2.1 | MIT | Copyright<br>(c) 2010-2025 James Hall, https://github.com/MrRio/jsPDF<br>(c) 2015-2025 yWorks GmbH, https://www.yworks.com/ |
| `katex` | 0.18.10 | MIT | Copyright (c) 2013-2020 Khan Academy and other contributors |
| `khroma` | 2.1.0 | MIT | Copyright (c) 2019-present Fabio Spampinato, Andrew Maney |
| `layout-base` | 1.0.2 | MIT | Copyright (c) 2019 iVis@Bilkent |
| `layout-base` | 2.0.1 | MIT | Copyright (c) 2019 iVis@Bilkent |
| `lodash-es` | 4.18.1 | MIT | Copyright OpenJS Foundation and other contributors `<https://openjsf.org/>`<br>Based on Underscore.js, copyright Jeremy Ashkenas, DocumentCloud and Investigative Reporters & Editors `<http://underscorejs.org/>` |
| `marked` | 16.4.2 | MIT | Copyright (c) 2018+, MarkedJS (https://github.com/markedjs/)<br>Copyright (c) 2011-2018, Christopher Jeffrey (https://github.com/chjj/)<br>(Markdown 원 고지는 아래 참조) |
| `marked` | 18.0.13 | MIT | Copyright (c) 2018+, MarkedJS (https://github.com/markedjs/)<br>Copyright (c) 2011-2018, Christopher Jeffrey (https://github.com/chjj/)<br>(Markdown 원 고지는 아래 참조) |
| `mermaid` | 12.4.1 | MIT | Copyright (c) 2014 - 2022 Knut Sveidqvist |
| `package-manager-detector` | 1.10.0 | MIT | Copyright (c) 2020-PRESENT Anthony Fu `<https://github.com/antfu>` |
| `pako` | 2.2.0 | `MIT AND Zlib` | Copyright (C) 2014-2017 by Vitaly Puzrin and Andrei Tuputcyn (Zlib 부분은 4.2 참조) |
| `path-data-parser` | 0.1.0 | MIT | Copyright (c) 2020 Preet Shihn |
| `performance-now` | 2.1.0 | MIT | Copyright (c) 2013 Braveg1rl |
| `points-on-curve` | 0.2.0 | MIT | Copyright (c) 2020 Preet Shihn |
| `points-on-path` | 0.2.1 | MIT | Copyright (c) 2020 Preet |
| `raf` | 3.4.1 | MIT | Copyright 2013 Chris Dickinson `<chris@neversaw.us>` |
| `regenerator-runtime` | 0.13.11 | MIT | Copyright (c) 2014-present, Facebook, Inc. |
| `rgbcolor` | 1.0.1 | `MIT OR SEE LICENSE IN FEEL-FREE.md` → MIT | Copyright (c) 2016 Stoyan Stefanov, http://phpied.com/ |
| `roughjs` | 4.6.6 | MIT | Copyright (c) 2019 Preet Shihn |
| `safer-buffer` | 2.1.2 | MIT | Copyright (c) 2018 Nikita Skovoroda `<chalkerx@gmail.com>` |
| `stackblur-canvas` | 2.7.0 | MIT | Copyright (c) 2010 Mario Klingemann |
| `stylis` | 4.4.0 | MIT | Copyright (c) 2016-present Sultan Tarimo |
| `svg-pathdata` | 6.0.3 | MIT | Copyright © 2017 Nicolas Froidure |
| `text-segmentation` | 1.0.3 | MIT | Copyright (c) 2021 Niklas von Hertzen |
| `tinyexec` | 1.5.1 | MIT | Copyright (c) 2024 Tinylibs |
| `ts-dedent` | 2.3.0 | MIT | Copyright (c) 2018 Tamino Martinius |
| `utrie` | 1.0.2 | MIT | Copyright (c) 2021 Niklas von Hertzen |

수집 경로에 설명이 필요한 항목은 다음과 같다.

- `@tauri-apps/api` 는 `LICENSE_MIT` 와 `LICENSE_APACHE-2.0` 을 함께 배포한다. MIT 를 택하고
  `LICENSE_MIT` 의 저작권 줄을 실었다.
- `@tauri-apps/plugin-autostart`·`plugin-dialog`·`plugin-opener` 는 라이선스 본문 파일 없이
  `LICENSE.spdx` 만 동봉한다. 위 저작권 줄은 그 파일의 `PackageCopyrightText` 값이다.
- `rgbcolor` 의 `FEEL-FREE.md` 는 라이선스 조건이 아니라 저자의 자유 이용 안내문이므로,
  선택지 중 조건이 명확한 MIT 를 택하고 `LICENSE.md` 의 저작권 줄을 실었다.
- `marked` 의 `LICENSE` 는 MIT 고지("## Marked") 뒤에 John Gruber 의 원본 Markdown 고지
  ("## Markdown", BSD 형식)를 함께 싣는다. 이 고지는 바이너리 배포 시에도 재현을 요구하므로 아래
  MIT 허가 고지 다음에 원문 그대로 옮겼다. `mermaid` 가 따로 설치하는 `marked` 16.4.2
  (`node_modules/mermaid/node_modules/marked/LICENSE.md`)도 같은 두 고지를 담고 있어 그 원문으로
  갈음한다.
- `khroma` 는 `package.json` 에 `license` 필드가 없다. 동봉된 `license` 파일이 MIT 전문이므로
  MIT 로 분류하고 그 파일의 저작권 줄을 실었다.
- `es-toolkit` 은 `LICENSE` 와 함께 `NOTICE` 를 동봉한다. `NOTICE` 는 compat 계층이 Lodash 에서
  유래했음을 밝히고 Lodash 의 저작권 고지와 MIT 허가 고지를 싣는다. 위 표에 두 저작권 줄을 함께
  실었다.
- `lodash-es` 의 `LICENSE` 끝에 있는 CC0 문단은 문서 속 예제 코드에만 적용되므로 저작권 줄로
  옮기지 않았다.
- `import-meta-resolve` 의 `license` 는 Node.js 에서 파생한 부분의 MIT 고지(Node.js
  contributors·Joyent)를 함께 싣는다. 위 표에 세 저작권 줄을 모두 실었다.
- `cytoscape` 가 동봉한 `license-update.mjs` 는 연도를 갱신하는 스크립트라 고지 근거로 쓰지 않고
  `LICENSE` 의 저작권 줄만 실었다.
- 같은 이름이 두 버전으로 실린 `commander`·`cose-base`·`layout-base` 는 상위 패키지가 서로 다른
  버전을 요구해 `node_modules` 에 둘 다 설치된 것이다.

위 패키지에 공통으로 적용되는 MIT 허가 고지 전문을 한 번만 싣는다. 각 패키지의 저작권 고지는
위 표의 해당 줄로 갈음한다.

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

`marked` 의 `LICENSE` 에 동봉된 Markdown 고지 원문은 다음과 같다.

```
Copyright © 2004, John Gruber
http://daringfireball.net/
All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
* Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
* Neither the name “Markdown” nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

This software is provided by the copyright holders and contributors “as is” and any express or implied warranties, including, but not limited to, the implied warranties of merchantability and fitness for a particular purpose are disclaimed. In no event shall the copyright owner or contributors be liable for any direct, indirect, incidental, special, exemplary, or consequential damages (including, but not limited to, procurement of substitute goods or services; loss of use, data, or profits; or business interruption) however caused and on any theory of liability, whether in contract, strict liability, or tort (including negligence or otherwise) arising in any way out of the use of this software, even if advised of the possibility of such damage.
```

### 4.2 pako 의 Zlib 부분

`pako` 의 npm 라이선스 필드는 `MIT AND Zlib` 다. `AND` 는 선택형이 아니라 두 라이선스가 동시에
적용된다는 뜻이다. 패키지의 `README.md` 가 밝히듯 `/lib/zlib` 폴더만 Zlib 라이선스이고 나머지는
MIT 다. Zlib 고지 원문은 별도 라이선스 파일이 아니라 `node_modules/pako/lib/zlib/*.js` 각
파일의 머리말 주석으로 동봉되어 있으며, 그 내용은 다음과 같다.

```
(C) 1995-2013 Jean-loup Gailly and Mark Adler
(C) 2014-2017 Vitaly Puzrin and Andrey Tupitsin

This software is provided 'as-is', without any express or implied
warranty. In no event will the authors be held liable for any damages
arising from the use of this software.

Permission is granted to anyone to use this software for any purpose,
including commercial applications, and to alter it and redistribute it
freely, subject to the following restrictions:

1. The origin of this software must not be misrepresented; you must not
  claim that you wrote the original software. If you use this software
  in a product, an acknowledgment in the product documentation would be
  appreciated but is not required.
2. Altered source versions must be plainly marked as such, and must not be
  misrepresented as being the original software.
3. This notice may not be removed or altered from any source distribution.
```

### 4.3 dompurify — Apache-2.0

`dompurify` 3.4.17 는 `MPL-2.0 OR Apache-2.0` 이중 라이선스이며, 3 절이 선언한 대로
Apache-2.0 을 택한다.

이 패키지가 동봉한 `LICENSE` 파일은 저작권자 자리가 `Copyright [yyyy] [name of copyright
owner]` 로 비어 있는 Apache-2.0 템플릿이라 저작권자를 특정할 수 없다. 그래서 배포 산출물
`node_modules/dompurify/dist/purify.js` 첫 줄의 소스 배너를 저작권 근거로 삼는다. 즉 아래
문구의 출처는 라이선스 파일이 아니라 **소스 배너**다.

```
DOMPurify 3.4.17 | (c) Cure53 and other contributors | Released under the Apache license 2.0 and Mozilla Public License 2.0 | github.com/cure53/DOMPurify/blob/3.4.17/LICENSE
```

Apache-2.0 §4(a) 는 라이선스 사본을 함께 전달할 것을 요구한다. 전문은
https://www.apache.org/licenses/LICENSE-2.0 에 있으며, 패키지에 동봉된 사본은
`node_modules/dompurify/LICENSE` 에 있다. §4(d) 는 배포물에 `NOTICE` 파일이 있을 때 그 내용을
전달할 것을 요구하는데, `dompurify` 3.4.17 배포물에는 `NOTICE` 파일이 없으므로 이 항목에서
전달할 추가 고지는 없다. 위 소스 배너는 번들된 코드 안에 그대로 남아 있어 §4(b) 의 수정 고지
요건과도 충돌하지 않는다.

### 4.4 ISC 를 적용하는 패키지

`mermaid` 가 쓰는 D3 모듈과 그 의존성이다. 저작권 고지는 각 패키지의 `LICENSE` 에서 그대로 옮긴
것이다.

| 패키지 | 버전 | 라이선스 | 저작권 고지 |
|---|---|---|---|
| `d3` | 7.9.2 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-array` | 3.2.5 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-axis` | 3.0.1 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-brush` | 3.0.1 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-chord` | 3.0.2 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-color` | 3.1.1 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-contour` | 4.0.3 | ISC | Copyright 2012-2026 Mike Bostock |
| `d3-delaunay` | 6.0.6 | ISC | Copyright 2018-2026 Observable, Inc.<br>Copyright 2021 Mapbox |
| `d3-dispatch` | 3.0.2 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-drag` | 3.0.1 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-dsv` | 3.0.2 | ISC | Copyright 2013-2026 Mike Bostock |
| `d3-fetch` | 3.0.2 | ISC | Copyright 2016-2026 Mike Bostock |
| `d3-force` | 3.0.1 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-format` | 3.1.3 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-geo` | 3.1.2 | ISC | Copyright 2010-2026 Mike Bostock<br>Copyright 2008-2012 Charles Karney |
| `d3-hierarchy` | 3.1.3 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-interpolate` | 3.0.2 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-path` | 3.1.1 | ISC | Copyright 2015-2026 Mike Bostock |
| `d3-polygon` | 3.0.2 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-quadtree` | 3.0.2 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-random` | 3.0.2 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-scale` | 4.0.3 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-scale-chromatic` | 3.1.1 | ISC | Copyright 2010-2026 Mike Bostock<br>Copyright 2002 Cynthia Brewer, Mark Harrower, and The Pennsylvania State University |
| `d3-selection` | 3.0.1 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-shape` | 3.2.1 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-time` | 3.1.1 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-time-format` | 4.1.1 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-timer` | 3.0.2 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-transition` | 3.0.2 | ISC | Copyright 2010-2026 Mike Bostock |
| `d3-zoom` | 3.0.1 | ISC | Copyright 2010-2026 Mike Bostock |
| `delaunator` | 5.1.0 | ISC | Copyright (c) 2026, Mapbox |
| `internmap` | 1.0.1 | ISC | Copyright 2021 Mike Bostock |
| `internmap` | 2.0.3 | ISC | Copyright 2021 Mike Bostock |

`d3-geo` 의 `LICENSE` 는 ISC 고지 뒤에 GeographicLib 1.12 이후 버전에 적용되는 MIT 고지
(Copyright 2008-2012 Charles Karney)를 함께 싣는다. 그 허가 고지 전문은 4.1 의 MIT 허가 고지와
같다. `d3-scale-chromatic` 의 `LICENSE` 가 함께 싣는 ColorBrewer 고지(Apache-2.0)는 4.6 에서
다룬다. `delaunator` 의 `LICENSE` 는 맨 앞에 "ISC License" 제목 줄이 있을 뿐 허가 고지 본문은
아래와 같다.

위 패키지에 공통으로 적용되는 ISC 허가 고지 전문은 다음과 같다. 각 패키지의 저작권 고지는 위 표의
해당 줄로 갈음한다.

```
Permission to use, copy, modify, and/or distribute this software for any purpose
with or without fee is hereby granted, provided that the above copyright notice
and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH
REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY AND
FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT,
INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS
OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER
TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF
THIS SOFTWARE.
```

### 4.5 BSD-3-Clause 를 적용하는 패키지

| 패키지 | 버전 | 라이선스 | 저작권 고지 |
|---|---|---|---|
| `d3-array` | 2.12.1 | BSD-3-Clause | Copyright 2010-2020 Mike Bostock |
| `d3-ease` | 3.0.2 | BSD-3-Clause | Copyright 2010-2026 Mike Bostock<br>Copyright 2001 Robert Penner |
| `d3-path` | 1.0.9 | BSD-3-Clause | Copyright 2015-2016 Mike Bostock |
| `d3-sankey` | 0.12.3 | BSD-3-Clause | Copyright 2015, Mike Bostock |
| `d3-shape` | 1.3.7 | BSD-3-Clause | Copyright 2010-2015 Mike Bostock |
| `rw` | 1.3.3 | BSD-3-Clause | Copyright (c) 2014-2016, Michael Bostock |

`d3-sankey` 가 자기 아래에 따로 설치하는 `d3-array` 2.12.1·`d3-path` 1.0.9·`d3-shape` 1.3.7 은
최상위의 같은 이름 패키지(ISC, 4.4)와 버전도 라이선스도 다르다. BSD-3-Clause 는 바이너리 배포 시
저작권 고지·조건 목록·면책 문구의 재현을 요구하므로 본문을 그대로 싣는다. `rw` 를 뺀 다섯 패키지의
본문은 다음과 같다.

```
All rights reserved.

Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notice, this
  list of conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright notice,
  this list of conditions and the following disclaimer in the documentation
  and/or other materials provided with the distribution.

* Neither the name of the author nor the names of contributors may be used to
  endorse or promote products derived from this software without specific prior
  written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR
ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON
ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

`rw` 의 본문은 3 항과 면책 문구에 저작권자 이름을 적어 위와 다르므로 따로 싣는다.

```
Copyright (c) 2014-2016, Michael Bostock
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notice, this
  list of conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright notice,
  this list of conditions and the following disclaimer in the documentation
  and/or other materials provided with the distribution.

* The name Michael Bostock may not be used to endorse or promote products
  derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL MICHAEL BOSTOCK BE LIABLE FOR ANY DIRECT,
INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING,
BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY
OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE,
EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

### 4.6 chevrotain — Apache-2.0

| 패키지 | 버전 | 라이선스 | 저작자 표시 |
|---|---|---|---|
| `@chevrotain/cst-dts-gen` | 13.2.0 | Apache-2.0 | Shahar Soel |
| `@chevrotain/gast` | 13.2.0 | Apache-2.0 | Shahar Soel |
| `@chevrotain/regexp-to-ast` | 13.2.0 | Apache-2.0 | Shahar Soel |
| `@chevrotain/types` | 13.2.0 | Apache-2.0 | Shahar Soel |
| `@chevrotain/utils` | 13.2.0 | Apache-2.0 | Shahar Soel |
| `chevrotain` | 13.2.0 | Apache-2.0 | Shahar Soel |

여섯 패키지가 동봉한 `LICENSE.txt` 는 저작권자 자리가 `Copyright [yyyy] [name of copyright
owner]` 로 비어 있는 Apache-2.0 템플릿이고, 배포 산출물(`lib/*.mjs`)에도 저작권 배너가 없다.
저작권자를 특정할 근거는 `chevrotain`·`@chevrotain/types`·`@chevrotain/utils` 의 `package.json`
`author` 필드(Shahar Soel)뿐이다. 나머지 세 패키지는 같은 저장소(Chevrotain/chevrotain)에서
함께 배포되므로 같은 저작자 표시를 위 표에 실었다.

Apache-2.0 §4(a) 는 라이선스 사본을 함께 전달할 것을 요구한다. 전문은
https://www.apache.org/licenses/LICENSE-2.0 에 있으며, 패키지에 동봉된 사본은
`node_modules/chevrotain/LICENSE.txt` 에 있다. 여섯 패키지 모두 `NOTICE` 파일이 없으므로 §4(d) 로
전달할 추가 고지는 없다.

`d3-scale-chromatic`(4.4)의 `LICENSE` 는 ColorBrewer 색 구성표에 Apache-2.0 이 적용된다고 밝히며
그 고지는 다음과 같다. 이 부분에도 `NOTICE` 파일은 없다.

```
Apache-Style Software License for ColorBrewer software and ColorBrewer Color Schemes

Copyright 2002 Cynthia Brewer, Mark Harrower, and The Pennsylvania State University

Licensed under the Apache License, Version 2.0 (the "License"); you may not use
this file except in compliance with the License. You may obtain a copy of the
License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed
under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR
CONDITIONS OF ANY KIND, either express or implied. See the License for the
specific language governing permissions and limitations under the License.
```

### 4.7 elkjs — EPL-2.0

`elkjs` 0.12.2 는 `EPL-2.0 OR GPL-3.0-or-later` 이중 라이선스이며, 3 절이 선언한 대로 EPL-2.0 을
택한다. `mermaid` 가 `flowchart-elk` 배치에 쓰는 의존성으로, 번들에는 별도 청크로 실린다.

저작권 고지는 배포 산출물 `node_modules/elkjs/lib/elk.bundled.js` 의 머리말 주석에서 옮긴
것이다(동봉된 `LICENSE.md` 는 저작권 줄 없는 EPL-2.0 전문이다).

```
Copyright (c) 2017 Kiel University and others.
Copyright (c) 2021 Kiel University and others.
```

CmdQ 는 `elkjs` 를 수정하지 않고 Object Code 로만 배포한다. EPL-2.0 §3.1(a) 에 따라 밝히면,
`elkjs` 의 Source Code 는 EPL-2.0 아래 https://github.com/kieler/elkjs 와 npm 패키지
`elkjs@0.12.2` 에서 받을 수 있다.

`node_modules/elkjs/LICENSE.md` 에 동봉된 EPL-2.0 전문은 다음과 같다.

```
# Eclipse Public License - v 2.0

THE ACCOMPANYING PROGRAM IS PROVIDED UNDER THE TERMS OF THIS ECLIPSE
PUBLIC LICENSE (“AGREEMENT”). ANY USE, REPRODUCTION OR DISTRIBUTION OF
THE PROGRAM CONSTITUTES RECIPIENT'S ACCEPTANCE OF THIS AGREEMENT.

## 1. DEFINITIONS

“Contribution” means:

-   a\) in the case of the initial Contributor, the initial content
    Distributed under this Agreement, and
-   b\) in the case of each subsequent Contributor:
    -   i\) changes to the Program, and
    -   ii\) additions to the Program;

    where such changes and/or additions to the Program originate from
    and are Distributed by that particular Contributor. A Contribution
    “originates” from a Contributor if it was added to the Program by
    such Contributor itself or anyone acting on such Contributor's
    behalf. Contributions do not include changes or additions to the
    Program that are not Modified Works.

“Contributor” means any person or entity that Distributes the Program.

“Licensed Patents” mean patent claims licensable by a Contributor which
are necessarily infringed by the use or sale of its Contribution alone
or when combined with the Program.

“Program” means the Contributions Distributed in accordance with this
Agreement.

“Recipient” means anyone who receives the Program under this Agreement
or any Secondary License (as applicable), including Contributors.

“Derivative Works” shall mean any work, whether in Source Code or other
form, that is based on (or derived from) the Program and for which the
editorial revisions, annotations, elaborations, or other modifications
represent, as a whole, an original work of authorship.

“Modified Works” shall mean any work in Source Code or other form that
results from an addition to, deletion from, or modification of the
contents of the Program, including, for purposes of clarity any new file
in Source Code form that contains any contents of the Program. Modified
Works shall not include works that contain only declarations,
interfaces, types, classes, structures, or files of the Program solely
in each case in order to link to, bind by name, or subclass the Program
or Modified Works thereof.

“Distribute” means the acts of a) distributing or b) making available in
any manner that enables the transfer of a copy.

“Source Code” means the form of a Program preferred for making
modifications, including but not limited to software source code,
documentation source, and configuration files.

“Secondary License” means either the GNU General Public License, Version
2.0, or any later versions of that license, including any exceptions or
additional permissions as identified by the initial Contributor.

## 2. GRANT OF RIGHTS

-   a\) Subject to the terms of this Agreement, each Contributor hereby
    grants Recipient a non-exclusive, worldwide, royalty-free copyright
    license to reproduce, prepare Derivative Works of, publicly display,
    publicly perform, Distribute and sublicense the Contribution of such
    Contributor, if any, and such Derivative Works.
-   b\) Subject to the terms of this Agreement, each Contributor hereby
    grants Recipient a non-exclusive, worldwide, royalty-free patent license
    under Licensed Patents to make, use, sell, offer to sell, import and
    otherwise transfer the Contribution of such Contributor, if any, in
    Source Code or other form. This patent license shall apply to the
    combination of the Contribution and the Program if, at the time the
    Contribution is added by the Contributor, such addition of the
    Contribution causes such combination to be covered by the
    Licensed Patents. The patent license shall not apply to any other
    combinations which include the Contribution. No hardware per se is
    licensed hereunder.
-   c\) Recipient understands that although each Contributor grants the
    licenses to its Contributions set forth herein, no assurances are
    provided by any Contributor that the Program does not infringe the
    patent or other intellectual property rights of any other entity. Each
    Contributor disclaims any liability to Recipient for claims brought by
    any other entity based on infringement of intellectual property rights
    or otherwise. As a condition to exercising the rights and licenses
    granted hereunder, each Recipient hereby assumes sole responsibility to
    secure any other intellectual property rights needed, if any. For
    example, if a third party patent license is required to allow Recipient
    to Distribute the Program, it is Recipient's responsibility to acquire
    that license before distributing the Program.
-   d\) Each Contributor represents that to its knowledge it has sufficient
    copyright rights in its Contribution, if any, to grant the copyright
    license set forth in this Agreement.
-   e\) Notwithstanding the terms of any Secondary License, no Contributor
    makes additional grants to any Recipient (other than those set forth in
    this Agreement) as a result of such Recipient's receipt of the Program
    under the terms of a Secondary License (if permitted under the terms of
    Section 3).

## 3. REQUIREMENTS

3.1 If a Contributor Distributes the Program in any form, then:

-   a\) the Program must also be made available as Source Code, in accordance
    with section 3.2, and the Contributor must accompany the Program with a
    statement that the Source Code for the Program is available under this
    Agreement, and informs Recipients how to obtain it in a reasonable
    manner on or through a medium customarily used for software exchange;
    and
-   b\) the Contributor may Distribute the Program under a license different
    than this Agreement, provided that such license:
    -   i\) effectively disclaims on behalf of all other Contributors all
        warranties and conditions, express and implied, including warranties or
        conditions of title and non-infringement, and implied warranties or
        conditions of merchantability and fitness for a particular purpose;
    -   ii\) effectively excludes on behalf of all other Contributors all
        liability for damages, including direct, indirect, special, incidental
        and consequential damages, such as lost profits;
    -   iii\) does not attempt to limit or alter the recipients' rights in the
        Source Code under section 3.2; and
    -   iv\) requires any subsequent distribution of the Program by any party to
        be under a license that satisfies the requirements of this section 3.

3.2 When the Program is Distributed as Source Code:

-   a\) it must be made available under this Agreement, or if the Program (i)
    is combined with other material in a separate file or files made
    available under a Secondary License, and (ii) the initial Contributor
    attached to the Source Code the notice described in Exhibit A of this
    Agreement, then the Program may be made available under the terms of
    such Secondary Licenses, and
-   b\) a copy of this Agreement must be included with each copy of
    the Program.

3.3 Contributors may not remove or alter any copyright, patent,
trademark, attribution notices, disclaimers of warranty, or limitations
of liability (‘notices’) contained within the Program from any copy of
the Program which they Distribute, provided that Contributors may add
their own appropriate notices.

## 4. COMMERCIAL DISTRIBUTION

Commercial distributors of software may accept certain responsibilities
with respect to end users, business partners and the like. While this
license is intended to facilitate the commercial use of the Program, the
Contributor who includes the Program in a commercial product offering
should do so in a manner which does not create potential liability for
other Contributors. Therefore, if a Contributor includes the Program in
a commercial product offering, such Contributor (“Commercial
Contributor”) hereby agrees to defend and indemnify every other
Contributor (“Indemnified Contributor”) against any losses, damages and
costs (collectively “Losses”) arising from claims, lawsuits and other
legal actions brought by a third party against the Indemnified
Contributor to the extent caused by the acts or omissions of such
Commercial Contributor in connection with its distribution of the
Program in a commercial product offering. The obligations in this
section do not apply to any claims or Losses relating to any actual or
alleged intellectual property infringement. In order to qualify, an
Indemnified Contributor must: a) promptly notify the Commercial
Contributor in writing of such claim, and b) allow the Commercial
Contributor to control, and cooperate with the Commercial Contributor
in, the defense and any related settlement negotiations. The Indemnified
Contributor may participate in any such claim at its own expense.

For example, a Contributor might include the Program in a commercial
product offering, Product X. That Contributor is then a Commercial
Contributor. If that Commercial Contributor then makes performance
claims, or offers warranties related to Product X, those performance
claims and warranties are such Commercial Contributor's responsibility
alone. Under this section, the Commercial Contributor would have to
defend claims against the other Contributors related to those
performance claims and warranties, and if a court requires any other
Contributor to pay any damages as a result, the Commercial Contributor
must pay those damages.

## 5. NO WARRANTY {#warranty}

EXCEPT AS EXPRESSLY SET FORTH IN THIS AGREEMENT, AND TO THE EXTENT
PERMITTED BY APPLICABLE LAW, THE PROGRAM IS PROVIDED ON AN “AS IS”
BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, EITHER EXPRESS OR
IMPLIED INCLUDING, WITHOUT LIMITATION, ANY WARRANTIES OR CONDITIONS OF
TITLE, NON-INFRINGEMENT, MERCHANTABILITY OR FITNESS FOR A PARTICULAR
PURPOSE. Each Recipient is solely responsible for determining the
appropriateness of using and distributing the Program and assumes all
risks associated with its exercise of rights under this Agreement,
including but not limited to the risks and costs of program errors,
compliance with applicable laws, damage to or loss of data, programs or
equipment, and unavailability or interruption of operations.

## 6. DISCLAIMER OF LIABILITY {#disclaimer}

EXCEPT AS EXPRESSLY SET FORTH IN THIS AGREEMENT, AND TO THE EXTENT
PERMITTED BY APPLICABLE LAW, NEITHER RECIPIENT NOR ANY CONTRIBUTORS
SHALL HAVE ANY LIABILITY FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,
EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING WITHOUT LIMITATION LOST
PROFITS), HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OR DISTRIBUTION OF THE PROGRAM OR THE
EXERCISE OF ANY RIGHTS GRANTED HEREUNDER, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGES.

## 7. GENERAL

If any provision of this Agreement is invalid or unenforceable under
applicable law, it shall not affect the validity or enforceability of
the remainder of the terms of this Agreement, and without further action
by the parties hereto, such provision shall be reformed to the minimum
extent necessary to make such provision valid and enforceable.

If Recipient institutes patent litigation against any entity (including
a cross-claim or counterclaim in a lawsuit) alleging that the Program
itself (excluding combinations of the Program with other software or
hardware) infringes such Recipient's patent(s), then such Recipient's
rights granted under Section 2(b) shall terminate as of the date such
litigation is filed.

All Recipient's rights under this Agreement shall terminate if it fails
to comply with any of the material terms or conditions of this Agreement
and does not cure such failure in a reasonable period of time after
becoming aware of such noncompliance. If all Recipient's rights under
this Agreement terminate, Recipient agrees to cease use and distribution
of the Program as soon as reasonably practicable. However, Recipient's
obligations under this Agreement and any licenses granted by Recipient
relating to the Program shall continue and survive.

Everyone is permitted to copy and distribute copies of this Agreement,
but in order to avoid inconsistency the Agreement is copyrighted and may
only be modified in the following manner. The Agreement Steward reserves
the right to publish new versions (including revisions) of this
Agreement from time to time. No one other than the Agreement Steward has
the right to modify this Agreement. The Eclipse Foundation is the
initial Agreement Steward. The Eclipse Foundation may assign the
responsibility to serve as the Agreement Steward to a suitable separate
entity. Each new version of the Agreement will be given a distinguishing
version number. The Program (including Contributions) may always be
Distributed subject to the version of the Agreement under which it was
received. In addition, after a new version of the Agreement is
published, Contributor may elect to Distribute the Program (including
its Contributions) under the new version.

Except as expressly stated in Sections 2(a) and 2(b) above, Recipient
receives no rights or licenses to the intellectual property of any
Contributor under this Agreement, whether expressly, by implication,
estoppel or otherwise. All rights in the Program not expressly granted
under this Agreement are reserved. Nothing in this Agreement is intended
to be enforceable by any entity that is not a Contributor or Recipient.
No third-party beneficiary rights are created under this Agreement.

## Exhibit A – Form of Secondary Licenses Notice {#exhibit-a}

“This Source Code may also be made available under the following
Secondary Licenses when the conditions for such availability set forth
in the Eclipse Public License, v. 2.0 are satisfied: GNU General Public License v3.0 or later”

> Simply including a copy of this Agreement, including this Exhibit A is
> not sufficient to license the Source Code under Secondary Licenses.
>
> If it is not possible or desirable to put the notice in a particular
> file, then You may include the notice in a location (such as a LICENSE
> file in a relevant directory) where a recipient would be likely to
> look for such a notice.
>
> You may add additional accurate notices of copyright ownership.
```

### 4.8 robust-predicates — Unlicense

`robust-predicates` 3.0.3 은 Unlicense 로 퍼블릭 도메인에 헌정되어 고지 의무가 없다. 출처를 밝히기
위해 목록에만 싣는다.

### 4.9 버전 기준

이 절의 버전 목록은 `package-lock.json` 에 실제 설치된 버전 기준이다(`package.json` 의 semver
범위가 아니다). 의존성을 갱신하면 이 절의 표와 저작권 고지도 함께 갱신한다.

### 4.10 번들 포함 여부 대조

2026-12-13 에 `npx vite build --sourcemap` 으로 빌드하고 `assets/*.map` 의 `sources` 에 나오는
`node_modules` 패키지 62 개를 이 절의 표와 대조했다. 62 개 모두 표나 절에 있고 버전도
`package-lock.json` 과 같다. 반대로 표에는 있으나 `sources` 에 이름이 나오지 않는 패키지는
아래와 같이 확인했다.

- `css-line-break` 2.1.0·`text-segmentation` 1.0.3·`utrie` 1.0.2·`base64-arraybuffer` 1.0.2 는
  번들에 **들어간다**. `html2canvas` 가 이 네 패키지를 미리 묶은 `dist/html2canvas.esm.js` 를
  배포하고(파일 안에 각 패키지의 이름·버전 배너가 있다), sourcemap 에는 그 파일 하나만 나온다.
- `hachure-fill`·`path-data-parser`·`points-on-curve`·`points-on-path` 도 같은 이유로 번들에
  **들어간다**. `roughjs` 의 `bundled/rough.esm.js` 는 import 문 없이 이 네 패키지를 안에 묶은
  파일이며, `path-data-parser` 의 인자 수 표가 빌드 결과(`mermaid.core` 청크)에 그대로 있다.
- `regenerator-runtime` 0.13.11 패키지는 번들에 **들어가지 않는다**. `canvg` 의
  `lib/index.es.js` 가 이 패키지를 가져오지 않기 때문이다. 다만 `dompurify` 의
  `dist/purify.es.mjs` 가 Babel 헬퍼를 안에 묶으며 `regenerator-runtime -- Copyright (c)
  2014-present, Facebook, Inc. -- license (MIT)` 배너를 남기고, 이 배너가 빌드 결과에 실린다.
  그래서 표의 줄은 그대로 둔다.
- `@antfu/install-pkg`·`@iconify/types`·`commander`·`iconv-lite`·`import-meta-resolve`·
  `package-manager-detector`·`safer-buffer`·`tinyexec`·`d3`·`d3-brush`·`d3-chord`·`d3-contour`·
  `d3-delaunay`·`d3-dispatch`·`d3-drag`·`d3-dsv`·`d3-ease`·`d3-fetch`·`d3-force`·`d3-geo`·
  `d3-polygon`·`d3-quadtree`·`d3-random`·`d3-timer`·`d3-transition`·`d3-zoom`·`delaunator`·
  `internmap`·`rw`·`@chevrotain/cst-dts-gen`·`@chevrotain/types` 는 이번 빌드 결과에 없다.
  타입 선언·Node 전용 경로이거나 트리 셰이킹으로 빠진 것이다. `mermaid` 의 의존성 트리에 있어
  쓰는 기능이 바뀌면 번들에 들어올 수 있으므로 표에는 남겨 둔다.
