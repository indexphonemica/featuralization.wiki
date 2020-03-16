An important note: the goal should not be to come up with the one true featuralization, but to facilitate search. Facilitating search means adhering to standard featural models where they exist, but hacks are OK as long as they're transparent and unambiguous. (The PHOIBLE-based model's interpretation of the Tibeto-Burman vowel retraction diacritic as `-anterior;+distributed` is clearly wrong, but unambiguous: all vowels and tones that 'are' `-anterior;+distributed` are really retracted.)

# Contrast losses in PHOIBLE's model
From [here](https://raw.githubusercontent.com/defseg/pshrimp-scripts/master/underspecified.txt):

## ʰC vs. ʰCʰ
Needed for a handful of Tibetan dialects. These are honestly probably clusters, but `+,-sg` for ʰC doesn't provide a way to handle ʰCʰ unless we special-case it as `+,-,+sg`. Which would be reasonable for search.

## Kʷ vs. Pˠʷ vs. KPʷ

## KP vs. Pˠ

## fʷ vs. ɸʷ

## Kʲ vs. Qʲ
See Esling 2005.

## əː vs. ɜː
Probably because schwa is treated as lax, knocking it into low-mid.
 
## ɐː vs. ɶː
This is an error in the spreadsheet PHOIBLE took its values from -- ɐ is given as `+round`. There are no implications for the model here.

## ʃˠ vs. ɧ
I'm not sure what ɧ even is.

## ɔˤ vs. ɔ̙


# Fricated vowels
Since the feature +consonantal refers to constriction in the oral tract, maybe we can just call these +consonantal? Clouse would I think agree; Lakes Plain superhigh/fricated vowels developed from the loss of a final consonant (-ig -ub > ɿ ꭒ), so maybe this is just transfer of +consonantal to the vowel. But surely there's more research on this...?

# ~Register

## +ARGH
Nuosu Yi has vowels that convey the distinct auditory impression of some sort of +ARGH, especially _yr ur_. This +ARGH is typically written with a retraction diacritic, so _yr ur_ are [ɿ̠ ꭒ̠]. See [sich1238-2](http://www.indexphonemica.net/doculects/sich1238-2). (For the phonetics of these segments, there are a few helpful videos: [here](https://www.youtube.com/watch?v=m43KpZ_90d4) and [here](https://www.youtube.com/watch?v=YNl9qK3trDQ).)

What is this featurally? In Yi it's probably just `+low` (ɛ̠ a̠ ɔ̠ e/i ɤ/ɯ o/u + ɿ ꭒ ɿ̠ ꭒ̠), but in Bai, it's a feature of tones. Calling it `+low` won't work: in most languages in which it appears, it's orthogonal to height, phonologically if not phonetically.

PHOIBLE's featuralization treats the retraction diacritic as `-anterior;+distributed`, which is obviously incorrect but still enough to enable search. The following queries will display more attestations of +ARGH:
- `any +syllabic;-anterior;+distributed`
- `any +tone;-anterior;+distributed`

Most of these are from Namkung 1996.

## Edmonson & Esling 2006
(Link [here](https://www.jstor.org/stable/4420272).)

Six valves:
1. Glottal vocal fold adduction and abduction. "Adduction (for voicing), abduction (for breath), and longitudinal stretching (for increasing pitch) are all glottal activities." But V1 activation must be distinct from voice; in breathy-voiced vowels, V1 isn't activated.
2. "Ventricular incursion": partial covering and damping of the adducted glottal vocal fold vibration by the ventricular folds. "One could distinguish two degrees of this valve, partial incursion and complete covering. Catford (1977) ... says that completely covered ventricular stops occur in several Caucasian languages." (?!)
3. Sphincteric compression of the arytenoids and aryepiglottic folds forwards and upwards by means of the thyroarytenoid muscle complex.
4. "Epiglotto-pharyngeal construction": retraction of the tongue and epiglottis moving backwards and downwards, culminating in extreme cases in full closure onto the pharyngeal wall, by means of the hyoglossus muscles.
5. Laryngeal raising by the suprahyoid muscle group, i.e. the anterior and posterior digastric, stylohyoid, geniohyoid and hyoglossus (and, conversely, lowering by the suprahyoid muscle group).
6. "Pharyngeal narrowing": inward constriction of the pharynx walls due to the sphincteric action of the superior/middle/inferior pharyngeal constrictors.

| Language  | Phonation    | voice | V1 | V2 | V3 | V4 | V5 | V6 |
| --------  | ---------    | ----- | -- | -- | -- | -- | -- | -- |
| Bai       | modal        |   +   | +  | -  | -  | -  | -  | -  |
| Bai       | breathy      |   +   | -  | -  | -  | -  | L  | -  |
| Bai       | harsh        |   +   | +  | +  | +  | -  | R  | -  |
| Bor Dinka | modal        |   +   | +  | -  | -  | -  | -  | -  |
| Bor Dinka | breathy      |   +   | -  | -  | -  | -  | L  | -  |
| Bor Dinka | harsh        |   +   | +  | +  | +  | +  | R  | +  |
| Bor Dinka | faucal       |   +   | +  | -  | -  | -  | L  | -  |
| Somali    | -constricted |   +   | +  | -  | -  | -  | L  | -  |
| Somali    | harsh        |   +   | +  | +  | +  | +  | R  | +  |
| Amis      | [ʡ] +stress  |   -   | +  | +  | +  | +  | R  | +  |
| Amis      | [ʡ] -stress  |   -   | +  | +  | +  | -  | R  | -  |
| Kabiye    | -constricted |   +   | +  | -  | -  | -  | L  | -  |
| Kabiye    | +constricted |   +   | +  | -  | +  | +  | R  | +  |

(L = lowered larynx, R = raised larynx)

## Esling 2005
"If the posture for the tense vowels in Yi were a consonant phonologically, it would be a voiced pharyngeal approximant." And he has laryngoscopic studies to back this up! Potentially, then, we can unify all the various +ARGHs of Tibeto-Burman as close enough to pharyngealization.

# Vowel velarization
Appears in Rgyalrongic, e.g. [zbua1234-2](http://www.indexphonemica.net/doculects/zbua1234-2).

Howe suggests [-ATR] for pharyngealized vowels, but also for English 'lax' vowels - this won't work.

Sylak-Glassman 2014: "Uvularization, then, most likely exists phonetically, especially in the sense of it being an “upper pharyngeal” constriction, as is suggested in Czaykowska-Higgins (1987). However, no language appears to contrast uvularization and pharyngealization." IIRC Japhug has ɣV corresponding to Vˠ elsewhere in Rgyalrongic, so velarization is likely at least _phonetically_ real, but in the absence of a contrast between vowel velarization and uvular-/pharyngealization, we could just fold vowel velarization into that. This would not be ideal, but it'd work if we really can't figure out anything else.

# Tones
PHOIBLE's featural model doesn't handle tones very well. Then again, neither do we; some languages contrast tone with tonelessness, and maybe we ought to be able to represent tonelessness? (Right now you can find these by searching for doculects with only one tone, but if tonelessness contrasts with more than one tone that doesn't work.)

Tone contours can probably be handled the same way as diphthongs. Howe agrees. This is awkward, but we'll likely just have to live with it.

Howe suggests `[±upper_register]` (H/L) and `[±raised_pitch]` (h/l):
- Hh: 'extra-high'
- Hl: 'high'
- Lh: 'mid'
- Ll: 'low'

But IPA distinguishes five levels of tone, not four, and it's possible for languages to distinguish between five levels, e.g. Bench. (IIRC this is contested? - no, maybe for Bench but as per Hyman 2010 there's also Kam)

## Consonantal tone?

[Gradin 1966](http://www.mksjournal.org/archives/mks/pdf/2:41-53.pdf): Jeh (Mon-Khmer) has a coda tone-bearing consonant /j˥/. (-s > -jh > -j˥, parallel to -h > -˥.) Gradin gives us an out and interprets this as a 'tightly bound sequence' /jh/.

Andersen 1994 (doi:10.1080/03740463.1994.10420392): Lugbara (Central Sudanic) word-initial non-glottalized voiced consonants can bear a low tone, originating diachronically from the low tone of an elided word-initial high vowel preceding a syllable bearing a nonlow tone. In phrase-medial position, this low tone is realized as a contour to low on the preceding word's final syllable, but in phrase-initial position, the low tone is realized on the initial consonant.

Neither of these examples has direct implications for IPHON, but they demonstrate the possibility that there might be genuine tightly-bound consonantal tone, in which case we'll have to work out how to represent that.

I don't think this should be too difficult; /j˥/ could just be /j/ plus `+tone` and whatever feature bundle we use to represent `high_tone`. (`+high_tone;-mid_tone;-low_tone`?)

## Privative features
[Hyman 2010](https://www.academia.edu/24409054/Do_Tones_Have_Features): The standard binary-featural analysis produces four tones, which is a problem since some languages have five level tones. You could add a third feature, but there's no obvious way to prune the eight options down to five. "To conclude, there seems to be little advantage to treating tones other than the way that most tonologists treat them: as privative elements that are related to each other through their relative and scalar phonetic properties".

It's technically possible to get five elements out of three features. Cf. a featural construction of vowel height where `+low` can only appear given `-high` but `±lax` (or `±RTR` or what have you) is orthogonal to the two other height features. This produces six vowel heights. To get five vowel heights, remove one branch of the tree: for example, restrict `+lax` to only appear given `-high` as well. `-high` then has four possible height feature values, but `+high` only has one, since it necessarily implies `-low -lax`. But this construction is awkward and ad hoc, and has no value other than meeting the universal. Privative features would be better.

## The super-high tone 
We have a 'super-high tone' needed for Bai etc. (˥́) but that's probably never actually _contrastive_, so we can probably just treat it like a high tone.

# Postvelars
[Sylak-Glassman 2014](https://escholarship.org/content/qt50v3m3g6/qt50v3m3g6.pdf)ː
| C    | [round] | [front] | [raised] | [open] | [ce] | [cg] | [sg] | [cont] | [voi] |
| ---- | ------- | ------- | -------- | ------ | ---- | ---- | ---- | ------ | ----- |
| q    | \-      | \-      | +        | +      | \-   | \-   | \-   | \-     | \-    |
| qʷ   | +       | \-      | +        | +      | \-   | \-   | \-   | \-     | \-    |
| qʲ   | \-      | +       | +        | +      | \-   | \-   | \-   | \-     | \-    |
| qˤ   | \-      | \-      | +        | +      | +    | \-   | \-   | \-     | \-    |
| qˤʷ  | +       | \-      | +        | +      | +    | \-   | \-   | \-     | \-    |
| qʰ   | \-      | \-      | +        | +      | \-   | \-   | +    | \-     | \-    |
| qʷʰ  | +       | \-      | +        | +      | \-   | \-   | +    | \-     | \-    |
| q’   | \-      | \-      | +        | +      | \-   | +    | \-   | \-     | \-    |
| qʷ’  | +       | \-      | +        | +      | \-   | +    | \-   | \-     | \-    |
| qʲ’  | \-      | +       | +        | +      | \-   | +    | \-   | \-     | \-    |
| qˤ’  | \-      | \-      | +        | +      | +    | +    | \-   | \-     | \-    |
| qˤʷ’ | +       | \-      | +        | +      | +    | +    | \-   | \-     | \-    |
| ɢ    | \-      | \-      | +        | +      | \-   | \-   | \-   | \-     | +     |
| ɢʷ   | +       | \-      | +        | +      | \-   | \-   | \-   | \-     | +     |
| ɢˤ   | \-      | \-      | +        | +      | +    | \-   | \-   | \-     | +     |
| ɢˤʷ  | +       | \-      | +        | +      | +    | \-   | \-   | \-     | +     |
| ɢʱ   | \-      | \-      | +        | +      | \-   | \-   | +    | \-     | +     |
| ɢˀ   | \-      | \-      | +        | +      | \-   | +    | \-   | \-     | +     |
| χ    | \-      | \-      | +        | +      | \-   | \-   | \-   | +      | \-    |
| χʷ   | +       | \-      | +        | +      | \-   | \-   | \-   | +      | \-    |
| χʲ   | \-      | +       | +        | +      | \-   | \-   | \-   | +      | \-    |
| χˤ   | \-      | \-      | +        | +      | +    | \-   | \-   | +      | \-    |
| χˤʷ  | +       | \-      | +        | +      | +    | \-   | \-   | +      | \-    |
| ʁ    | \-      | \-      | +        | +      | \-   | \-   | \-   | +      | +     |
| ʁʷ   | +       | \-      | +        | +      | \-   | \-   | \-   | +      | +     |
| ʁʲ   | \-      | +       | +        | +      | \-   | \-   | \-   | +      | +     |
| ʁˤ   | \-      | \-      | +        | +      | +    | \-   | \-   | +      | +     |
| ʁˤʷ  | +       | \-      | +        | +      | +    | \-   | \-   | +      | +     |
| ħ    | \-      | \-      | \-       | +      | +    | \-   | \-   | +      | \-    |
| ħʷ   | +       | \-      | \-       | +      | +    | \-   | \-   | +      | \-    |
| ʕ    | \-      | \-      | \-       | +      | +    | \-   | \-   | +      | +     |
| ʕʷ   | +       | \-      | \-       | +      | +    | \-   | \-   | +      | +     |
| ʡ    | \-      | \-      | \-       | +      | +    | \-   | \-   | \-     | \-    |
| ʡʷ   | +       | \-      | \-       | +      | +    | \-   | \-   | \-     | \-    |
| ʔ    | \-      | \-      | \-       | \-     | \-   | +    | \-   | \-     | \-    |
| ʔʷ   | +       | \-      | \-       | \-     | \-   | +    | \-   | \-     | \-    |
| h    | \-      | \-      | \-       | \-     | \-   | \-   | +    | +      | \-    |
| hʷ   | +       | \-      | \-       | \-     | \-   | \-   | +    | +      | \-    |
| hˤ   | \-      | \-      | \-       | \-     | +    | \-   | +    | +      | \-    |
| ɦ    | \-      | \-      | \-       | \-     | \-   | \-   | +    | +      | +     |

This 'imports' Esling's articulatory featuralization of vowels, which we don't want to use because it's bad for search. Specifically, Esling 2005 (doi:10.1353/cjl.2007.0007). Then again, we _technically_ need to be able to distinguish between /e/ and /e̝/, which is hard to do with the traditional six-height model. ([kens1248-1](http://www.indexphonemica.net/doculects/kens1248-1) contrasts them. My guess is that the contrast is close to that between Spanish _e_ and German _ee_ (disregarding length, of course); I find it hard to distinguish German _ee ie_, but have no such problem with Spanish _e i_, although Spanish [e] sounds higher than English [ɛ].)

 