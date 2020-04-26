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
- The last location check is the default, currently `$HOME/.dotfiles`

* *mkrc*
  * Currently, in mkrc, we get the first defined path, even if it doesn't exist. It will be created if not available (and if permissions allow it).
  * In `fix_mkrc_doc_206` branch, we stop at the first existing directory, and abort if none found
* *rcup* and *lsrc* have the same behavior
  * Currently, if a `-d` option is given, it overrides the values in RCRC
  * The default value is appended to the list.

