# BUILD — how a chapter goes from text to a published asset

This note is for any agent adding the next chapter of قصص الأنبياء. It assumes no memory of how chapter v1 was made.

## 1. The text

- Source archive: `qisas-2026-12-20` — one directory per chapter under `qisas/`, each holding `part-NN.txt`, plus `manifest.json`.
- Book: قصص الأنبياء (مستلّ من «البداية والنهاية») — ابن كثير، ت ٧٧٤هـ / ١٣٧٣م.
- Edition: تحقيق د. مصطفى عبد الواحد، مطبعة دار التأليف، القاهرة، ط١، ١٣٨٨هـ / ١٩٦٨م. Digitised copy: المكتبة الشاملة، الكتاب ٩٣٢ — https://shamela.ws/book/932
- **Chapter order is `manifest.json` order** (28 chapters: adam, idris, nuh, hud, salih, ibrahim, lut, shuayb, ismail, ishaq, yusuf, ayyub, dhulkifl, umam, yunus, musa, yusha, khidr, hizqil, alyasa, shamwil, dawud, sulayman, bayt, daniyal, uzayr, zakariya, isa). Do not invent an order.
- Never rewrite, summarise, shorten or reorder the text. Narrate `part-NN.txt` exactly as it is, in part order.
- Sizes: `python3 -c "import json,glob,os;m=json.load(open('manifest.json'));[print(p['slug'],p['parts'],sum(len(open(f,encoding='utf-8').read()) for f in sorted(glob.glob(p['slug']+'/part-*.txt')))) for p in m['prophets']]"`

## 2. Narration

- `tools speak` is **main-agent only**. A task agent cannot call it. Send the text to main in a **message body** — `speak` takes text, it cannot read a file — and main returns one `.m4a`.
- Voice: **Charon**, chosen by Amr. Use the same voice and identical delivery instructions for every chunk of every chapter.
- Split at sentence boundaries (and at commas inside very long sentences) into delivery files of **at most 2,400 characters** — that is the measured ceiling for one narration call at this voice (4,096 characters is the stated limit but a 3,799-character call failed, and the audio cap bites first). Send three files per message.
- Generate every chunk, concatenate in order, and encode **once** at the end. One re-encode, not one per chunk.

## 3. Encode

```bash
ffmpeg -i concat.wav -ac 1 -ar 24000 -c:a aac -b:a 32k out.m4a
ffmpeg -i out.m4a -c copy -movflags +faststart final.m4a   # index (moov) at the front
```

Check before publishing:
- `ffprobe -v error -show_entries format=duration,size,bit_rate:stream=codec_name,channels,sample_rate -of default=noprint_wrappers=1 final.m4a`
- `ffmpeg -hide_banner -i final.m4a -af volumedetect -f null -` (mean should sit near -18 dB, peak 0 dB)
- `ffmpeg -hide_banner -i final.m4a -af silencedetect=noise=-45dB:d=1.5 -f null -` (no long silence = no chunk came back empty)
- `tools read --file-path final.m4a` returns a transcript — read it to confirm the right chapter, in order, to the end.

## 4. Publish

- Repo: `amrkassar6-dot/yaqeen-qisas` (public). A release needs a commit, and the README already provides one.
- Sign-in: the GitHub account has **no password and no passkey**. Sign in with **Google** (vault entry «Google account (Amr)», amrkassar6@gmail.com). Google then sends a 2-Step prompt to his phone (tap Yes, then the number shown), and GitHub sends a device-verification code by email. Ask main for any code; never guess one.
- Create the release at `https://github.com/amrkassar6-dot/yaqeen-qisas/releases/new`: tag `v<N>` (create on publish), title `قصص الأنبياء — الصوت`, body with the source line, upload the asset, Publish release.
- Asset name: `yaqeen-qisas-<slug>.m4a`.
- **Upload limit: 25 MiB per file** through the browser (`cloud_browser upload-file`). A chapter longer than that is published as ordered parts: `yaqeen-qisas-<slug>-01.m4a`, `-02.m4a`, … and the release body lists them in order. At 32 kbps, 25 MiB is about 1 h 49 m.
- Add the chapter's row to the README table (الإصدار / القسم / الملف / المدة).

## 5. Verify (unauthenticated)

```bash
curl -sSL -o /tmp/dl.m4a -w 'http=%{http_code} type=%{content_type} size=%{size_download}\n' \
  https://github.com/amrkassar6-dot/yaqeen-qisas/releases/download/v<N>/<asset>
md5sum /tmp/dl.m4a            # must equal the local file's md5
sha256sum /tmp/dl.m4a         # must equal the sha256 GitHub prints on the release page
```

The download must return 200 with the exact byte size, with no cookies and no token.

## 6. Delivery limits worth knowing

- A message between agents carries at most 20 MB, so a finished chapter comes back in batches, one .m4a per batch of three files.
- The browser cannot upload a file over 25 MiB, which is why a long chapter is published as ordered parts in one release.
- Never re-narrate to fix one letter: record it in CORRECTIONS.md instead.

## 7. Published so far

| Tag | Chapter | Book position | Asset | Duration |
| --- | --- | --- | --- | --- |
| v1 | اليسع عليه السلام | 20 | `yaqeen-qisas-alyasa.m4a` | 4:10 |
| v2 | آدم عليه السلام | 1 | `yaqeen-qisas-adam-01.m4a` … `-16.m4a` (16 parts) | 2:29:21 |
| v6 | صالح عليه السلام | 5 | `yaqeen-qisas-salih-01.m4a` … `-06.m4a` (6 parts) | 45:59 |
| v7 | إبراهيم عليه السلام | 6 | `yaqeen-qisas-ibrahim-01.m4a` … `-21.m4a` (21 parts) | 2:48:06 |

