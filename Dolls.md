**Dolls** are the people who live on and interact with objects across a lot.

# High-Level Overview

Dolls are player characters and non-player characters with various basic needs. Their interactions with the world and other dolls comprise the core tenet of Concordia gameplay.

Dolls are both user-controlled and artificially intelligent. It should be possible to leave the game alone and have dolls attend to their needs using available objects and resources on the lot. Simultaneously, it should be possible to entirely control a doll the user plays as, although if left alone, the doll should revert to appeasing its base instincts.

## Physical Traits

Players may create dolls with a wide variety of customisable traits. Traits describe immutable and intrinsic physical properties (like age). There should be enough permutations of traits so that very few (or even no) two dolls are alike. All player characters in the game are 2D sprites along four axes: this will need to be balanced against the cost of art commissions to produce each trait variation.

### Race

Race is a bit difficult to represent in simplistic player character sprites, so race may be implemented via a simple skin colour system. Players can be one of the six tones of the Fitzpatrick scale.

### Height and Weight

Dolls vary in both height and weight, providing a series of selectable body types. Should probably be restricted to a series of three steps of height (dwarf, normal, tall), and three steps of weight (anorexic, normal, obese).

### Age

Dolls will have various age steps; these age steps will require different models for the player character as well.

### Sex 

Dolls can be either male or female; how closely they adhere to this falls under the "Gender" personality trait (see below).

## Personality Traits

Personality determines how the doll will interact with the world around it, what will be easier and harder for the doll, and what other types of dolls they best interact with. Whereas traits describe the physical properties of a doll, its personality describes its mental properties.

When objects broadcast what they offer to an NPC or inactive player character, these dimensions of personality are used to determine which broadcast the NPC should honour relative to its base needs. Each personality element ranges from 1 to 5, 5 being the maximum.

### Primary Personality Traits

The **primary** personality traits are ones every doll has a unique variation of. These traits are more likely to vary doll-to-doll. Primary personality traits are selectable upfront while creating Dolls. These are based on the "Big Five" personality traits frequently used by psychologists.

#### Curiosity
##### Ranges from: Closed-minded to Curious

This measures a doll's openness to experience. Curious dolls will be more willing to try new experiences, whereas closed-minded dolls will adhere to routine and look down upon more novel forms of expression.

#### Conscientiousness
##### Ranges from: Carefree to Organized

This measures a doll's self-discipline and organization. Organized dolls are more likely to succeed in school/career, whereas carefree dolls are more likely to succeed in creative endeavors or entrepreneurship.

#### Extraversion
##### Ranges from: Reserved to Outgoing

This measures a doll's willingness to engage in social situations. More reserved dolls decay their Emotion/Social submotive slower, and may actually cause it to begin decaying when faced with overwhelming extraversion. Outgoing dolls derive this submotive more directly from frequent interaction with dolls.

#### Agreeableness
##### Ranges from: Detached to Compassionate

This measures a doll's "niceness" to others. While interactions are most influenced by mood, agreeableness determines the level of suspicion and difficulty in achieving successful interactions with the character.

#### Neuroticism
##### Ranges from: Sensitive to Confident

This is a quick measure of a doll's emotional stability. 

### Intrinsics

The **intrinsics** are behavioural modifiers attached to individual dolls that impact their interaction with the game world in ways beyond the five primary personality traits. Intrinsics cause dolls to act in ways that change their interactions with the world, socially and physically (motives), relative to a "normal" character. This adds additional challenge to the game while also opening up unique options on game objects and experiences with other dolls. Depending on the primary personality traits, characters may react to dolls with intrinsics in ways ranging from revulsion, to apathy, to objectification.

Intrinsic levels range from 1-5 like a standard personality trait, and also may contain certain flags that further customise the behaviour of the intrinsic on an individual.

Typically, intrinsics are reserved as additional options selected on the Create-Me screen at the time of character creation, however, they can in theory be attached and removed by game objects in normal gameplay. However, owing to their name, the standard modpack set should not modify intrinsics.

### Homosexuality

This intrinsic dictates a nonstandard romantic preference in the doll. The higher this trait is, the more they prefer dolls of the same sex. 

#### Differences
* Dolls with this trait have different options for romantic interactions depending on the individual. Ranges 1-2 open up romantic interactions on the same sex for other dolls with a high relationship score. Range 3 opens up interactions with all dolls at any relationship score. Ranges 4-5 perform the inverse of 1-2; *opposite* sex romantic interactions begin requiring a high relationship score. 
* Dolls with both the Homosexuality intrinsic and a high Curiosity personality trait will treat transgender characters (see below) as their identified gender and not as their birth sex.
* The higher this intrinsic is, the more difficult it is to achieve a successful romantic interaction with the opposite sex.
* The higher this intrinsic is, the more likely the character will suffer negative interactions at the hands of less curious dolls.

### Gender Identity

This intrinsic dictates how comfortable a doll is with its assigned sex. Transgender dolls are more likely to defy expectations of their assigned sex, such as clothing choices, preferences, and social interactions.

* Transgender dolls typically require a very high Curiosity or Agreeableness with the other doll for a successful social interaction. If either of these personality traits is lower than 4.5/5, the doll will be rejected or bullied, making this one of the most challenging intrinsics to have on a character. Conversely, a transgender doll who is *themself* not curious or agreeable will fail interactions with almost all normal dolls.
* Transgender dolls have both male and female fashion choices when selecting armories/drawers, depending on the level of the intrinsic. Levels 1-2 open up small, gender-nonconforming fashion choices such as makeup or hair styles. Level 3 makes all choices available to the player. Levels 4-5 perform the inverse of 1-2; choices conforming to the sex of the doll are more likely to be *unavailable*.
* Their "Confidence" social submotive increases more when dressing as the opposite sex, making social interactions more likely to succeed. At level 3, all presentations help the character's confidence.
* Transgender dolls have the option to take hormones when selecting medicine cabinets. The higher their transgender rating, the more a negative mood impact will occur without regularly using the hormones. At levels 1-2, the hormones do almost nothing and are a waste of money. At level 3, hormones can help but may be an unnecessary expense. At levels 4-5, functioning without them can be impossible.
    * While this interaction is normally only available to trans dolls, other dolls can end up using the hormones (if they are left on a table, etc). Without the transgender intrinsic, they have tremendously negative effects: dolls who take hormones of their birth sex may end up negatively impacting multiple Fitness motives, and opposite-sexed dolls can suffer a Nervous Breakdown (and brief stay at the mental ward) from near-total inversion of the Belonging and Confidence submotives. The lesson: don't leave medicines lying around.
* Job interviews are more likely to fail with a higher transgender rating.