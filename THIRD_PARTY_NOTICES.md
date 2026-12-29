# Third-party notices

Licenses were checked on 2026-10-31 against each source's own statement. The texts are downloaded by `tools/fetch_data.py` from
their original places and converted by `tools/build_data.py`; the downloaded and converted files (`data/raw/`, `public/data/`) are
**generated and not committed to this repository**. The app ships the converted data inside the installable app.

## Bible texts (English and Spanish)

Source: **scrollmapper/bible_databases** (https://github.com/scrollmapper/bible_databases, MIT License), which converts SWORD
Project modules (https://crosswire.org/sword/). Each translation's license is the one its folder in `sources/` states.

| ID | Translation | License stated by the source | Used |
|---|---|---|---|
| KJV | King James Version (1769) | "GPL" is the label of the SWORD module with Strong's tags; the KJV text itself is in the public domain (United States). Only the plain text is used, none of the module's markup. | yes |
| ASV | American Standard Version (1901) | Public Domain | yes |
| NHEB | New Heart English Bible | Public Domain | yes |
| YLT | Young's Literal Translation (1898) | Public Domain | yes |
| Darby | Darby Bible (1889) | Public Domain | yes |
| BBE | Bible in Basic English (1949/1964) | Public Domain | yes |
| Geneva1599 | Geneva Bible (1599) | Public Domain | yes |
| SpaRV | Reina-Valera (1909) | Public Domain | yes, spelling modernized (below) |
| SpaRV1865 | Reina-Valera (1865), spelling arranged | Public Domain | yes |

Not used because the license is not clear for redistribution: AKJV ("Copyrighted; free non-commercial distribution"), and every
modern copyrighted translation (NIV, ESV, NASB, Reina-Valera 1960, ...). The source `SpaRVG` has no text and is not used.

**Spanish spelling.** The 1909 text is converted to modern spelling by `tools/spanish_text.py` and
`data/spanish_fixes.json`, both copied from the author's own church-translator project (see that project's README, "Spanish Bible
spelling"). The fixes list was made partly from the Reina-Valera 1865 edition above.

**Red letters.** `data/red_letter.json` (which verses are mostly the words of Jesus) is verse numbers only, derived from the
public-domain World English Bible by the church-translator project.

## Greek New Testament and lexicon

Source: **STEPBible-Data** by Tyndale House, Cambridge (https://github.com/STEPBible/STEPBible-Data),
licensed **Creative Commons Attribution 4.0 International (CC BY 4.0)**. "Data created by www.STEPBible.org based on work at
Tyndale House Cambridge (CC BY 4.0)".

- **TAGNT** (Translators Amalgamated Greek NT): every Greek word with transliteration, English gloss, Strong's number and
  morphology. The English glosses are based on the Berean Study Bible and adapted by STEPBible. The text follows Nestle-Aland and
  the Textus Receptus (Scrivener 1894); the app shows the critical text by default.
- **TBESG** (Translators Brief lexicon of Extended Strongs for Greek): Strong's numbers with lemma, gloss and definitions. The
  definitions come from **Abbott-Smith's *Manual Greek Lexicon of the New Testament*** (public domain), with gaps filled from
  Middle Liddell (public domain) or by STEPBible scholars.

Changes made by this project (CC BY 4.0 asks for a note of changes): the files were reformatted into compact JSON; words that only a
minor edition has were left out; zero-padding of Strong's numbers was removed (`G0976` is written `G976`); HTML markup in
definitions was reduced to plain text; text was normalized to Unicode NFC. No wording was edited.
STEPBible asks that others "refer to github.com/STEPBible as the source"; the build script therefore downloads from there and the
converted data is not committed.

## Maps

- **Places** (names, positions, how sure the position is, verses): **OpenBible.info Bible Geocoding Data**
  (https://github.com/openbibleinfo/Bible-Geocoding-Data), **CC BY 4.0**. Changes made: only one position is kept for each place,
  the numbers that tell same-named places apart were removed, places without a usable position or with a position taken from
  OpenStreetMap were left out, and the data was compacted.
- **Coastlines, lakes and rivers**, and today's borders, country names and cities: **Natural Earth** 1:10m and 1:50m (https://www.naturalearthdata.com/), public domain. Clipped to the Bible
  lands and simplified.

## Natural voices (downloaded on request, not bundled)

The **Get a natural voice** button downloads these at the user's request and stores them on the device; none is part of the app files or this repository.
- **@mintplex-labs/piper-tts-web** (MIT): the browser wrapper around Piper, bundled as app code.
- **Piper** (https://github.com/rhasspy/piper) and the **piper_phonemize** WebAssembly build `@diffusionstudio/piper-wasm` (jsdelivr CDN). It contains **espeak-ng, which is GPL-3.0**. **Since v0.16.0 the Android APK and the Windows installer contain it** (`piper/engine/piper_phonemize.wasm` and `.data`, unmodified, plus onnxruntime-web, MIT), so that the built-in natural voice works offline from the first tap; the browser app still loads it from the CDN. Distributing it brings the GPL-3.0 conditions for that component: the license text is in `licenses/GPL-3.0.txt` and inside every build (`piper/LICENSE-GPL-3.0.txt`); the complete corresponding source of the unmodified build is available from https://github.com/diffusionstudio/piper-wasm (the 1.0.0 build) and https://github.com/espeak-ng/espeak-ng, and on request from the app's publisher. The rest of the app talks to the engine only through its published interface, as a separate program in the same page. **Before publishing a build to the public, the app's own license has to be chosen with this in mind** (this repository is private and the builds are shared only with invited people).
- **onnxruntime-web** (MIT, Microsoft): runs the voice model; loaded from jsdelivr with the voice.
- **Voice models** from https://huggingface.co/rhasspy/piper-voices (via diffusionstudio/piper-voices). Licenses are as stated on each voice's MODEL_CARD, checked 2026-11-01: `en_US-ljspeech-medium` and `-high` (LJ Speech, public domain), `en_US-kristin-medium`, `en_US-john-medium`, `en_US-norman-medium`, `en_US-bryce-medium`, `en_GB-cori-medium` (public domain), `en_US-joe-medium` (CC0), `en_GB-alba-medium` (**CC BY 4.0**, credit: the Alba voice dataset authors), `es_ES-davefx-medium` (CC0), `es_MX-ald-medium` (Unlicense), `es_MX-claude-high` (Apache-2.0). Voices with non-commercial, share-alike or unclear terms are deliberately not offered (for example hfc_female/hfc_male and ryan: CC BY-NC-SA; northern_english_male: CC BY-SA; lessac: Blizzard 2013 license; amy, kusal, alan and jenny_dioco: licence given only as a link; the Greek voice: dataset licence not stated).

## Software libraries

Direct dependencies (see `package.json`): React and React DOM (MIT), Vite and @vitejs/plugin-react (MIT), vite-plugin-pwa (MIT) with Workbox (MIT), TypeScript (Apache-2.0), Capacitor core, CLI and Android (MIT), Vitest (MIT), jsdom (MIT), @types packages (MIT). Their own dependencies carry MIT, ISC, BSD or Apache-2.0 licenses; no copyleft library is bundled in the app. The app icon (`tools/make_icons.py`, `public/icon.svg`) is drawn by this project.

## Related passages (cross-references)
- OpenBible.info cross-references, https://www.openbible.info/labs/cross-references/ , license CC BY 4.0 (credit: OpenBible.info). Built from the public-domain Treasury of Scripture Knowledge plus user votes. Downloaded by `tools/fetch_data.py`; only the 10 best-voted links per verse are kept (`public/data/xref.json`, generated, not committed).

## Bible dictionary (Easton's)
- **Easton's Bible Dictionary** (M. G. Easton, 1897), about 3,960 entries on the people, places, customs and teachings of the Bible. Public domain (published before 1923; the Christian Classics Ethereal Library labels it "Public Domain -- Copy Freely", https://ccel.org/ccel/easton/ebd). Obtained as one JSON object per entry from the Hugging Face dataset `JWBickel/BibleDictionaries` ("Easton's Bible Dictionary.jsonl", checked 2026-11-12; that dataset states no license of its own, and the underlying 1897 text is public domain). Downloaded by `tools/fetch_data.py`, converted by `tools/build_data.py` to `public/data/easton.json` (entries with the same name merged, text unchanged), which is generated and not committed but is included in the app and the APK so the dictionary works offline. The illustrations of the printed dictionary are not included.

## Online services used only when the reader taps them
- **dictionaryapi.dev** (free Dictionary API, entries from Wiktionary, CC BY-SA 3.0) for the English word-menu definitions, and **English Wiktionary** (en.wiktionary.org REST API, CC BY-SA 3.0) for Spanish words: the selected word is sent only when Definition is tapped, and the panel says where the answer comes from. **DuckDuckGo** for "Search online" opens in the system browser with the selected words. Nothing is sent in the background.

## Android plugins added in 0.13.0
- `@capacitor/filesystem` and `@capacitor/app` (MIT), `@capacitor-community/keep-awake` 5.0.1 (MIT): backup files in Documents, the back button, keeping the screen on.

## Hebrew Old Testament (v0.15.0)
- **STEPBible TAHOT** (Translators Amalgamated Hebrew OT) and **TBESH** (Translators Brief lexicon of Extended Strongs for Hebrew), Tyndale House Cambridge, STEPBible.org, **CC BY 4.0**. The Hebrew text derives from the Westminster Leningrad Codex (OpenScriptures, public domain), the morphology from ETCBC, the lexicon from Brown-Driver-Briggs and Strong's via OpenScriptures. Shipped as `public/data/hebrew/*.json`, `hebrew-index.json`, `hebrew-lexicon.json` (built by `tools/build_hebrew.py`, not committed).

## Septuagint (v0.18.0)
- **Greek Septuagint, Brenton's edition** (eBible.org, id `grcbrent`, "Public Domain") and **Brenton's English Septuagint translation, LXX2012** (eBible.org, id `eng-lxx2012`; Sir Lancelot C. L. Brenton, 1851, public domain; the 2012 language updates by Michael Paul Johnson are dedicated to the public domain). Old Testament books only, fitted to the app's chapters and verses by `tools/build_lxx.py`; shipped as `public/data/bibles/LXXgr.json` and `LXX.json` (not committed). Licences read on 2026-12-13 from each zip's `copr.htm`.
