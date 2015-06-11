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

## Personality

Personality determines how the doll will act unattended. When objects broadcast what they offer to an NPC or inactive player character, these dimensions of personality are used to determine which broadcast the NPC should honour relative to its base needs. Each personality element ranges from 1 to 5, 5 being the maximum.

### Lazy:Active

This range determines how lazy a doll is. Laziness makes a doll more likely not to exercise, but also makes a doll go to great lengths to avoid doing mundane or routine tasks (in effect, giving "free" creativity). 

### Logical:Creative

This range determines whether or not a doll is logical, analytical, and mathematical as opposed to emotional and creative. 

Male dolls and dolls with masculine gender variance are more likely to be logical and creative, whereas female dolls and dolls with feminine gender variance are more likely to be creative and emotional.