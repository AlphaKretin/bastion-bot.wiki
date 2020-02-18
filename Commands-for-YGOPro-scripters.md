# Commands for YGOPro scripters
Any user can use these commands, but their intent is to be useful for people scripting cards for YGOPro simulators.
## YGOPro documentation
### .function
Usage: `.f query`

This displays YGOPro functions with a name that matches the query, and their signatures. Results are paginated in groups of 10. Pages can be navigated with reaction buttons or the below commands.
### .constant
Usage: `.c query`

This command works the same way as `.function`, but it instead displays YGOPro constants and their values.

### .param
Usage: `.param query`

This command works the same way as `.function`, but it instead displays YGOPro function parameters (by the name displayed in the `.function results`).
### .desc
Usage `.d#`

This command displays the description for a function, constant or parameter in the list of results from a search. This command is recognised when a message is edited so you can view multiple results without clutter.
### .page
Usage: `.p#`

This command changes the page of search results for functions, constants and parameters to the given number. This command is recognised when a message is edited so you can view multiple results without clutter.
## Misc
### .script
### .set
### .counter
### .strings
### .dbfind