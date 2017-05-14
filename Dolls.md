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

### Typical Personality Traits

The **typical** personality traits are ones every doll has a unique variation of. These traits are more likely to vary doll-to-doll. Typical personality traits are selectable upfront while creating Dolls.

#### Lazy/Active
This range determines how lazy a doll is. Laziness makes a doll more likely not to exercise or select tasks requiring physical effort. 

Obese individuals are more likely to be lazier. Younger dolls are inherently lazy, and lose one to two laziness points as they grow older.

#### Logical/Emotional

This range determines whether or not a doll is logical, analytical, and mathematical as opposed to emotional and creative. 

Male sex is more likely to be logical and creative, whereas female sex is more likely to be creative and emotional. Younger ages are less logical, and logicality increases by one to two points as dolls grow older.

#### Extrovert/Introvert

Extraversion describes how much this doll craves interaction with other dolls. Dolls with higher extraversion will grow lonelier quickly, while dolls who are more introverted will grow annoyed with repeat social interaction.

#### Nice/Mean

Niceness determines how nice a doll is to other dolls. This trait is unaffected by any intrinsic trait or other personality element.

### Atypical Personality Traits

The **atypical** traits are ordinary personality traits that most dolls will have set to 1 by default, meaning that their variation or presence reflects an extraordinary talent, mental condition, or some other atypical aspect of personality. Having atypical personality traits means you are more likely not to "fit in" with other dolls or even the game world itself. This adds additional challenge to the game while also opening up unique options on game objects and experiences with other dolls.

### Heterosexual/Homosexual

This trait dictates the romantic preference for the doll. The higher this trait is, the more they prefer dolls of the same sex.

* Dolls with a higher homosexual rating are more likely to make romantic passes at other dolls of the same sex.
* Dolls with a higher homosexual rating derive less fulfillment with the opposite sex.
* Dolls who are more homosexual are more likely to fail at romantic interactions with the opposite sex, despite a high "Confidence" submotive or otherwise good mood.

### Cisgender/Transgender

This trait dictates how comfortable a doll is with its assigned sex. Dolls are ordinarily 100% cisgender unless you use tucked-away features in the Doll Creator to make them more transgender. Transgender dolls are more likely to defy expectations of their assigned sex, such as clothing choices, preferences, and social interactions, making it more challenging to play as the character.

* Transgender dolls have both male and female fashion choices when selecting armories/drawers. Their "Confidence" social submotive increases more when dressing as the opposite sex, making social interactions more likely to succeed.
* Transgender dolls have the option to take hormones when selecting medicine cabinets. The higher their transgender rating, the more a negative mood impact will occur without regularly using the hormones.
* Job interviews are more likely to fail with a higher transgender rating.
* Transgender children are more likely to come home from school with injuries from bullying and a decreased "Confidence" submotive.

### Neurotypical/Autistic

This trait dictates how skillful a doll is with social interaction. Dolls are ordinarily 100% neurotypical unless you use tucked-away features in the Doll Creator to make them more autistic. Autistic dolls are more likely to flout social convention, frequently embarrassing themselves in front of others and in interactions with other dolls.

* Autistic dolls are more likely to have failed social interactions. The higher their autistic ranking, the more of a negative impact this has.
* The "Confidence" submotive is very difficult to maintain. Autistic dolls derive more of their confidence from logical tasks such as programming on the computer or solving mathematical theorems from the bookcase.
* Job interviews are more likely to fail with a higher autistic rating.
* Autistic children are more likely to come home from school with injuries from bullying and a decreased "Confidence" submotive.