### v7 إبراهيم — the 21 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-ibrahim-01.m4a` | 2,179,839 | 523.56 | `46de470b7e3a2dab50919cd5841026a8fbc18893e526f91e94567f5bc73a2976` |
| `yaqeen-qisas-ibrahim-02.m4a` | 2,135,144 | 512.84 | `245f82155f34497e4cd3befde447fe960f67bc9450a09145bf754a8145cf7032` |
| `yaqeen-qisas-ibrahim-03.m4a` | 2,006,388 | 483.52 | `a015341a571f3a8eafb628b480f8fbe72f99dabd12e07db10c1799c5d489ba9b` |
| `yaqeen-qisas-ibrahim-04.m4a` | 2,209,578 | 531.08 | `f1637f525e5d26f8d17fa97058ffb48e7116d646f59606e9636d490aabf223e6` |
| `yaqeen-qisas-ibrahim-05.m4a` | 1,940,567 | 466.2 | `c33672ead3ddc9832bda3808e0b493ae7c48fd2e9628e3b11108cad6e2122b82` |
| `yaqeen-qisas-ibrahim-06.m4a` | 2,025,103 | 485.88 | `938eed718a5003d4cc85d4afb984f3b2e802614bcb827468fc510c03ed7600e9` |
| `yaqeen-qisas-ibrahim-07.m4a` | 2,007,241 | 481.32 | `0d7806fa7793222e797f4b3619fd276fc2037a7c5925622669728efd65b79a3e` |
| `yaqeen-qisas-ibrahim-08.m4a` | 1,997,021 | 480.0 | `118594f156510cb4d92d95414ebbb3bfb0fc5ba49916044929b3e7c0315849d3` |
| `yaqeen-qisas-ibrahim-09.m4a` | 2,175,152 | 522.64 | `9e4e56f2d9b96a4cad44d4c91d1a16e95cf842a4dc08d23ea8df0d28fb1b48cd` |
| `yaqeen-qisas-ibrahim-10.m4a` | 2,104,218 | 505.6 | `7047982c663286f1cf0349ec3af94200b6324f8e2e11fbdb1a6a23a1a4ac9fb2` |
| `yaqeen-qisas-ibrahim-11.m4a` | 2,186,429 | 525.28 | `42f250c4a49825a7de6399c57c46e395df25dd35cb65207dc337a8cfddd5dc1d` |
| `yaqeen-qisas-ibrahim-12.m4a` | 1,921,654 | 461.36 | `9f4f3dad2fb002d0750c289345db9bc906352d0399ff860c39c16f919e386048` |
| `yaqeen-qisas-ibrahim-13.m4a` | 2,186,331 | 525.56 | `517c1cda655095e526e925c0e38a52c0a90a0ec739c132628e8f6b3b9f5ff724` |
| `yaqeen-qisas-ibrahim-14.m4a` | 1,753,999 | 420.88 | `f7d84ce43747a36b965b5b400a3a8184eec151bd243be0826776ef9ed796eebc` |
| `yaqeen-qisas-ibrahim-15.m4a` | 2,029,056 | 487.72 | `f4ac13650746c2b252fe644684ce9bfed876e88080b39a95be5fde2fb55c40f5` |
| `yaqeen-qisas-ibrahim-16.m4a` | 2,011,812 | 483.16 | `58bfa2f2f0411eed124805223bc34b14df6db05095d068ac3d464987976faeda` |
| `yaqeen-qisas-ibrahim-17.m4a` | 2,294,253 | 551.72 | `8b666dc63ec78b88b429939827c017381310eecfc9a0b48de4682ca2cd2d2dbd` |
| `yaqeen-qisas-ibrahim-18.m4a` | 2,014,273 | 483.96 | `3da0a9bf9f7950a8ae26529be5e87f5efac657639e0d6fbca854a7b108a0be68` |
| `yaqeen-qisas-ibrahim-19.m4a` | 1,775,663 | 426.28 | `21da069ba7feeb4b420d2b6dd82b8122159bb8b8959115b24c782777c038d8ee` |
| `yaqeen-qisas-ibrahim-20.m4a` | 1,980,306 | 476.0 | `0ca8fa3ebff0f079c41abead2fa48421be1b2f28178c757cc254f6a4d83226b6` |
| `yaqeen-qisas-ibrahim-21.m4a` | 1,046,667 | 251.92 | `4649b04436136c775b12c637b4dc28e041d649e6b8e99d14b099f16e45e1a71e` |
| v8 | لوط عليه السلام | 7 | `yaqeen-qisas-lut-01.m4a` … `-05.m4a` (5 parts) | 39:51 |

### v8 لوط — the 5 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-lut-01.m4a` | 2,262,998 | 544.56 | `f88b0818d49472dce9a67bc4ba30c1f9ed20a8d80138ea5507bd962b249b0924` |
| `yaqeen-qisas-lut-02.m4a` | 2,335,711 | 561.36 | `37d54a96424cdb4e45830e5d413a59767ba78fb4da108a207f3146f3c01c7996` |
| `yaqeen-qisas-lut-03.m4a` | 2,246,810 | 540.84 | `a6f67a2a84941c7b695955001ac0a5ad731ff525cee7eb5f46ce9c228cbc8f08` |
| `yaqeen-qisas-lut-04.m4a` | 2,060,907 | 495.64 | `02cb40b5276e68412483424d8657c521bfb315f09ee353d687f883dfbc455927` |
| `yaqeen-qisas-lut-05.m4a` | 1,036,937 | 248.84 | `2d6aced65a68361005e9854f873d49e7569dcf768e6d1366babd92484bb99875` |
| v9 | شعيب عليه السلام | 8 | `yaqeen-qisas-shuayb-01.m4a` … `-04.m4a` (4 parts) | 36:29 |

### v9 شعيب — the 4 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-shuayb-01.m4a` | 2,312,954 | 556.12 | `642f6748b30e40915447f6c846cc68f1ee5a5b88b6cc1f684726a3528c2ff402` |
| `yaqeen-qisas-shuayb-02.m4a` | 1,892,756 | 454.96 | `37212fe545187f7bc0138c413b9b033cd24f3e9093ff2048fb21038100652f71` |
| `yaqeen-qisas-shuayb-03.m4a` | 2,096,719 | 503.76 | `465f172d5949bfa4309618f11e132718869ddf8f9c52a16f3ecc9dd7518729a1` |
| `yaqeen-qisas-shuayb-04.m4a` | 2,802,203 | 673.88 | `3e2618d2489a698b273a3cfcaa2afbcd92b03a667e1b7c2a5b7c29e7c4981830` |
| v10 | إسماعيل عليه السلام | 9 | `yaqeen-qisas-ismail-01.m4a` … `-02.m4a` (2 parts) | 9:23 |

### v10 إسماعيل — the 2 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-ismail-01.m4a` | 2,002,748 | 480.92 | `bdcd4a556d03421a27c748f8cf5b2472a7087537e31bc44fc63de82c10766009` |
| `yaqeen-qisas-ismail-02.m4a` | 344,735 | 82.48 | `a4e5d4c96b14e8f21909a4d2be7e64070dab2a8c2e36f981b064ee237b0ccd08` |
| v11 | إسحاق عليه السلام | 10 | `yaqeen-qisas-ishaq-01.m4a` … `-03.m4a` (3 parts) | 17:56 |

