**Dolls** are the people who live on and interact with objects across a lot.

# High-Level Overview

Dolls are player characters and non-player characters with various basic needs. Their interactions with the world and other dolls comprise the core tenet of BlueBear gameplay.

Dolls are both user-controlled and artificially intelligent. It should be possible to leave the game alone and have dolls attend to their needs using available objects and resources on the lot. Simultaneously, it should be possible to entirely control a doll the user plays as, although if left alone, the doll should revert to appeasing its base instincts.

## Traits

Players may create dolls with a wide variety of customisable traits. Some traits are immutable and intrinsic (like age). There should be enough permutations of traits so that very few (or even no) two dolls are alike. All player characters in the game are 2D sprites along four axes: this will need to be balanced against the cost of art commissions to produce each trait variation.

### Race

Race is a bit difficult to represent in simplistic player character sprites, so race may be implemented via a simple skin colour system. Players can be one of the six tones of the Fitzpatrick scale.

### Height and Weight

Dolls vary in both height and weight, providing a series of selectable body types. Should probably be restricted to a series of three steps of height (dwarf, normal, tall), and three steps of weight (anorexic, normal, obese).

### Hair Style/Colour

Probably going to go for five unique types of hair style. Repaletting hair should be trivial, so don't worry about hair colour as long as the greyscale model of the hair style is amenable to two to three shades of a particular colour. 

### Age

Dolls will have various age steps; these age steps will require different models for the player character as well.

### Sex and Gender Identity

"Transgender" seems to be a big thing lately, so shove in gender variance. Dolls can be male or female and have five modes of gender expression ranging from fully feminine to undifferentiated to fully masculine. Gender expression may be better represented as part of personality.

### Clothing

Clothing will be the most expensive part of providing each model, since clothing will need to fit height, weight, age, and gender metrics. Clothing can be repaletted as well to provide additional colours from the same sprite.

The type of clothing a doll is willing to wear depends on its personality and its traits. For example, normal male/female dolls will wear clothes congruent with their sex, while gender-variant dolls will be more willing to crossdress. Fat dolls will only wear clothes that can fit them. Dolls who are more creative are more likely to want "alternative" style fashion.

## Personality

Personality determines how the doll will interact with the world around it, what will be easier and harder for the doll, and what other types of dolls they best interact with. 

When objects broadcast what they offer to an NPC or inactive player character, these dimensions of personality are used to determine which broadcast the NPC should honour relative to its base needs. Each personality element ranges from 1 to 5, 5 being the maximum.

### Laziness

This range determines how lazy a doll is. Laziness makes a doll more likely not to exercise, but also makes a doll go to great lengths to avoid doing mundane or routine tasks (in effect, giving "free" creativity). 

Obese individuals are more likely to be lazier. Younger dolls are universally lazy, and lose one to two laziness points as they grow older.

### Logicality

This range determines whether or not a doll is logical, analytical, and mathematical as opposed to emotional and creative. 

Male sex/masculine gender variance is more likely to be logical and creative, whereas female sex/feminine gender variance is more likely to be creative and emotional. Younger ages are less logical, and logicality increases by one to two points as dolls grow older.

### Extraversion

Extraversion describes how much this doll craves interaction with other dolls. Dolls with higher extraversion will grow lonelier quickly, while dolls who are more introverted will grow annoyed with repeat social interaction.

Female sex/female gender variance is slightly more likely to have high extraversion.

### Niceness

Niceness determines how nice a doll is to other dolls. 

This trait is unaffected by any intrinsic trait or other personality element.