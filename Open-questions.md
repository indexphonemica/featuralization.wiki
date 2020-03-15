# Fricated vowels
Since the feature +consonantal refers to constriction in the oral tract, maybe we can just call these +consonantal? Clouse would I think agree; Lakes Plain superhigh/fricated vowels developed from the loss of a final consonant (-ig -ub > ɿ ꭒ), so maybe this is just transfer of +consonantal to the vowel. But surely there's more research on this...?

# ~Register

## +ARGH
Nuosu Yi has vowels that convey the distinct auditory impression of some sort of +ARGH, especially _yr ur_. This +ARGH is typically written with a retraction diacritic, so _yr ur_ are [ɿ̠ ꭒ̠]. See [sich1238-2](http://www.indexphonemica.net/doculects/sich1238-2). (For the phonetics of these segments, there are a few helpful videos: [here](https://www.youtube.com/watch?v=m43KpZ_90d4) and [here](https://www.youtube.com/watch?v=YNl9qK3trDQ).)

What is this featurally? In Yi it's probably just +low (ɛ̠ a̠ ɔ̠ e/i ɤ/ɯ o/u + ɿ ꭒ ɿ̠ ꭒ̠), but in Bai, it's a feature of tones. 

PHOIBLE's featuralization treats the retraction diacritic as `-anterior;+distributed`, which is obviously incorrect but still enough to enable search. The following queries will display more attestations of +ARGH:
- `any +syllabic;-anterior;+distributed`
- `any +tone;-anterior;+distributed`

Most of these are from Namkung 1996.

# Vowel velarization
Appears in Rgyalrongic, e.g. [zbua1234-2](http://www.indexphonemica.net/doculects/zbua1234-2).

# Tones
PHOIBLE's featural model doesn't handle tones very well. Then again, neither do we; some languages contrast tone with tonelessness, and maybe we ought to be able to represent tonelessness? (Right now you can find these by searching for doculects with only one tone, but if tonelessness contrasts with more than one tone that doesn't work.)

Tone contours can probably be handled the same way as diphthongs.

## Consonantal tone?

[Gradin 1966](http://www.mksjournal.org/archives/mks/pdf/2:41-53.pdf): Jeh (Mon-Khmer) has a coda tone-bearing consonant /j˥/. (-s > -jh > -j˥, parallel to -h > -˥.) Gradin gives us an out and interprets this as a 'tightly bound sequence' /jh/.

Andersen 1994 (doi:10.1080/03740463.1994.10420392): Lugbara (Central Sudanic) word-initial non-glottalized voiced consonants can bear a low tone, originating diachronically from the low tone of an elided word-initial high vowel preceding a syllable bearing a nonlow tone. In phrase-medial position, this low tone is realized as a contour to low on the preceding word's final syllable, but in phrase-initial position, the low tone is realized on the initial consonant.

Neither of these examples has direct implications for IPHON, but they demonstrate the possibility that there might be genuine tightly-bound consonantal tone, in which case we'll have to work out how to represent that.

I don't think this should be too difficult; /j˥/ could just be /j/ plus `+tone` and whatever feature bundle we use to represent `high_tone`. (`+high_tone;-mid_tone;-low_tone`?)

## The super-high tone 
We have a 'super-high tone' needed for Bai etc. (˥́) but that's probably never actually _contrastive_, so we can probably just treat it like a high tone.

# Postvelars
Should read [Sylak-Glassman 2014](https://escholarship.org/content/qt50v3m3g6/qt50v3m3g6.pdf) at some point.