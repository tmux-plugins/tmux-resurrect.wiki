##Respawn Processes

Automatically resurrect programs running within tmux windows.

Only a conservative list of programs is restored by default:<br/>
`vi vim emacs man less more tail top htop irssi`.

--------------------------------------------

### Program Arguments
`.tmux.conf`  allows you to add a line `set -g @resurrect-processes 'arguments...'`, where `...` are arguments formatted in the following ways:

- Space separated :

        set -g @resurrect-processes 'ssh psql mysql sqlite3'

- Programs with arguments should be double quoted:

        set -g @resurrect-processes 'some_program "git log"'

- Start with tilde to restore a program whose process contains target name:

        set -g @resurrect-processes 'irb pry "~rails server" "~rails console"'

- Use `->` to specify a command to be used when restoring a program (useful if
  the default restore command fails ):

        set -g @resurrect-processes 'some_program "grunt->grunt development"'

- Don't restore any programs:

        set -g @resurrect-processes 'false'

- Restore **all** programs (be careful with this!):

        set -g @resurrect-processes ':all:'
        
---------------------------------------------

### Strategy Argument

What programs are running?  There are several strategies for determining that.

    `set -g @resurrect-save-command-strategy 'gdb'`

##### gdb
This is the most accurate way, but only works on linux and requires additional installation.  It can duplicate the exact command that was used as it looks at a bash window's history.  [[Installation Instructions|gdb-Strategy]]

##### pgrep
TODO: description

##### ps
TODO: description