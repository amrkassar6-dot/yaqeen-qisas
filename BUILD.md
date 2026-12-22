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
