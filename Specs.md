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
* *rcup*, *rcdn* and *lsrc* have the same behavior
  * Currently, if a `-d` option is given, it overrides the values in RCRC
  * The default value is appended to the list.

mkrc
====

mkrc registers files in your dotfiles directory. The first in the list is used (check §"dotfiles location" above)

Workflow
-------

* Get specific options (includes reading `rcrc` file)
* Identify all files to handle (wildcards from commandline)
  * Automatically exclude files which are a symlink or located in a symlinked directory below `$HOME`
* Loop to 
  * create the path
  * move the file there (without dot)
  * install back with `rcup`

appendix
--------

* FIXME: mkrc builds all args for -S and -u => Move to one loop on files, and generate shorter commands to update, pushing symlink and undotted params to install_args

rcup
====

 rcup updates `$HOME` with files from your dotfiles directories.

worfklow
--------

* Get specific options (includes reading `rcrc` file)
* Trigger `pre up` hooks
* Use `lsrc` to list all files (origin and dest)
* Loop on all files
  * if file exists, try to replace it
  * else link it
* Trigger `post up` hooks

appendix
--------

FIXME: sample usage of hooks

rcdn
====



lsrc
====

