I have established a protocol for extending and supplementing `pwb` features through Bash code.  I haven't seen anything else like this, so this page describes how it works for the purposes of getting opinions.

The `pwb` builtin is not a complete design tool.  It is intended to perform certain actions that are hard to implement in Bash script.  I have been creating a small library of Bash script fragments that fill the gap between what `pwb` does and what is needed for a useful application.

I am calling them _scriptlets_ because they are Bash script code, but not executable.  They are designed to be _sourced_ (included with a source script command) in other projects.  Each scriptlet contains a function with the same name as the scriptlet.  Functions that support the scriptlet function are often nested within the function to minimize the possibility of name collisions.

The scriptlets are installed in `/usr/local/lib/pwb_sources`.  There is a script likewise named _pwb_sources_ that is used in project scripts to source the scriptlets in the project.

## Example:
~~~sh
#!/usr/bin/env bash
enable pwb
source <( pwb_sources pwb_exit_on_error pwb_show_message )
~~~include the named scriptlets
The script fragment shows how scriptlets are sourced into a project.  `pwb_sources` will generate code that will load the named scriptlets if the functions they host have not yet been loaded.  This allows scriptlets to be interdependent without sourcing multiple copies of functions.

