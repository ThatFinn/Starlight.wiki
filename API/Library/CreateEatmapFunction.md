`CreateEatmap(this SlimeDefinition def, SlimeEmotions.Emotion driver, float mindrive, IdentifiableType produce, IdentifiableType eat, IdentifiableType becomes)`:
or
`CreateEatmap(this SlimeDefinition def, SlimeEmotions.Emotion driver, float mindrive, IdentifiableType produce, IdentifiableType eat)`:

Creates a Eatmap (`SlimeDiet.EatMapEntry`)

[EXTENTION METHOD AS `SlimeDefinition.CreateEatmap`]

Parameter information:
- `driver` The emotion that drives the slime to eat.
- `mindrive` The minimum drive for the slime to eat this.
- `produce` The produce type. (example, PinkPlort)
- `eat` The identifiable to eat.
- `becomes` What to become on eat (optional)