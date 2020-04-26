> DRAFT

All that define rcm behavior
May be included in man pages one day ?

RCM defaults
============

RCRC config file
----------------

The file is not mandatory, but always searched for.

* If `RCRC` variable is set, use the contents as target location for rcrc file.
* Else target location is `$HOME/.rcrc`

If file does not exist at target, consider no file exists.

dotfiles location
-----------------

Locations checked, in order :
- The ones specified with `-d` option on commandline
- The ones specified in RCRC file 
- The last location check is `$HOME/.dotfiles`
