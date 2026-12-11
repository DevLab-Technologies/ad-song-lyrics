# Arabic dialects — tree, pronunciation spelling, vocabulary

## 1. Universal spelling convention (write it as it is sung)

Write the lyrics the way the singer must pronounce them, not the dictionary spelling.

| Sound | Write | Example |
|---|---|---|
| Every vowel | full تشكيل: فتحة، ضمة، كسرة، سكون، شدّة | يَلَّا بِينَا |
| Glottal stop replacing ق | ء (همزة) | قلبي → ءَلْبِي |
| /g/ (Gulf/Sa'idi/Bedouin ق, Cairo ج) | گ | قلبي (خليجي) → گَلْبِي، جميل (قاهري) → گَمِيل |
| /tʃ/ ch | چ | كذا (كويتي) → چِذِي |
| /v/, /p/ (brand names, loanwords) | ڤ ، پ | ڤودافون، پيتزا |
| Interdental lost to stop | ث → ت، ذ → د، ظ → ض | ثلاثة → تَلَاتَة، ذهب → دَهَب |
| Interdental lost to sibilant | ث → س، ذ → ز، ظ → ز | مثلاً → مَسَلاً، ظريف → زَرِيف |
| Dropped hamza | write the vowel only | رأس → رَاس، بئر → بِير |
| Taa marbuta | ـَة (a) or ـِة (e, Levantine imala) | مدرسة → مَدْرَسَة / مَدْرَسِة |
| Elided/assimilated letters | write the result | هذا الوقت → هَالْوَقْت، عند الناس → عَنِ النَّاس |
| Sung elongation | repeat the long vowel letter once at most | يَا حَبِيبِي → يَا حَبِيبِيي |

If SUNO mispronounces گ or چ on a test generation, keep the letter and add the dialect name in the style prompt; as a last resort replace with the closest standard letter.

## 2. Dialect tree (country → accents)

### الخليج (Gulf)
| Country | Accents | Key sounds | Signature words |
|---|---|---|---|
| السعودية Saudi | نجدي Najdi · حجازي Hijazi · جنوبي Southern · شرقي Eastern (حساوي/قطيفي) | Najdi: ق → گ، ك → چ/تس in some words (older/rural); Hijazi: ق → گ، ث → ت/س، ذ → د/ز، ج = j | Najdi: وِشْ، زِينْ، مَرَّه، الْحِينْ · Hijazi: إِيشْ، دَحِّينْ، مَرَّه، يَا شَيْخْ |
| الكويت Kuwaiti | Urban | ق → گ، ك → چ، ج → ي (in many words) | وَايِدْ، شْلُونَكْ، هَالْحِينْ، يِبِي (يريد)، رَيَّالْ (رجّال) |
| قطر Qatari | Urban / Bedouin | ق → گ، ج → ي (urban), ك → چ sometimes | وَايِدْ، شْلُونَكْ، زِينْ، حَيَّاكْ |
| الإمارات Emirati | Urban (دبي/أبوظبي) · Bedouin · East coast | ق → گ، ج → ي، ك → چ (some words) | شْحَالَكْ، وَايِدْ، عَسَاكْ، حَيَّاكْ، يَالله |
| البحرين Bahraini | Arab · Baharna | ق → گ (Arab) / ج → ي | شْلُونَكْ، وَايِدْ |
| عُمان Omani | Muscat · Interior · Dhofari | ق → گ or ق (varies), interdentals kept | زِينْ، وَايِدْ (north), حِيلْ |

### مصر والسودان
| Country | Accents | Key sounds | Signature words |
|---|---|---|---|
| مصر Egyptian | **قاهري Cairo** · **فلاحي Fallahi (Delta)** · **صعيدي Sa'idi** · **سيناوي Sinawi/Bedouin** · إسكندراني · بورسعيدي · نوبي | Cairo: ق → ء، ج → گ، ث → ت/س، ذ → د/ز، ظ → ض/ز | ءَوِي (أوي)، دِلْوَءْتِي (دلوقتي)، عَشَانْ، إِزَّيَّكْ، يَلَّا، حِلْو |
| | فلاحي | ق → ء in Menoufia/Gharbia, ق → گ in Sharqia and Bedouin-origin villages — **ask the governorate**; long stretched vowels | rural address & imagery: يَا حَاجّ، يَا بَا، غِيطْ، سَاءْيَة، ءَمْح، فَاسْ |
| | صعيدي | ق → گ، ج → ج (dj, not g), heavy final vowels | دِلْوَكْ، وَاهْ، يَا وَلَدْ عَمِّي، يَا خُويَا |
| | سيناوي / بدوي | ق → گ، ج → j، keeps ث ذ ظ | زِينْ، وِشْ، هَلَا، يَا خُوي |
| | إسكندراني | Cairo sounds + 1st-person plural with ـوا | إِحْنَا نِرُوحُوا، نِكْسَبُوا، يَا عَمّ |
| السودان Sudanese | Khartoum · Western · Northern | ق → گ، ج = j | زُولْ، يَاخْ، شَدِيدْ، سَمِحْ (nice) |

### الشام والعراق
| Country | Accents | Key sounds | Signature words |
|---|---|---|---|
| سوريا Syrian | Damascene · Aleppan · Coastal | ق → ء، ج = ʒ (soft j), ث → ت/س، final ـة → e (ـِة) | شُو، هَلَّأ، كْتِير، مْنِيح، يَا رِيت |
| لبنان Lebanese | Beirut · Mountain | ق → ء (Druze/mountain keep ق), imala strong | شُو، هَلَّأ، كْتِيرْ، بَدِّي، يَلَّا |
| فلسطين Palestinian | Urban · Fallahi · Bedouin | Urban ق → ء; Fallahi ق → ك and ك → تش; Bedouin ق → گ | إِشِي، هَسَّا، كْتِير، تْشِيف (فلاحي) |
| الأردن Jordanian | Urban Amman · Bedouin | ق → گ (common identity marker), ج = j | هَسَّا، إِشِي، كْتِير، زَلَمَة |
| العراق Iraqi | Baghdadi · Southern · Moslawi | ق → گ، ك → چ (some words: چَانْ)، ج = j | شْكُو، هْوَايَه، هَسَّه، زِينْ، عَيْنِي |

### المغرب العربي (Maghreb)
Heavy vowel reduction: write many سكون on consonant clusters (كْتَبْتْ، دْيَالْ). French/Spanish loanwords are normal — write them in Arabic script as pronounced.

| Country | Accents | Key sounds | Signature words |
|---|---|---|---|
| المغرب Moroccan | Casablanca/Rabat · Fassi · Northern (Jebli/Tetouani) · Marrakchi/South · Hassani | ق = ق (urban) / گ (rural); ك → گ in some words | بْزَّافْ، زْوِينْ، وَاخَّا، دَابَا، دْيَالْ، غَادِي، مْزْيَانْ |
| الجزائر Algerian | Algiers (عاصمي) · Oranais (وهراني) · Constantinois · Sahara | ق → گ (west/rural) or ق (Algiers) | بَزَّافْ، وَاشْ، دَرْكْ، صَحَّة، رَاكْ، شْحَالْ |
| تونس Tunisian | Tunis · Sfax · Sahel · South | ق = ق (urban) / گ (rural), final ـة often ـَة | بَرْشَا، تَوَّا، بَاهِي، يِعْطِيكْ الصَّحَّة، شْنُوَّة |
| ليبيا Libyan | Tripoli · Benghazi | ق → گ | وَايِدْ، تَوَّا، بَاهِي، شِنُو |

### الفصحى (Modern Standard Arabic)
Pronunciation spelling = full classical تشكيل including إعراب، تنوين only where sung (pause on سكون at line ends). Use for pan-Arab brands, government, corporate anthems, religious-seasonal ads.

## 3. Picking the recommendation
- Brand domain/phone/address in one country → that country's capital accent.
- Pan-Gulf brand → Saudi (Najdi-light, widely understood) or "Khaleeji white" (لهجة خليجية بيضاء).
- Pan-Arab brand → Egyptian Cairo (most widely understood in song) or MSA for formal tone.
- Rural/agricultural product, local pride campaign → regional accent (Fallahi, Sa'idi, Bedouin).
- Youth/app/delivery → capital-city street register.

## 4. Mini example (Cairo, pronunciation spelling)
Normal: «قلبك فرحان وكل حاجة سهلة» → Sung: «ءَلْبَكْ فَرْحَانْ وِكُلِّ حَاگَة سَهْلَة»
