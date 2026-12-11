# SUNO guide — style prompts, tags, genres

## 1. Style prompt formula
`[genre + regional sub-genre], [2–4 signature instruments], [vocal type + language/dialect], [mood], [tempo BPM], [production/ad cues]`

- Always name the language and dialect in the style: "Egyptian Arabic vocals", "Kuwaiti Khaleeji Arabic vocals", "British English, London accent vocals".
- No artist, band or song names — describe the sound instead.
- Give two versions: **Compact** (≤ 200 characters, works on every SUNO version) and **Extended** (≤ 1000 characters, for newer versions).
- Add an **Exclude styles** line for what to avoid (e.g. "slow ballad, sad, heavy metal, long instrumental intro").
- Add "catchy jingle, short commercial song" for 15–60s ads.

## 2. Lyrics box rules
- Section tags in square brackets on their own line: `[Intro]` `[Verse]` `[Pre-Chorus]` `[Chorus]` `[Hook]` `[Bridge]` `[Drop]` `[Instrumental Break]` `[Outro]` `[End]`.
- Performance hints inside tags: `[Chorus: Group Vocals]`, `[Intro: Mawwal, free rhythm]`, `[Verse: Female Vocal]`, `[Call and Response]`, `[Spoken: CTA]`, `[Fade Out]`.
- Backing vocals / ad-libs in parentheses: `(يَلَّا يَلَّا)`, `(oh-oh)`.
- Put `[End]` right after the last tag line so the song stops instead of continuing; for 15–30s ads also start with `[Short Instrumental Intro]` or straight into `[Hook]`. SUNO usually still renders a longer track — tell the user to crop it in SUNO's editor or their audio editor.
- Keep the lyrics box under ~3000 characters; tags count.
- Write the brand name exactly as it must be sung (phonetic), never only its Latin logo spelling inside Arabic lyrics.

## 3. Genre table (recommend from brand + accent)

| Region / accent | Genre | Compact style example | Good for |
|---|---|---|---|
| Egypt – Cairo | Mahraganat | `Egyptian mahraganat, electro shaabi, heavy kick, synth lead, autotune male vocals, Egyptian Arabic, energetic, 128 BPM, catchy jingle` | delivery, apps, youth, telecom |
| Egypt – Cairo | Egyptian pop | `Egyptian Arabic pop, darbuka, oud, bright synths, handclaps, warm male vocals, Egyptian Arabic, happy, 110 BPM, commercial jingle` | family, FMCG, retail |
| Egypt – Cairo/Fallahi | Shaabi | `Egyptian shaabi, accordion, mizmar, tabla baladi, group chorus, Egyptian Arabic, festive, 105 BPM` | food, local stores, offers |
| Egypt – Sa'idi | Sa'idi folk | `Upper Egyptian saidi music, mizmar baladi, rababa, tahtib rhythm, strong male vocals, Saidi Egyptian Arabic, proud, 100 BPM` | regional pride, agriculture, construction |
| Egypt – Sinawi | Bedouin | `Sinai bedouin folk, simsimiyya, rababa, handclaps, male group chant, Bedouin Arabic, 98 BPM` | tourism, regional |
| Gulf (all) | Khaleeji pop | `Khaleeji Arabic pop, oud, Gulf percussion, handclaps, string section, smooth male vocals, Kuwaiti Arabic, joyful, 100 BPM` | retail, telecom, banks |
| Gulf (all) | Sheilat | `Arabic sheilat, a cappella, layered male chant, deep reverb, vocal percussion, no instruments, Najdi Saudi Arabic, epic, 90 BPM` | National Day, events, cars, youth |
| Gulf (all) | Ardah / Samri | `Saudi ardah, war drums, tar frame drums, male group chant, call and response, proud, Najdi Arabic, 95 BPM` | National Day, government |
| Gulf | Khaleeji trap | `Khaleeji trap, 808 bass, oud samples, autotune vocals, Gulf Arabic, confident, 140 BPM half-time` | gaming, fashion, apps |
| Levant | Dabke | `Levantine dabke, mijwiz, tabl drum, synth, group shouts, Lebanese Arabic, festive, 120 BPM` | weddings, food, events |
| Levant | Levantine pop | `Lebanese Arabic pop, piano, oud, modern beat, female vocals, romantic, 105 BPM` | beauty, fashion, hospitality |
| Iraq | Choubi | `Iraqi choubi, khishba drum, zurna, handclaps, male vocals, Iraqi Arabic, dance, 115 BPM` | local brands |
| Morocco/Algeria | Rai | `Algerian rai, synth accordion, darbuka, drum machine, emotional male vocals, Algerian Darija, upbeat, 105 BPM` | youth, telecom |
| Morocco | Gnawa fusion | `Moroccan gnawa fusion, guembri bass, qraqeb, hypnotic groove, call and response, Moroccan Darija, 100 BPM` | tourism, culture, lifestyle |
| Morocco | Moroccan pop / chaabi | `Moroccan chaabi, violin, bendir, kamanja, festive group vocals, Moroccan Darija, 120 BPM` | FMCG, festive offers |
| Tunisia | Mezoued | `Tunisian mezoued, bagpipe, darbuka, bendir, festive male vocals, Tunisian Arabic, 115 BPM` | local brands |
| Sudan | Sudanese pop | `Sudanese pop, pentatonic melody, oud, saxophone, tom-tom groove, Sudanese Arabic, warm, 100 BPM` | local brands |
| MSA | Anthem / nasheed | `Arabic orchestral anthem, strings, timpani, choir, Modern Standard Arabic, inspiring, 90 BPM` / `Islamic nasheed, vocals and daf only, no instruments, soft, Modern Standard Arabic` | corporate, government, Ramadan |
| Ramadan (any) | Warm oriental | `Warm oriental Ramadan song, qanun, nay, soft daf, children choir, Egyptian Arabic, nostalgic, 90 BPM` | Ramadan campaigns |
| USA | Pop jingle / country | `Upbeat pop jingle, claps, ukulele, whistle hook, bright female vocals, American English, 115 BPM` / `Modern country, banjo, acoustic guitar, Southern US accent vocals, feel-good, 100 BPM` | retail, food, apps |
| UK | Britpop / UK garage | `Britpop, jangly guitars, British English RP vocals, cheerful, 120 BPM` / `UK garage, 2-step beat, London accent vocals, 132 BPM` | lifestyle, apps |
| Australia | Indie rock | `Sunny Aussie indie rock, surf guitar, Australian accent male vocals, laid-back, 110 BPM` | travel, beverages |
| Any | Kids | `Playful kids song, glockenspiel, ukulele, children choir, simple melody, 120 BPM` | kids products, education |
| Any | Premium | `Smooth jazz lounge, upright bass, brushed drums, sultry vocals, elegant, 85 BPM` | luxury, hotels, perfume |

## 4. Recommendation logic
- Category: tech/fintech → modern pop/electronic; food/delivery → shaabi, mahraganat, Khaleeji pop, dabke; luxury → jazz lounge, orchestral, tarab strings; kids → kids pop; national/government → anthem, ardah, sheilat; Ramadan → warm oriental / nasheed.
- Audience age: under 25 → mahraganat, trap, rai, UK garage; 25–45 → regional pop; 45+ / family → shaabi, tarab, classic pop.
- Religious-conservative audience or Ramadan → offer a vocals + percussion only (nasheed / sheilat) option.
- Ad tempo: 100–128 BPM for energetic jingles, 85–100 BPM for warm/premium.