### v11 إسحاق — the 3 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-ishaq-01.m4a` | 2,105,150 | 505.72 | `a41ac848c90e0b35ab4f36cb2e65e79bef64cd1632ad3773e71cf5c526ccf357` |
| `yaqeen-qisas-ishaq-02.m4a` | 1,974,985 | 473.88 | `465a5e685feef1a9bb970387cfadb8950d1014342b3871c64852961514edb616` |
| `yaqeen-qisas-ishaq-03.m4a` | 403,944 | 96.88 | `42a6a12aa9b0fb4708a474815a14add8e874b35afd29215ffd57b6eb7491f7b9` |
| v12 | يوسف عليه السلام | 11 | `yaqeen-qisas-yusuf-01.m4a` … `-14.m4a` (14 parts) | 1:52:17 |

### v12 يوسف — the 14 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-yusuf-01.m4a` | 1,685,027 | 404.64 | `a4834627dbf8207d928d0180b66c137a5404f01143e025a55220c361924822bd` |
| `yaqeen-qisas-yusuf-02.m4a` | 2,072,653 | 497.88 | `9e85f863811b29bc612e11be17861a1c4a94672a94ee3b72ba5e4c34eb42b488` |
| `yaqeen-qisas-yusuf-03.m4a` | 2,305,024 | 553.60 | `3b9416df2101ec1923612bd8477aa3c34c5f7a84d2704fc2d8d9ee4d86cdb6d3` |
| `yaqeen-qisas-yusuf-04.m4a` | 2,024,570 | 486.68 | `72deea45a66efc0b15fb3a6a1abe99a6961bbaf83ba53d10ec2e67c3d8584d4d` |
| `yaqeen-qisas-yusuf-05.m4a` | 1,898,425 | 456.44 | `c334d3d6e2710c6d773d80c5b8057d6b5f6c6e9f8c82476bd5259d9648863634` |
| `yaqeen-qisas-yusuf-06.m4a` | 2,158,694 | 518.72 | `ddcf90ca8a4488a39ea9d702a47b6bd54895c17359e74a149fa395669099cad6` |
| `yaqeen-qisas-yusuf-07.m4a` | 2,073,353 | 498.32 | `80d1a747e76c9c862bbccf6f64b99db3f7d52e70bfe980d3c8d149198fab5707` |
| `yaqeen-qisas-yusuf-08.m4a` | 1,980,371 | 476.56 | `3daf223db0d7d79413fae5ff16e7f0c788c429f67d7d9e04d91d0100318df453` |
| `yaqeen-qisas-yusuf-09.m4a` | 2,211,271 | 531.88 | `b1530dd81834a01eec025b30bab94b5db0a6ddcc6bb066e7a9912f75f98c2111` |
| `yaqeen-qisas-yusuf-10.m4a` | 2,128,068 | 512.56 | `3ea57be37614d18076b0c263332914b1c5a6b3403b3ca1b12c76d810328eb7f6` |
| `yaqeen-qisas-yusuf-11.m4a` | 2,123,933 | 510.60 | `8a9d66007dfc05667f02d4ca4138f2903f2472e55e0f72939c03dc2dd08fd4be` |
| `yaqeen-qisas-yusuf-12.m4a` | 2,124,087 | 511.12 | `49b4a4f2a06250931a17ed8415497333340a826ff9003058f00860617bb11be8` |
| `yaqeen-qisas-yusuf-13.m4a` | 1,962,861 | 471.76 | `c9cbe4a71af3f9c00a5db68b5e136b1ddb0fad80b7c2068b0ef1ee655601681e` |
| `yaqeen-qisas-yusuf-14.m4a` | 1,274,955 | 306.36 | `1eae10cfa2d4f04742b20777f7f7769ac1d8affd448c52db9cc5ea74a3d2360e` |

Part 11 was re-narrated and replaced in place on 2026-12-22: the first clip had dropped the opening of source part 041 (the quoted verse «أبى في القدوم عليه أو يحكم الله لي»). The corrected clip was spliced onto the rest of the part, the old asset was deleted from the release, and the manifest bytes/sha256 were updated, so the release carries one copy only.
Split note: source file 049 opened on a bare quotation mark; it was split after the closing quote at character 58 and merged, so the verse survived.
Total: 14 assets, 6,737.12 s (1:52:17), 28,023,292 bytes.
| v13 | أيوب عليه السلام | 12 | `yaqeen-qisas-ayyub-01.m4a` … `-02.m4a` (2 parts) | 20:31 |

### v13 أيوب — the 2 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-ayyub-01.m4a` | 2,169,091 | 521.68 | `da24fa05a8afea407f6a977ec673ebd67065d6491a2044523f8aab7338c71ec4` |
| `yaqeen-qisas-ayyub-02.m4a` | 2,953,432 | 709.96 | `653cf7a353217165686b66ab20a98708317e54ed0c201d71dcfa113f23984004` |

Split note: source file 001 opened on the 16-character heading «أيوب عليه السلام»; the heading was joined to the first paragraph and narrated as one short opening segment (98 chars), so it survived.
Total: 2 assets, 1231.64 s (20:31), 5,122,523 bytes.
| v14 | ذو الكفل | 13 | `yaqeen-qisas-dhulkifl-01.m4a` (1 part) | 8:29 |

### v14 ذو الكفل — the 1 asset as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-dhulkifl-01.m4a` | 2,116,752 | 509.20 | `cc9083b7944c601a3096a50a367be0655b44557621448eb0f60b29574276c313` |

Split note: source file 001 opened on the 8-character heading «ذو الكفل»; joined to the first paragraph and narrated as one opening segment (77 chars).
Total: 1 asset, 509.20 s (8:29), 2,116,752 bytes.
| v15 | أمم أهلكوا بعامة: أصحاب الرس وقوم يس | 14 | `yaqeen-qisas-umam-01.m4a` … `-02.m4a` (2 parts) | 21:20 |

### v15 أمم أهلكوا بعامة — the 2 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-umam-01.m4a` | 2,090,904 | 502.92 | `ab1ce76c7199d9e518724790a82b47dfe9381f152229f1f455008d06a63d0dbf` |
| `yaqeen-qisas-umam-02.m4a` | 3,236,368 | 777.76 | `2a00ff37e0d58a6d06ff75b8b6c03c9a6ca4e8783b9e50836238a8444d1deebe` |

Split notes: 001 opened on two short heading lines («أمم أهلكوا بعامة: أصحاب الرس وقوم يس», «باب ذكر اسم من أهلكوا بعامة») joined to the first paragraph; 008 opened on a bare quotation mark and was split after the closing quote at character 45. Both openings verified present in the published audio.
Verification note: part 2's source clip 006 came back as "no speech detected" from the transcriber. A 165-second cut of that region was re-transcribed on its own and returned the full passage («لئن لم تنتهوا لنرجمنكم… وجاء من أقصى المدينة رجل يسعى…»), so the audio is intact; the failure was in transcription.
Total: 2 assets, 1280.68 s (21:20), 5,327,272 bytes.
| v16 | يونس عليه السلام | 15 | `yaqeen-qisas-yunus-01.m4a` … `-04.m4a` (4 parts) | 27:34 |

