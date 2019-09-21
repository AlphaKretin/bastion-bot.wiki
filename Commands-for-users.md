# Commands for users

Many commands support __language selection__. Where relevant, the format is "Card search, input language, output language". For example, "Pot of Greed,en,ja" will search for an English card name close to "Pot of Greed", then return the details in Japanese.

## Card search
### Embed view
### Mobile view
### Mobile view without image
### id
### stats
### effect

## Finding cards
These commands use a __filter system__. After the main argument, put a "|", then a number of options such as "type" or "attribute", separated by spaces. You can combine multiple options with "+" for AND, "/" for OR and "!" for NOT. For example `.search |type:synchro+tuner/xyz+!pendulum attribute:dark` will match Synchro Tuner monsters, or non-Pendulum Xyz monsters, that are DARK. For more details, see `ygo-data` documentation (yet to be written).
### .randcard
### .matches
### .search
### .md
### .mp

## Reference
### .link
### .rulings
### .yugi

## Misc
### .trivia
### .deck
### .ping

## Bastion help
### .help
### .commands