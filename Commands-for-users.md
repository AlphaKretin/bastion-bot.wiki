# Commands for users

Bastion's prefix, the character at the start of commands that makes sure it doesn't try to respond to normal messages, is configurable by server admins. This readme assumes the default of `.`. Any command that outputs a Discord Rich Embed has a plain text option for the convenience of mobile users, available by placing `.m` after the command, for example `.stats.m cardSearch`.

Many commands support __language selection__. Where relevant, the format is `cardName,inputLanguage,outputLanguage`. For example, "Pot of Greed,en,ja" will search for an English card name close to "Pot of Greed", then return the details in Japanese. You can also use a card's ID instead of the name. When a command's usage notes say `cardSearch`, that refers to this.

## Card search
All 3 of these commands search for a card, and display a profile with detailed information about them, including their name and effect, the type of card, any monster stats, the card's ID in YGOPro (which is also usually their passcode), and its banlist status in each region (including stating in which regions its legal at all).
### Embed view
Usage: `{cardSearch}`

This displays the card profile in a Discord Rich Embed, with the card name as the title, card text as a separate field with a proper heading, the ID in the footer, and the card image as a thumbnail. This is considered the preferred option. For cards with multiple artworks, the image displayed for a search by name is the default one, corresponding to the ID which is its official passcode. You can choose which artwork appears by searching by ID. 

### Mobile view
Usage: `<cardSearch>`

This displays the card profile with inline text, using markdown bold and underline for headings and the like. The card image is uploaded to Discord immediately before the profile is posted, so it appears above. This option allows a user to highlight and copy any part of the text, which is not very well supported on some of the Discord mobile apps. For cards with multiple artworks, a collage of all artworks is displayed. Note that this can take some time and will result in a slow response. 

### Mobile view without image
Usage: `[cardSearch]`

This displays the card profile in the same way as the mobile view but does not post an image. This option exists to reduce chat clutter and increase response speed.

### id
Usage: `.id cardSearch`

This simply displays the card's name and ID. This is mostly useful for YGOPro-related purposes but is listed as a general-purpose command just in case.

### stats
Usage: `.stats cardSearch`

This displays the card's stats, i.e. the profile without the card text.
### effect
Usage: `.effect cardSearch`

This displays only the card's effect text, without other stats.

## Finding cards
These commands use a __filter system__. A filter consists of a number of options such as "type:spell" or "attribute:dark", separated by spaces. You can combine multiple options with "+" for AND, "/" for OR and "!" for NOT. For example `.search destroy|type:synchro+tuner/xyz+!pendulum attribute:dark` will match Synchro Tuner monsters, or non-Pendulum Xyz monsters, that are DARK, with "destroy" in the text. For more details, see `ygo-data` documentation (yet to be written). When a command's usage notes say `filter`, that refers to this.

### .randcard
Usage: `.randcard filter`

This displays the card profile of a single random card that matches the filter. With no filter, it will display any random card.
### .matches
### .search
### .md
### .mp

## Reference
### .link
### .rulings
### .yugi
Usage: `.yugi query`
This searches the [Yugipedia](https://yugipedia.com/wiki/Yugipedia) Yu-Gi-Oh! wiki for 
a page, using their search engine, and returns the link. Note that this is not limited to card pages, and also follows redirects.
## Misc
### .trivia
### .deck
### .ping
Usage: `.ping`

This returns a simple message, to confirm the bot is online, as well as a measure of its latency.

## Bastion help
### .help
### .commands