### v16 يونس — the 4 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-yunus-01.m4a` | 2,038,624 | 490.48 | `a73186328f47d396b93e68c0a5d8ff0d17f5efcf62d4ee82ba558bbcffc65bc4` |
| `yaqeen-qisas-yunus-02.m4a` | 2,018,036 | 484.84 | `3e400007ba71d889a3ce478462b183233fcf66473fdcb83efeae36273f31237f` |
| `yaqeen-qisas-yunus-03.m4a` | 2,030,948 | 487.80 | `fdf8a5ca4f728fad71eaecfb990b9d3133eef144131b569fc7dce41a532fc44c` |
| `yaqeen-qisas-yunus-04.m4a` | 799,399 | 191.52 | `fc5b2015a7aee60264b9c534e8f4d8cbed9c47045e47ce743a446a8f355e7443` |

Split notes: 001 opened on the 16-character heading «يونس عليه السلام» (joined to the first paragraph); 005 opened with the divider `* * *`, which was dropped and the narration started at character 7; 011 opened mid-dialogue with two short exchange lines, rendered together through character 95. All three openings verified present in the published audio.
Total: 4 assets, 1654.64 s (27:34), 6,887,007 bytes.
| v17 | موسى عليه السلام | 16 | `yaqeen-qisas-musa-01.m4a` … `-34.m4a` (34 parts) | 6:54:35 |
| v18 | يوشع عليه السلام | 17 | `yaqeen-qisas-yusha-01.m4a` … `-03.m4a` (3 parts) | 31:39 |
| v19 | الخضر وإلياس عليهما السلام | 18 | `yaqeen-qisas-khidr-01.m4a` … `-06.m4a` (6 parts) | 1:08:04 |
| v20 | حزقيل عليه السلام | 19 | `yaqeen-qisas-hizqil-01.m4a` (1 part) | 9:04 |
| v21 | شمويل عليه السلام | 21 | `yaqeen-qisas-shamwil-01.m4a` … `-02.m4a` (2 parts) | 20:27 |
| v22 | داود عليه السلام | 22 | `yaqeen-qisas-dawud-01.m4a` … `-04.m4a` (4 parts) | 39:40 |
| v23 | سليمان عليه السلام | 23 | `yaqeen-qisas-sulayman-01.m4a` … `-06.m4a` (6 parts) | 1:10:01 |
| v24 | بيت المقدس: خرابه وعمارته | 24 | `yaqeen-qisas-bayt-01.m4a` … `-04.m4a` (4 parts) | 41:57 |
| v25 | دانيال عليه السلام | 25 | `yaqeen-qisas-daniyal-01.m4a` (1 part) | 9:54 |
| v26 | العزير | 26 | `yaqeen-qisas-uzayr-01.m4a` … `-02.m4a` (2 parts) | 16:40 |

### v17 موسى — the 34 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-musa-01.m4a` | 3,097,302 | 744.44 | `8fcb82ba69435eefa8a8fed49fbdc5cf31f4a7311cb114c2175abdb5f7ca2a39` |
| `yaqeen-qisas-musa-02.m4a` | 3,043,892 | 731.52 | `4456cd2fa8cb5bdd6d821466d7af2cc7791d144ffbb331d392203ef7bdc6d3ee` |
| `yaqeen-qisas-musa-03.m4a` | 3,163,077 | 759.92 | `022082b30cd04cc93e071897bbc90b5c809a4ef90955eae30d8616c330fd3407` |
| `yaqeen-qisas-musa-04.m4a` | 3,059,653 | 734.64 | `59381a36eb841c2a90e9ca37d0d09fa0fd2befe72807e383f136d4b7ac5cd728` |
| `yaqeen-qisas-musa-05.m4a` | 3,272,492 | 786.16 | `15bae1ec502878908905f8eeea292b00b4fd48b9fbed48f5bb377679a1fa6c4a` |
| `yaqeen-qisas-musa-06.m4a` | 3,072,755 | 738.56 | `7bc0a727d43e6340378795d6dc160e8883cb025ab3948bafb03e545105104f72` |
| `yaqeen-qisas-musa-07.m4a` | 3,109,131 | 747.52 | `799f62a78263de944c96881c4fe780f1c4356408280146813460b75a521cfa13` |
| `yaqeen-qisas-musa-08.m4a` | 3,225,959 | 775.40 | `8e42b1a376ed4f6be7955e825e102380fd1ea0de4256c8fbcab88a0f00caa5e1` |
| `yaqeen-qisas-musa-09.m4a` | 2,974,042 | 715.16 | `6ad738267633c4426cacbf428e96c85962b1925118b73c4174065cf0a2235c8c` |
| `yaqeen-qisas-musa-10.m4a` | 3,117,572 | 749.52 | `45c653db6d6e599b70aeaa9fb2101499711f946c35ac787923371d8192d663de` |
| `yaqeen-qisas-musa-11.m4a` | 3,089,357 | 743.56 | `e5805c94b85b4baf57262c3c27804016fd1ccf55cd7f4a45bf0fcd61cfed5431` |
| `yaqeen-qisas-musa-12.m4a` | 3,142,099 | 756.08 | `51fb4d74083f2393b7c4e376ebcba0f671c25de9e14f93cbc8fe232b64b2df20` |
| `yaqeen-qisas-musa-13.m4a` | 2,983,767 | 717.12 | `cd9207bdfcd75ff071912b333d86001fdea0f788283e8b7ea8c2d8a375cd5e4a` |
| `yaqeen-qisas-musa-14.m4a` | 3,131,583 | 752.72 | `3ba28c0229ff2f142aeba98816ffe13733e9ce93600403c4c1df30e7448a856c` |
| `yaqeen-qisas-musa-15.m4a` | 2,740,640 | 658.24 | `8e2ddc0402e000b513d42d467e9492b1a7b4b7d0eee061e1be03d8343f707d7b` |
| `yaqeen-qisas-musa-16.m4a` | 3,006,346 | 722.60 | `6661c0dd2f20f70546e2b6580c4050c3a2d1267ec960c930d40304469032d1f6` |
| `yaqeen-qisas-musa-17.m4a` | 3,015,504 | 725.00 | `e31dd35e4d622939e984dec6bee1ebd17e112073401ad3f10ff60ce4f3a84a74` |
| `yaqeen-qisas-musa-18.m4a` | 2,934,629 | 705.60 | `4ebea2e4a1990f74512f79d2d23e5234a8b86940a8cc2ffdbf07fe9571c136f1` |
| `yaqeen-qisas-musa-19.m4a` | 2,980,804 | 717.00 | `51d6db8364ba2902d41c55fe2e6bd0e3c3240a781b41aa2be6207b9bda072086` |
| `yaqeen-qisas-musa-20.m4a` | 3,161,971 | 760.56 | `912e06a11a3e5a8df69d2130abb4009d7eaa1fbd590c3d5a0a7577bd6519ffe1` |
| `yaqeen-qisas-musa-21.m4a` | 3,139,488 | 753.60 | `834b5e34bfc137ce04fcb6d75ccdea9a9c3ae5b0ad031567b96a4dd449de9bd4` |
| `yaqeen-qisas-musa-22.m4a` | 3,270,092 | 785.80 | `3d7cd07be7389757891cb89463f93e95dc66cefd9eaec30de860b9375e320f8a` |
| `yaqeen-qisas-musa-23.m4a` | 3,466,186 | 834.08 | `9b3b35ddf579ca47817faffb547f17c3f6af6fa17e3b078c6bdb76c690817a54` |
| `yaqeen-qisas-musa-24.m4a` | 3,054,288 | 734.48 | `92f5211330b6513f5c111db7c498604a4ea13264858dd59d7662676055e8cdb7` |
| `yaqeen-qisas-musa-25.m4a` | 3,155,578 | 758.56 | `d25a2e3b722b209e48119f2b94483fb626d44b8c1ed4061fd52e522d978255bc` |
| `yaqeen-qisas-musa-26.m4a` | 3,027,381 | 728.72 | `42b9a58210e6b9ebcdb06d1ad5c720a4f79094f76b7e605d4839b8a0be469780` |
| `yaqeen-qisas-musa-27.m4a` | 3,106,054 | 746.76 | `38c1c485bd7850d28248e74b1317474658a6a86ab877439a5f962da59823853b` |
| `yaqeen-qisas-musa-28.m4a` | 3,234,857 | 777.64 | `61549d246aa419dae17eebdc6252c42ed08a1c0ccbf869bc2b827f528585c2e1` |
| `yaqeen-qisas-musa-29.m4a` | 3,121,123 | 750.16 | `7c68b881352d331af32baa491c2d1fea6aafe59ea950527a3c8b276bd565fb3b` |
| `yaqeen-qisas-musa-30.m4a` | 2,599,511 | 624.88 | `fa7977caeedc96eb5f4579ae01985f6ab2905c5dc5218616315a2b7f71f9ed76` |
| `yaqeen-qisas-musa-31.m4a` | 3,033,000 | 729.48 | `f0a10af7d74e46820f2ca0ae3254f5ab514b289aa2d6157561981c246c25e00c` |
| `yaqeen-qisas-musa-32.m4a` | 3,082,307 | 740.72 | `3796203d34983e059fe1a734e4142dca2f82b632a54ebd93dc816a3b2be0efac` |
| `yaqeen-qisas-musa-33.m4a` | 3,065,248 | 736.72 | `7f03835c321a572cbdd8e47ef7bd5b3bf1b037c7f3456e6670707dc88b216a77` |
| `yaqeen-qisas-musa-34.m4a` | 1,799,141 | 432.32 | `7324066cb9900fb7beaf6323140f8cbc3be19cd6f30b1f71182e7721ba4d686b` |

