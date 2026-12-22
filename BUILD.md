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
