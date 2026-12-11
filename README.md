# Ad Song Lyrics | أغنية إعلانية

A Claude skill that writes advertising song and jingle lyrics for a brand or website, in any language and dialect, ready to generate in SUNO.

## What it does

1. **Brand intake.** Reads the brand's website, or uses your description, and builds a brand brief for you to confirm.
2. **Language, country and accent.**
   - **Arabic:** Saudi (Najdi, Hijazi...), Kuwaiti, Qatari, Emirati, Bahraini, Omani, Egyptian (قاهري، فلاحي، صعيدي، سيناوي), Sudanese, Levantine, Iraqi, Moroccan, Algerian, Tunisian, Libyan, MSA.
   - **English:** USA, UK, Australia and more, each with its accents.
   - **Other languages:** Polish, French, Spanish, Turkish and others.
3. **Music.** Picks the genre, mood, tempo and SUNO style.
4. **Meter, rhyme and song form.** Follows the culture's song form and rhyme habits, for example الوزن والقافية with مذهب/كوبليه/قفلة in Egyptian songs or شيلة in the Gulf.
5. **Lyrics as pronounced.** Spells the lyrics the way they are sung, with full تشكيل and dialect letters such as گ and چ for Arabic. Also gives:
   - a SUNO style prompt
   - a version in normal spelling for client approval
   - a meter and rhyme check
   - pronunciation notes

Every question has a recommended answer based on the brand, plus an "Other" option where you type your own.

## Files

| File | Contents |
|---|---|
| `skills/ad-song-lyrics/SKILL.md` | The interview flow and writing rules |
| `references/arabic-dialects.md` | Dialects and accents by country, sound changes and how to spell them as pronounced |
| `references/arabic-prosody.md` | The بحور that suit ads, how to do the تقطيع, rhyme schemes and song forms by region |
| `references/other-languages.md` | English accents, Polish, and other languages |
| `references/suno-guide.md` | Style prompt formula, section tags and a genre table |
| `references/output-template.md` | The layout of the final answer |

## Install

### Claude Code (plugin)

```bash
claude plugin marketplace add DevLab-Technologies/ad-song-lyrics && claude plugin install ad-song-lyrics@ad-song-lyrics
```

### Claude Code (personal skill)

Copy `skills/ad-song-lyrics` to `~/.claude/skills/ad-song-lyrics`.

### Claude apps

Zip the `skills/ad-song-lyrics` folder so the zip contains `ad-song-lyrics/SKILL.md`. Then upload it under **Settings → Capabilities → Skills**.

## Usage

Ask for an ad song, for example:

- "اعمل لي إعلان غنائي لموقع example.com"
- "Write a 30s jingle for my coffee shop in a Southern US accent"