Split notes: 001 opened on the 16-character heading «موسى عليه السلام» (joined to the first paragraph); 002, 011, 012, 015, 032, 051, 058, 066, 067, 073, 079, 120 and 150 opened on quotation marks, of which 002/011/012/015/032/051/058/066/073/079/120 were split at the closing quote and 067/150 were rendered whole with the opening forced (their quotes close inside the file without a usable boundary). Files opening with the `* * *` divider (031, 147, 165, 166, 171, 178, 180) had the divider dropped and the narration started at the text.
Re-narrations during the chapter: 127's first render dropped its opening «إِنَّا هُدْنَا إِلَيْكَ، قَالَ» and was re-rendered; 158's first render mispronounced its opening «فَلَمَّا» and was re-rendered. Both corrected versions are what the release carries.
Total: 34 assets, 24875.24 s (6:54:35), 103,476,829 bytes.

### v18 يوشع — the 3 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-yusha-01.m4a` | 2,873,619 | 690.48 | `1000dcfe4462a1238303f0915e9863a245d333960caf27c5761184fbfa2e7529` |
| `yaqeen-qisas-yusha-02.m4a` | 2,833,293 | 681.28 | `fc67c0d749f36e8a2b60c92841f9c16015365ec1cbb40d0a6a71a3461adb79cf` |
| `yaqeen-qisas-yusha-03.m4a` | 2,196,793 | 527.36 | `3a3d63456426bf31d4c4f40f5d162bf1e2a6563b538931883f48b14f1c86f4a1` |

