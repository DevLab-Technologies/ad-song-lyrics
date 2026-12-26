# Arabic dialects — tree, pronunciation spelling, vocabulary

## 1. Universal spelling convention (write it as it is sung)

Write the lyrics the way the singer must pronounce them, not the dictionary spelling. No row below applies to every word: each has a condition (see the notes and §2). "j" means the sound in English "jam".

| Sound | Write | Example |
|---|---|---|
| Every vowel | full تشكيل: فتحة، ضمة، كسرة، سكون، شدّة | يَلَّا بِينَا |
| Glottal stop replacing ق (see §2) | ء (همزة) | قلبي → ءَلْبِي |
| /g/ (Gulf/Sa'idi/Bedouin ق, Cairo ج) | گ | قلبي (خليجي) → گَلْبِي، جميل (قاهري) → گَمِيل |
| /tʃ/ ch | چ | كذا (كويتي) → چِذِي |
| /v/, /p/ (brand names, loanwords) | ڤ ، پ | ڤودافون، پيتزا |
| Interdental lost to stop | ث → ت، ذ → د، ظ → ض | ثلاثة → تَلَاتَة، ذهب → دَهَب |
| Interdental lost to sibilant | ث → س، ذ → ز، ظ → ز | مثلاً → مَسَلاً، ظريف → زَرِيف |
| Dropped hamza (only some words) | write the long vowel | رأس → رَاس، بئر → بِير; **kept** in سُؤَالْ، مَسْئُولْ، القُرْآنْ and usually at the start of a word |
| Taa marbuta | ـَة, or ـِة (e) in Lebanese and much of Levantine — see below | مَدْرَسِة (Levant), مَدْرَسَة (Cairo); after an emphatic it stays a: رُخْصَة |
| Elided/assimilated letters | write the result | في البيت → فِ الْبِيتْ، عند الناس → عَنْدِ النَّاسْ |
| Sung elongation | repeat the long vowel letter once at most | يَا حَبِيبِي → يَا حَبِيبِيي |

If SUNO mispronounces گ or چ on a test generation, keep the letter and add the dialect name in the style prompt; as a last resort replace with the closest standard letter.

**Taa marbuta**
- Levantine: ـِة after most consonants; stays ـَة after ح خ ع غ ق ه ء and the emphatics ص ض ط ظ, and often after ر. Gaza and southern rural Palestinian mostly keep ـَة.
- Every dialect: before a suffix or in إضافة it sounds as ت: مدرسة → مَدْرَسْتِي، مَدْرَسِةِ البَلَدْ.

**The article الـ**: assimilate before sun letters (الشمس → إِشَّمْسْ in Cairo). Some dialects also do it before ج or ك; if unsure, leave الـ as it is.

## 2. Sound changes belong to words, not letters (read before respelling)

The dialect tree lists what **can** happen to a letter. It does not happen in every word. Never find-and-replace a letter: decide **word by word** how a native of that dialect and accent says it in this line.

**Method** for every word containing ق ج ك ث ذ ظ:
1. Is it an everyday word, learned at home (body, family, food, common verbs)? → usually shifts.
2. Is it from school, news, religion, government, science or technology, a proper name, or a deliberately formal or poetic phrase? → usually keeps the original sound (for ث ذ ظ in Egypt, the Levant and Sudan: س ز ز).
3. Not sure? Keep the original letter for ق ج ك, list the word in the watch list and give the other spelling to try (Cairo ج is the exception: always گ). A kept sound sounds formal; a wrong shift sounds like another word or nonsense.
4. The same letters can be two words: check the meaning, not the spelling.
5. When the user corrects a word, their pronunciation wins: apply it to every occurrence and look for other words of the same kind.

### مصر — القاهرة Cairo
| Letter | Shifts (everyday words) | Does **not** shift this way |
|---|---|---|
| ق | قلبي → ءَلْبِي، قال → ءَالْ، وقت → وَءْت، دقيقة → دِءِيءَة، قهوة → ءَهْوَة، قدّام → ءُدَّام | **keeps ق**: الرَّقَمْ (never الرَّئَمْ)، القُرْآنْ، القَاهِرَة، قَانُونْ (law)، قَرَارْ، اقْتِصَادْ، مُوسِيقَى، ثقافة → سَقَافَة |
| ث | ثلاثة → تَلَاتَة، ثاني → تَانِي، ثمن → تَمَنْ | → س: ثورة → سَوْرَة، مثلاً → مَسَلاً، ثانية (second) → سَانْيَة |
| ذ | ذهب → دَهَب، ديل، ديب (ذئب) | → ز: إذاعة → إِزَاعَة، ذكي → زَكِي |
| ظ | ظهر → ضَهْر، ظفر → ضُفْر، عظم → عَضْم | → ز: ظريف → زَرِيف، نظام → نِزَامْ |
| ج | → گ in **every** word, formal ones too: الجَامِعَة → الگَامْعَة | — |

Pairs: قوي: ءَوِي (very, or strong in casual talk) / قَوِي (strong, formal register) · ءَانُونْ (the qanun instrument) / قَانُونْ (law).

Sounds abstract but still shifts: الحقيقة → الحَءِيءَة، منطقة → مَنْطِءَة. Very common but takes ز, not ض: ظروف → زُرُوفْ. The whole word can change, not just one letter: قريبة (near) → ءُرَيِّبَة. If SUNO misreads a ء in the middle of a word, put the word in the watch list with a second spelling to try.

These lists are Cairo only. The same word can differ elsewhere: رقم is رَقَمْ in Cairo but usually رَءْمْ in Levantine and رَگَمْ in Gulf speech. Iraqi قصة (story) keeps ق.

### Other dialects
| Dialect | Shifts | Does not shift |
|---|---|---|
| صعيدي Sa'idi, سوداني Sudanese | ق → گ in everyday words | formal and religious words keep ق. Sudanese ث ذ ظ: ت د ض in everyday words, س ز ز in words taken from MSA |
| شامي Levantine urban (سوري، لبناني، فلسطيني) | ق → ء in everyday words | formal and religious words keep ق (القُرْآنْ، الثَّقَافَة → السَّقَافَة). ث → ت in everyday words, س in formal ones; ذ → د or ز likewise. ظ is usually ز, ض only in some words |
| أردني Jordanian | ق → گ (Bedouin and much male speech) or ء (urban) — ask | formal and religious words keep ق |
| خليجي Gulf (all) | ق → گ; Kuwaiti, Emirati, Bahraini (not Najdi) also ج in some words: قدّام → جِدَّامْ، شرقي → شَرْجِي | many formal words keep ق. ث ذ ظ stay as they are |
| Kuwaiti, Emirati, Qatari, Bahraini ج → ي | many everyday words: رَيَّالْ، يِدِيدَة، مَسْيِدْ | recent and formal words keep ج. Never every ج |
| Kuwaiti, Iraqi, Gulf ك → چ | some words, mostly next to ِ or ي, and the "you (f.)" ending: أَبُوچْ | most ك stay: أَبُوكْ (to a man) |
| نجدي Najdi | ق → گ; ك → تس only next to front vowels, mostly older speakers (avoid unless asked) | القُرْآنْ، قَانُونْ keep ق. ث ذ ظ stay |
| حجازي Hijazi | ق → گ; ثلاثة → تَلَاتَة، ذهب → دَهَبْ | scientific and religious words often keep ق; some words take س ز: ثابت → سَابِتْ، ذاكر → زَاكَرْ. No ك or ج change |
| عراقي Iraqi | ق → گ (گَالْ); Mosul keeps ق | many formal words keep ق. ث ذ stay |
| مغربي، جزائري، تونسي | split by word **and** city: some words take گ, others keep ق | never apply ق → گ as a rule. Moroccan ج is j, but گ in some words (گْلَسْ، گَزَّارْ). Interdentals: Morocco and Algiers ت د ض, Tunis keeps ث ذ ظ |

The examples are a starting set, not a complete list. For a word that is not here, apply the method above; do not extend an example to a whole letter.

## 3. Dialect tree (country → accents)

"Key sounds" are tendencies in everyday words. Check every word against §2.

### الخليج (Gulf)
| Country | Accents | Key sounds | Signature words |
|---|---|---|---|
| السعودية Saudi | نجدي Najdi · حجازي Hijazi · جنوبي Southern · شرقي Eastern (حساوي/قطيفي) | Najdi: ق → گ، ك → تس before front vowels (older/rural, avoid unless asked); Hijazi: ق → گ، ث → ت/س، ذ → د/ز، ج = j | Najdi: وِشْ، زِينْ، مَرَّه، الْحِينْ · Hijazi: إِيشْ، دَحِّينْ، مَرَّه، يَا شَيْخْ |
| الكويت Kuwaiti | Urban | ق → گ، ك → چ، ج → ي (in many words) | وَايِدْ، شْلُونَكْ، هَالْحِينْ، يِبِي (يريد)، رَيَّالْ (رجّال) |
| قطر Qatari | Urban / Bedouin | ق → گ، ج → ي (urban), ك → چ sometimes | وَايِدْ، شْلُونَكْ، زِينْ، حَيَّاكْ |
| الإمارات Emirati | Urban (دبي/أبوظبي) · Bedouin · East coast | ق → گ، ج → ي، ك → چ (some words) | شْحَالَكْ، وَايِدْ، عَسَاكْ، حَيَّاكْ، يَالله |
| البحرين Bahraini | Arab · Baharna | ق → گ (Arab) / ج → ي | شْلُونَكْ، وَايِدْ |
| عُمان Omani | Muscat · Interior · Dhofari | ق stays in Muscat, Salalah and parts of Batina, گ in Bedouin speech; ج → گ in most dialects (ج in some Bedouin ones); interdentals kept | زِينْ، وَايِدْ (north), حِيلْ |

### مصر والسودان
| Country | Accents | Key sounds | Signature words |
|---|---|---|---|
| مصر Egyptian | **قاهري Cairo** · **فلاحي Fallahi (Delta)** · **صعيدي Sa'idi** · **سيناوي Sinawi/Bedouin** · إسكندراني · بورسعيدي · نوبي | Cairo: ق → ء، ج → گ، ث → ت/س، ذ → د/ز، ظ → ض/ز | ءَوِي (أوي)، دِلْوَءْتِي (دلوقتي)، عَشَانْ، إِزَّيَّكْ، يَلَّا، حِلْو |
| | فلاحي | ق → ء in Menoufia/Gharbia, ق → گ in Sharqia and Bedouin-origin villages — **ask the governorate**; long stretched vowels | rural address & imagery: يَا حَاجّ، يَا بَا، غِيطْ، سَاءْيَة، ءَمْح، فَاسْ |
| | صعيدي | ق → گ، ج → ج (dj, not g), heavy final vowels | دِلْوَكْ، وَاهْ، يَا وَلَدْ عَمِّي، يَا خُويَا |
| | سيناوي / بدوي | ق → گ، ج → j، keeps ث ذ ظ | زِينْ، وِشْ، هَلَا، يَا خُوي |
| | إسكندراني | Cairo sounds + 1st-person plural with ـوا | إِحْنَا نِرُوحُوا، نِكْسَبُوا، يَا عَمّ |
| السودان Sudanese | Khartoum · Western · Northern | ق → گ، ج between j and "gy" (write ج) | زُولْ، يَاخْ، شَدِيدْ، سَمِحْ (nice) |

### الشام والعراق
| Country | Accents | Key sounds | Signature words |
|---|---|---|---|
| سوريا Syrian | Damascene · Aleppan · Coastal | ق → ء، ج = ʒ (soft j), ث → ت/س، final ـة often e (ـِة), see Taa marbuta above | شُو، هَلَّأ، كْتِير، مْنِيح، يَا رِيت |
| لبنان Lebanese | Beirut · Mountain | ق → ء (Druze/mountain keep ق), imala strong | شُو، هَلَّأ، كْتِيرْ، بَدِّي، يَلَّا |
| فلسطين Palestinian | Urban · Fallahi · Bedouin | Urban ق → ء; central Fallahi ق → ك and ك → تش; southern rural ق → گ; Bedouin ق → گ | إِشِي، هَسَّا، كْتِير، تْشِيف (فلاحي) |
| الأردن Jordanian | Urban Amman · Bedouin | ق → گ (common identity marker), ج = j | هَسَّا، إِشِي، كْتِير، زَلَمَة |
| العراق Iraqi | Baghdadi · Southern · Moslawi | ق → گ، ك → چ (some words: چَانْ)، ج = j | شْكُو، هْوَايَه، هَسَّه، زِينْ، عَيْنِي |

### المغرب العربي (Maghreb)
Heavy vowel reduction: write many سكون on consonant clusters (كْتَبْتْ، دْيَالْ). French/Spanish loanwords are normal — write them in Arabic script as pronounced.

| Country | Accents | Key sounds | Signature words |
|---|---|---|---|
| المغرب Moroccan | Casablanca/Rabat · Fassi · Northern (Jebli/Tetouani) · Marrakchi/South · Hassani | ق tends to ق (urban) / گ (rural), decided by word (§2); ك → گ in some words; الشمس → الشَّمْشْ | بْزَّافْ، زْوِينْ، وَاخَّا، دَابَا، دْيَالْ، غَادِي، مْزْيَانْ |
| الجزائر Algerian | Algiers (عاصمي) · Oranais (وهراني) · Constantinois · Sahara | ق → گ (west/rural) or ق (Algiers) | بَزَّافْ، وَاشْ، دَرْكْ، صَحَّة، رَاكْ، شْحَالْ |
| تونس Tunisian | Tunis · Sfax · Sahel · South | ق tends to ق (urban) / گ (rural), decided by word (§2), final ـة often ـَة | بَرْشَا، تَوَّا، بَاهِي، يِعْطِيكْ الصَّحَّة، شْنُوَّة |
| ليبيا Libyan | Tripoli · Benghazi | ق → گ | هَلْبَا، تَوَّا، بَاهِي، شِنُو |

### الفصحى (Modern Standard Arabic)
Pronunciation spelling = full classical تشكيل including إعراب، تنوين only where sung (pause on سكون at line ends). Use for pan-Arab brands, government, corporate anthems, religious-seasonal ads.

## 4. Picking the recommendation
- Brand domain/phone/address in one country → that country's capital accent.
- Pan-Gulf brand → Saudi (Najdi-light, widely understood) or "Khaleeji white" (لهجة خليجية بيضاء).
- Pan-Arab brand → Egyptian Cairo (most widely understood in song) or MSA for formal tone.
- Rural/agricultural product, local pride campaign → regional accent (Fallahi, Sa'idi, Bedouin).
- Youth/app/delivery → capital-city street register.

## 5. Mini example (Cairo, pronunciation spelling)
Normal: «قلبك فرحان وكل حاجة سهلة» → Sung: «ءَلْبَكْ فَرْحَانْ وِكُلِّ حَاگَة سَهْلَة»

Mixed words in one line: «رقمك في قلبي» → «رَقَمَكْ فِي ءَلْبِي» (رقم keeps ق, قلبي does not).
