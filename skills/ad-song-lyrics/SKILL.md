---
name: ad-song-lyrics
description: Writes advertising song and jingle lyrics for a brand or website in any language and dialect — Arabic dialects (Saudi, Kuwaiti, Qatari, Emirati, Egyptian Cairo/Fallahi/Sa'idi/Sinawi, Levantine, Iraqi, Moroccan, Algerian, Tunisian, Sudanese, MSA) with correct الوزن والقافية, English by country and accent (USA, UK, Australia...), Polish and more. Lyrics are written the way they are pronounced (full تشكيل for Arabic) and come with a ready SUNO style prompt. Use when the user asks for إعلان غنائي, أغنية إعلانية, جينجل, كلمات أغنية لبراند أو موقع, ad jingle, commercial song, brand anthem, radio/TV/social ad song, or lyrics and a style for SUNO.
---

# Ad Song Lyrics (أغنية إعلانية)

Interview the user step by step, recommend an answer at every step based on the brand, then write singable ad lyrics in the chosen language, country and accent — following that culture's song structure, meter and rhyme — spelled **as pronounced**, plus a SUNO style prompt.

Reply in the user's language (Arabic user → Arabic questions).

## How to ask every question

- If the `AskUserQuestion` tool is available, use it. Each question has at most 4 options; the **recommended option is first** and its label ends with `(Recommended)` / `(موصى به)`. The tool adds "Other" automatically — that is the manual-entry option; mention in the question text that the user can type their own answer.
- Ask up to 4 independent questions in one call. Never bundle a question whose options depend on an earlier answer.
- If the tool is not available, show a numbered list: recommended option first marked `(Recommended)`, and the last item is always `Other — write your own`.
- Every recommendation must come from the brand brief (market, audience, category, tone). Add one short reason in the option description, e.g. "Most of the site's customers are in Cairo".
- Never skip a question silently. If the user says "you choose" / "اختار انت", take every remaining recommended answer and state them in the summary.

## Workflow

### Step 1 — Brand intake
If the user's message already contains a URL, a brand description or a brief, use it and skip this question.

Otherwise ask in a **plain chat message** (not `AskUserQuestion` — its options cannot hold typed text) and end the turn to wait for the reply: "Paste the website URL, or describe the brand: name, what it sells, who it's for, and the country. You can also paste or upload an existing brief. No brand yet? Say 'demo' and I'll invent a sample brand."

Free-text answers (URL, brand name pronunciation, custom slogan) are always collected this way: either the user's own message, or the "Other" field of an `AskUserQuestion` question. Never offer an option like "I have a URL" that leaves nowhere to type it.

If a URL is given, read the home page and the about/products pages (WebFetch, the web-fetch agent, or the browser) and build the **Brand Brief**:

| Field | Notes |
|---|---|
| Brand name | Plus how it is **pronounced** in the target language (ask if unclear — this is critical for singing) |
| Category & products/services | |
| Target audience | age, gender, lifestyle |
| Market / country | drives the dialect recommendation |
| Tone | playful, premium, trustworthy, youthful, family, religious-seasonal |
| Unique selling points | only claims stated by the brand — never invent numbers, prices, or "best/#1" |
| Slogan / tagline | reuse if present |
| Call to action | website, app name, phone, short code, offer code |

Show the brief and ask the user to confirm or correct it. Then ask (one call):
1. **Ad goal** — awareness, product launch, offer/discount, app download, season or occasion (Ramadan, Eid, National Day, back-to-school, White Friday).
2. **Must-include words** — slogan, offer, CTA, words to avoid.
3. **Where it will play** — TikTok/Reels (15s), radio/YouTube (30s), TV (30–60s), full brand song (2–3 min).
4. **Vocals** — male, female, duet, group/choir, kids.

### Step 2 — Language
Recommend the language of the brand's main market. Options e.g. `Arabic`, `English`, `French`, then Other (Polish, Spanish, Turkish, Urdu...).

### Step 3 — Country / variety
- **Arabic**: see [references/arabic-dialects.md](references/arabic-dialects.md) for the full tree. With the 4-option limit, show: the recommended country first, two likely alternatives, and `الفصحى (Modern Standard Arabic)`; in the question text list the rest so the user can type any: Saudi, Kuwaiti, Qatari, Emirati, Bahraini, Omani, Egyptian, Sudanese, Syrian, Lebanese, Palestinian, Jordanian, Iraqi, Moroccan, Algerian, Tunisian, Libyan. Without the tool, show the full numbered list.
- **English**: USA, UK, Australia, then Other (Canada, Ireland, New Zealand, South Africa, India, Nigeria, or "International English for a non-native market, e.g. Poland").
- **Other languages**: see [references/other-languages.md](references/other-languages.md).

### Step 4 — Accent inside the country
Ask only if the country has accents listed in the references. Examples:
- Egyptian → `قاهري Cairo`, `فلاحي Fallahi (Delta)`, `صعيدي Sa'idi`, `سيناوي Sinawi/Bedouin` (+ Other: إسكندراني، بورسعيدي، نوبي). For Fallahi, follow up with the governorate because ق changes between villages.
- Saudi → Najdi, Hijazi, Southern, Eastern. Moroccan → Casablanca/Rabat, Fassi, Northern (Jebli), Marrakchi/South.
- USA → General American, Southern, New York, California. UK → RP, London/Estuary, Northern (Manchester), Scottish (+ Other: Scouse, Geordie, Welsh, Irish).

### Step 5 — Music type
Recommend from the brand + accent using the genre table in [references/suno-guide.md](references/suno-guide.md). Ask in one call:
1. **Music genre** (e.g. Egyptian → Mahraganat, Shaabi, Egyptian pop, Sa'idi mizmar; Gulf → Khaleeji pop, Sheilat, Ardah/Samri; Levant → Dabke, Levantine pop; Maghreb → Rai, Chaabi, Gnawa fusion; English → pop jingle, upbeat acoustic, funk, country...).
2. **Mood & energy** — happy/energetic, warm/emotional, premium/elegant, funny/quirky, epic/proud.
3. **Tempo** — recommended BPM range for the genre.

### Step 6 — Meter, rhyme and structure
Recommend, then let the user accept or change:
- **Arabic**: a بحر (الوزن) and قافية from [references/arabic-prosody.md](references/arabic-prosody.md) that fits the mood and the dialect's song form (مذهب/كوبليه، شيلة، موال، عتابا، أبوذية...). Prefer a قافية that rhymes with the brand name.
- **Other languages**: beats per line, rhyme scheme and song form from [references/other-languages.md](references/other-languages.md).
- **Structure by duration**: see the table below.

| Use | Structure | Size |
|---|---|---|
| 15s | Hook → brand tag | 2–4 short lines, ~20–35 words |
| 30s | Hook/Chorus → short verse → Chorus → tag | 8–12 lines, ~50–80 words |
| 60s | Intro hook → Verse → Chorus → Verse 2 → Chorus → Outro tag | 16–22 lines, ~110–160 words |
| Full song | Culture's full form (e.g. مذهب → كوبليه ×2–3 → قفلة, or Verse/Pre/Chorus/Bridge) | 2–3 min |

### Step 7 — SUNO style
Build the style prompt with the formula in [references/suno-guide.md](references/suno-guide.md) and show it as the recommended option, with one alternative genre direction. Options: `Use recommended style (Recommended)`, `Alternative: ...`, Other.

### Step 8 — Write
1. Draft internally in normal spelling. Put the brand name in the hook and repeat it (2–3× in 30s, 3–5× in 60s); the hook comes in the first 5 seconds for 15–30s ads; end on the CTA.
2. Check the meter line by line (Arabic: تقطيع عروضي; others: syllable/stress count) so parallel lines carry the same number of sung beats. Check the قافية / rhyme on every line end.
3. Convert to **pronunciation spelling** using the rules for the chosen accent:
   - Arabic: full تشكيل on every letter that needs it (حركات، سكون، شدّة، تنوين) and the dialect's sounds decided **word by word**, never as a letter replacement (Cairo قلبي → ءَلْبِي and ثلاثة → تَلَاتَة, but رقم → رَقَمْ and ثورة → سَوْرَة). See §2 of [references/arabic-dialects.md](references/arabic-dialects.md). The pronounced spelling equals الكتابة العروضية, which also makes the meter check exact.
   - English and others: respell accent features and the brand name as sung (e.g. UK RP non-rhotic, Southern "y'all", Aussie "arvo") while keeping lines readable.
4. Self-check: no invented claims, no competitor names, no artist names in the style prompt, no lines from existing songs, culturally and religiously appropriate wording, CTA spelled exactly.

### Step 9 — Output
Use the template in [references/output-template.md](references/output-template.md). Then offer next steps as a question: `Another version with a different hook`, `Shorter cut (15s)`, `Same song in another dialect/accent`, Other.

## Rules
- One idea per line; lines short enough to sing in one breath (Arabic 3–6 words, English 4–9 words).
- The chorus repeats word for word every time (except an optional final lift).
- Brand name and CTA spelled phonetically in the SUNO lyrics, with the official spelling in the notes.
- If the dialect needs a native ear (rare village accents, Hassaniya, Tamazight words), say so in the notes.
- Never reproduce lyrics or melodies from real songs, and never name real artists in the SUNO style (describe the sound instead).