Split notes: 001 opened on the chapter heading «يوشع عليه السلام» joined to the first paragraph with a comma (1,741 characters rendered against the file's 1,748 — the newline after the heading, not text removed). No other clip in the chapter contains a quotation mark, so every clip after 001 rendered whole; no `* * *` dividers occur in this chapter.
Re-narrations during the chapter: 008's first render dropped its opening word «يَلْهَثْ» (a one-word fragment at the top of the file) and was re-rendered with the word forced and a pause after it, so the edition's verse-then-gloss repetition «…يلهث أو تتركه يلهث / يلهث: ذلك مثل القوم…» is intact. 013's first line opens on the edition's bracketed «[قَالَ :]» and the opening was forced.
Segmentation note: clip 015 ended with a trailing page running head «يوشع عليه السلام» left over from the source's page break at the end of part 6. Read at the tail of a clip that merges straight into 016 it landed as a dangling phrase, so that head line was removed from 015 before narration (1,601 → 1,583 characters); it is a page head, not book text, and the same words are spoken at the chapter opening. Mid-clip running heads (003, 006, 010, 013) were read in place, as in earlier chapters.
Total: 3 assets, 1899.12 s (31:39), 7,903,705 bytes.

### v19 الخضر وإلياس — the 6 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-khidr-01.m4a` | 2,904,195 | 697.84 | `b0c25c1ec263fabbf2e34ca55156f8f362ebc86132fca8316b603bf12964dfd6` |
| `yaqeen-qisas-khidr-02.m4a` | 2,920,369 | 701.88 | `f981d576045e72085466be3a51efc263df86f36edf40035f995c00b89449deaa` |
| `yaqeen-qisas-khidr-03.m4a` | 2,812,524 | 675.72 | `57b9acc8f7ea9043109e70c2bc43369246f3d8a4b5c9cbe2314a4302d5263d68` |
| `yaqeen-qisas-khidr-04.m4a` | 2,745,223 | 660.12 | `04bde99af4eb38686ebbfa9433188454aa158af3ed86b8769aa65346678371f7` |
| `yaqeen-qisas-khidr-05.m4a` | 2,777,231 | 668.28 | `f4b5d02baf45301c9edb60fd8a880b9816bc0de6b515cca77b3f0fad88ffe829` |
| `yaqeen-qisas-khidr-06.m4a` | 2,835,162 | 681.04 | `cb2a8630061a65b304734bf674a8816773e94b73652bb802c76ad196377f0464` |

Split notes: no clip in this chapter opens on a quotation mark and every clip carries balanced « », so all 37 clips rendered whole and no split or forced opening was needed. 001 opens on the section head «ذكر قصتي الخضر وإلياس عليهما السلام» rather than on the page running head «الخضر وإلياس عليهما السلام»: the two lines name the same pair, and joining them would announce the chapter twice in four seconds. The running head is stripped from every part, as usual. 036 starts mid-verse because the Qur'anic quotation opened at the end of 035 («حم تنزيل الكتاب من الله العزيز») and continues into it; 036 also carries the source's straight ASCII quote marks, one of which the edition leaves unclosed.
Re-narrations during the chapter: 034's first render said «ولعجب أن الحاكم» instead of the source's «والعجب أن الحاكم» and was re-rendered with the opening forced. 036's first render failed because the speech generator hit its per-minute clip limit for the account; it was re-run singly and the re-run is what the release carries. 010 carries the edition's own spelling «الْخُضَرُ» in «فقال الْخُضَرُ: يا طالب العلم» where the chapter otherwise writes «الْخَضِرُ»; that inconsistency is the printed edition's and was left as printed.
Total: 6 assets, 4084.88 s (1:08:04), 16,994,704 bytes.

### v20 حزقيل — the 1 asset as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-hizqil-01.m4a` | 2,265,676 | 544.64 | `dcd5ff36c4e86ffd860fa1d079635badaeb20cedc0c25c4d5f32c1ab80d5d9e4` |

Split note: 002 opened on a straight quotation mark and was rendered in two pieces, the verse to its closing quote at character 88 of the file and the commentary after it. The other four clips rendered whole. This chapter quotes with straight ASCII marks throughout and carries no « » at all.
Segmentation note: the clip I cut for 001 started at the section head «باب ذكر جماعة من أنبياء بني إسرائيل بعد موسى» because my running-head strip also removed the prophet's name line above it. The narrator prepended the head and forced it, so the clip opens «حزقيل عليه السلام، باب ذكر جماعة…» and the chapter announces its prophet.
Source note: the chapter's last words are the fragment «وهذه:» with which the source part ends; nothing follows it in the book, since اليسع opens on its own heading. It is left as printed rather than trimmed, and it is the only place where a chapter ends mid-phrase.
Total: 1 asset, 544.64 s (9:04), 2,265,676 bytes.

### v21 شمويل — the 2 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-shamwil-01.m4a` | 2,994,866 | 720.96 | `49d2eded193ce184baeaf595307b00418ea5d51dd19f0cfd89b300f610dfe76c` |
| `yaqeen-qisas-shamwil-02.m4a` | 2,104,729 | 506.28 | `119afcbfa40f2d12f7f787e9067e08fc0326ed03f34069c54873618680130014` |

Split note: 004 opened on a straight quotation mark and was rendered in two pieces, the verse to its closing quote at character 80 of the file and the commentary after it. No other clip began on a quotation mark. This chapter quotes with straight ASCII marks throughout, and several clips inherit an open mark from the clip before (005 from 004, 008 from 007); those read straight through with nothing inserted.
Name note: the source prints «شمويل», and the render pronounces it «شموئيل» with a hamza, a recognised spelling of the same name. Left as rendered rather than forced to the printed form.
Total: 2 assets, 1227.24 s (20:27), 5,099,595 bytes.

### v22 داود — the 4 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-dawud-01.m4a` | 2,923,821 | 702.80 | `a7c18f9df072b68fa158dbe2e28ce299337f23252d91f76a12002b38ea4922bd` |
| `yaqeen-qisas-dawud-02.m4a` | 2,835,788 | 681.24 | `34889d07d45798816fa378335eca6d1ab3852f87c02717ca05a062229e9c563e` |
| `yaqeen-qisas-dawud-03.m4a` | 2,922,103 | 701.96 | `74172ee70637fb2ad17da35ca633b9e1f193db89829556dcb51629a3d9db9adb` |
| `yaqeen-qisas-dawud-04.m4a` | 1,225,420 | 294.32 | `0c6a5d31d698139dee0ab0b51f9a885ebe3903ff54b1465921554e9e2f010824` |

Split notes: none. No clip in the chapter opens on a quotation mark, so nothing needed a boundary call; several clips begin inside a quotation inherited from the clip before (009, 013, 016) and close it a few words in.
Dividers: the chapter carries exactly two `* * *` lines, one in source part 1 and one in part 2, landing in clips 002 and 006. Both were stripped before rendering and the narration runs continuously across them. No other clip in the chapter has one.
Total: 4 assets, 2380.32 s (39:40), 9,907,132 bytes.

### v23 سليمان — the 6 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-sulayman-01.m4a` | 2,529,836 | 607.84 | `305e493523c15275d04096c76485525532b7720f804c526ca68aee8b9b74e76b` |
| `yaqeen-qisas-sulayman-02.m4a` | 3,016,596 | 724.40 | `634019b9804a3842fc8dec4f39e57e6aa0ab2154e68105356d59cb373d5d7a60` |
| `yaqeen-qisas-sulayman-03.m4a` | 3,106,249 | 746.84 | `603320285d904a513d8f65deb2383d4dceb4486b710ed40d4e727dd765cc91bf` |
| `yaqeen-qisas-sulayman-04.m4a` | 2,845,291 | 683.88 | `d3cdd485b902f9d39b7169be59f13aaf43bedcd85bbf182b110992d4ee34de0a` |
| `yaqeen-qisas-sulayman-05.m4a` | 2,922,389 | 703.36 | `a20801a7e302ef480c01368a513a84bac643b96ae0e1743480901dddc5442968` |
| `yaqeen-qisas-sulayman-06.m4a` | 3,063,632 | 735.48 | `3eaff0fc130a9734e15462dd745c4d6a31c7fd243729884897f895af87045cef` |

Split notes: none. No clip in the chapter opens on a quotation mark. Several begin mid-verse or mid-sentence and had their openings forced (002, 008, 009, 013, 014, 016, 017, 022, 024, 025, 031, 032, 035); each continues the clip before it.
Dividers: the chapter carries three `* * *` lines, in clips 007 (char 48), 017 (810) and 020 (1322). Each was stripped before rendering. 007 is the awkward one: it opens on a four-word fragment that closes a sentence begun in 006 («قال: فصب الله عليهم المطر»), so the fragment is kept and the divider removed; 017 and 020 sit between complete sentences and join cleanly.
Total: 6 assets, 4201.80 s (1:10:01), 17,483,993 bytes.

### v24 بيت المقدس — the 4 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-bayt-01.m4a` | 2,828,801 | 679.44 | `9a67eeed8b6f0b6803f908ef03923a7384673d7e0c0a9f8419ca3287e530605b` |
| `yaqeen-qisas-bayt-02.m4a` | 2,768,644 | 665.48 | `0b5eb09c4b5dda39ef6ad7593f84dd2ae4084ddaf9c85ce137c627cf8b775749` |
| `yaqeen-qisas-bayt-03.m4a` | 2,701,076 | 649.32 | `92511a2ec1ebaa3e0b52661d1b7db2a3d0d91a220f293fa530e67e12cf5e2f5a` |
| `yaqeen-qisas-bayt-04.m4a` | 2,176,691 | 523.00 | `c16dfe280c78f4c662e1df0c25ea9de769ce2f359b455096d109ab8e6fe26a22` |

Split notes: none. No clip in the chapter opens on a quotation mark, and the chapter has no `* * *` dividers anywhere. Several clips begin mid-sentence and had their openings forced (002, 007, 013, 019, 022).
Chapter opening: 001 joins the page running head «بيت المقدس: خرابه وعمارته» to the section head «باب ذكر جماعة من أنبياء بني إسرائيل عليهم السلام» with a comma, as in حزقيل.
Total: 4 assets, 2517.24 s (41:57), 10,475,212 bytes.

### v25 دانيال — the 1 asset as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-daniyal-01.m4a` | 2,471,776 | 594.12 | `1f8a940f0209988febb6927ebf7e484b3cd317fa44db8e011329094f0e5c7144` |

Split notes: none. No clip opens on a quotation mark and the chapter has no `* * *` dividers. 001 opens on the chapter heading «دانيال عليه السلام» followed by its section head «ذكر شيء من خبر دانيال عليه السلام», and its opening was forced because the heading sits bare above the isnad.
Text length: the six clips hold 7,884 characters of text (7,890 counting each file's trailing line break), which is the sum of the per-clip figures used at render time.
Total: 1 asset, 594.12 s (9:54), 2,471,776 bytes.

### v26 العزير — the 2 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-uzayr-01.m4a` | 3,067,295 | 737.36 | `960e33dc1450950e5475199497c11ce6658a66ab6f7a02e41e6164f53650dfbb` |
| `yaqeen-qisas-uzayr-02.m4a` | 1,096,232 | 263.08 | `616dde7baf0f2472d1e073db9211b5880c26863c2c6d00370d15240a7100e288` |

Split notes: none. No clip opens on a quotation mark and the chapter has no `* * *` dividers.
Poem punctuation: two clips carry poems whose half-verses are separated by bare `*` characters inside the lines — 006 (six of them, the أبو حاتم poem) and 008 (two, «قد يصبر الحر على السيف * ويأنف الصبر على الحيف»). Each `*` was replaced by a comma for the render only, so the hemistich break lands as a pause and no star is spoken. The words are untouched and the clip files still carry the asterisks; character counts are unchanged.
Text length: the nine clips hold 13,168 characters of text (13,177 counting each file's trailing line break).
Total: 2 assets, 1000.44 s (16:40), 4,163,527 bytes.

### v27 زكريا عليه السلام — the 4 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-zakariya-01.m4a` | 2,752,202 | 662.00 | `8f762025a21ebc85d701c7194e75057e0cda43aabab57b236e7c6469a4d7e691` |
| `yaqeen-qisas-zakariya-02.m4a` | 2,903,345 | 696.80 | `ab8009ec28d2cfa67ced83c7654db9a42637887d2aeb38d3ef8686c1cf34b319` |
| `yaqeen-qisas-zakariya-03.m4a` | 2,877,354 | 691.16 | `306be8e2b07b0a7dc23c53a78123acec948601024a228ab7ba6e737f98968ba0` |
| `yaqeen-qisas-zakariya-04.m4a` | 2,380,338 | 572.20 | `010018370e245417f4d3a23ce83f61ddc2257253106114854adbf730e7ca4f8c` |

Split notes: none. No clip in the chapter opens on a quotation mark. Five clips begin exactly where the clip before them stopped mid-sentence (003, 004, 005, 006 and 020), so their openings were forced to carry the continuation; the other clips open on a sentence boundary. 001 joins the page running head «زكريا عليه السلام» to the chapter's first line, and 003 needed its smoothed opening re-rendered because the forced head ran into the sentence.
Dividers: the chapter carries two `* * *` lines, in clips 009 (char 0) and 014 (char 555). Each was stripped before rendering. 009 opens the clip on the divider, so the clip begins on the sentence after it; 014 has the divider between two complete sentences.
Running heads: two page running heads sat at clip boundaries, one at the tail of 003 and one at the head of 014. Both were dropped, as a page header is not narration.
Poem punctuation: two clips carry poems whose half-verses are separated by bare `*` characters inside the lines (003 and 010). Each `*` was replaced by a comma for the render only, so the hemistich break lands as a pause and no star is spoken. 021 carries a single lone `*` standing between two prose paragraphs; it is a paragraph separator rather than a hemistich break, and it became a full stop for the render only. The words are untouched and the clip files still carry the asterisks; character counts are unchanged.
Brackets: clip 022 opens a long bracketed editorial insertion from the source (the ابن عساكر passage on دمشق) whose closing bracket sits at the chapter's last line, so the pair spans 022 into 023. It was read straight through and no bracket was spoken.
Text length: the 23 clips hold 34,374 characters of text (34,397 counting each file's trailing line break).
Total: 4 assets, 2622.16 s (43:42), 10,913,239 bytes.

### v28 عيسى بن مريم عليه السلام — the 23 assets as published

| File | Bytes | Seconds | sha256 |
| --- | --- | --- | --- |
| `yaqeen-qisas-isa-01.m4a` | 2,407,304 | 578.52 | `1112770f260e85a4f5836c56253b5421de5b94e9684d4619ab53f03b0812b16d` |
| `yaqeen-qisas-isa-02.m4a` | 2,456,052 | 589.68 | `be9f30a2219b910fcb0ba13cca685b9a048b2d1c255e95695f22b9a0f688b6dc` |
| `yaqeen-qisas-isa-03.m4a` | 2,456,519 | 589.24 | `8f0a9c531837c96367232ef58efc3aeea8b846a847ca907d37729e97fe13d50b` |
| `yaqeen-qisas-isa-04.m4a` | 2,590,112 | 623.20 | `8baea63b5903e06e979147d08de9a5c5a09db86803c70db521b0688984a68077` |
| `yaqeen-qisas-isa-05.m4a` | 2,265,047 | 543.56 | `7f018f7ff21ee0cd8838695da5ca247cae600b09041cf83b72e2a0f65dcd6e27` |
| `yaqeen-qisas-isa-06.m4a` | 2,384,705 | 573.80 | `ee312734466ade91018a5620dc4e37983e4b24f68fc4163864c38602e46ef178` |
| `yaqeen-qisas-isa-07.m4a` | 2,288,550 | 549.88 | `695ee15f3b86402bc86e41a547b7f79d16c8fda99311e2751d1727e702d4a179` |
| `yaqeen-qisas-isa-08.m4a` | 2,604,835 | 625.96 | `31100f721ee82fd25596ad5b582e18fe3458cf45003fed4e0fb6854125be9172` |
| `yaqeen-qisas-isa-09.m4a` | 2,929,770 | 704.16 | `04174f848b0659c3ec979a66a12ed3c7ef20d9cd854b899351725ab952e9967f` |
| `yaqeen-qisas-isa-10.m4a` | 2,936,097 | 706.04 | `84207badddedcb8caebbabcf42240c4b3090212e7c9453fbc0901ef6f73e4307` |
| `yaqeen-qisas-isa-11.m4a` | 2,753,760 | 662.48 | `fc188a0ca3daea4a45dc7e2148f1a9931c30fa967a3a33f58bb318026c7fccb9` |
| `yaqeen-qisas-isa-12.m4a` | 2,861,144 | 687.80 | `a78657ecefa93b40b2b5c13e42ae15f1d607909dd8f8f77fe7f636d3872f6cba` |
| `yaqeen-qisas-isa-13.m4a` | 2,823,520 | 679.44 | `cb7b9b69c44629b378c38ab453bf4a0a78ce531ca729e4c5b3f3687af42f15b1` |
| `yaqeen-qisas-isa-14.m4a` | 2,462,433 | 591.84 | `1e8eef30a085925bd1d40566cf4e1ca16a87aaefc1c90ab16435d11ff33e02e7` |
| `yaqeen-qisas-isa-15.m4a` | 2,732,353 | 656.48 | `c4c62d081becdd9eb189bf8ef62aa557e8e80534d4359ac56cff4c3e39dc358c` |
| `yaqeen-qisas-isa-16.m4a` | 2,416,599 | 580.44 | `03c8420dd46001b6e85ab9175be3f5670a7775299ac574fa9d7250cebc3caf95` |
| `yaqeen-qisas-isa-17.m4a` | 2,542,990 | 612.08 | `ce40075ef5286932f0ca7c6ede01eba0f4ae59cff73b7ed6afae1904d02e7f51` |
| `yaqeen-qisas-isa-18.m4a` | 2,383,074 | 573.00 | `71193dc60b68e0734d6fb2ffbec08d1cee92bb2c7c5ab4217eb28b634c6ea81a` |
| `yaqeen-qisas-isa-19.m4a` | 2,521,743 | 606.48 | `0af97d272f418e66540ab65130485f5732e88974d88068484877428a9b1f1376` |
| `yaqeen-qisas-isa-20.m4a` | 2,466,612 | 593.08 | `95a62e809ac3f277b4cbc4a3af6d0718c755fa2933f32fbbcb72431aeb4963e9` |
| `yaqeen-qisas-isa-21.m4a` | 2,651,699 | 637.36 | `03c820980d342dc5e9478a955b8c45665619d724dd101e6631237e7f438d84ba` |
| `yaqeen-qisas-isa-22.m4a` | 2,277,850 | 547.12 | `53ae61be2034819fc00d1f67fd972b4d96dacca6e288676964c8363de9486906` |
| `yaqeen-qisas-isa-23.m4a` | 1,558,298 | 373.32 | `cb5980bc19b070b6b1db478d796d374dd0c290fd4b30f9acf64884337ff22121` |

Split notes: none; the chapter is 123 clips grouped into 23 parts. No clip opens on a quotation mark. Many clips begin mid-sentence and had their openings forced; the ones that split a phrase, a verse or an isnad across a cut are 003-006, 020, 028, 029, 035, 042, 043, 052, 055-057, 061, 062, 072, 077, 081, 088, 089, 097, 100, 107, 112, 116, 117. 001 joins the page running head «عيسى بن مريم عليه السلام» to the chapter's first line; 085 and 122 open on bare section heads («فصل» and «بيان بناء بيت لحم والقمامة») and had those heads forced so they read as headings.
Dividers: the chapter carries two `* * *` lines, in clips 008 (char 406) and 077 (char 163). Both stripped. 008 sits between the close of the زكريا aside and a fresh verse quote; 077 sits between the close of the إعجاز argument and «والمقصود أن عيسى…».
Running head: the page head «عيسى بن مريم عليه السلام» appears 39 times in the source, once per page, and every occurrence is stripped.
Bare `*` inside lines: eight clips, two different treatments, words untouched and character counts unchanged. Verse separators inside quoted Qur'an became full stops — 036 (five), 039 (four), 040 (six), 041 (two), 113 (one). Hemistich breaks inside poems became commas — 089 (one), 090 (two), 106 (one).
Brackets: the source's editorial insertions (e.g. 019's «[وَرَاسَلَتْهُ]», 022's long ابن عساكر passage whose bracket closes at 023's last line, 085's and 123's bracketed words) were read straight through; no bracket is spoken.
Corrections: one, recorded as CORRECTIONS.md entry 2. The last page of the source repeats two paragraphs of the creed's close (356 characters); the second copy, which falls after «آمين», was removed, so clip 123 carries the creed's introduction, the creed, and the book's closing line once. Clips 001-122 are unchanged by it.
Known render variances, recorded and not re-rendered: 028 «مخصرة» read «مختصرة»; 035's opening lost the connector «أن»; 056 «يبيد» read «يبدي»; 097 «موتِه» transcribed «موتي»; 120 «ضِينَا» read «دينا»; 123 «لابث» transcribed «لابسًا». Part 23 also runs at 14.8-16.4 chars/sec against 12.4-14.1 on part 22, same voice and delivery.
Text length: the 123 clips hold 181,473 characters of text (181,596 counting each file's trailing line break).
Total: 23 assets, 13884.96 s (3:51:25), 57,771,066 bytes.
