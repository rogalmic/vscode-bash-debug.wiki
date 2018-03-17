bash-debug uses system command `pkill` to cleanup processes for debugging.

If bash-debug detects that the path to `pkill` is `/usr/local/bin/pkill`, `/usr/bin/pkill` ([included since Mac OS X 10.8](https://unix.stackexchange.com/a/100759/231543)) will be used instead. `/usr/local/bin/pkill` is probably provided by [proctools](proctools.sourceforge.net), installed via Homebrew or MacPorts, [causing crash of vscode](https://github.com/rogalmic/vscode-bash-debug/issues/38) due to [its bug](https://sourceforge.net/p/proctools/bugs/1/).

If you really want to use `/usr/local/bin/pkill`, specify it explicitly in `launch.json`: `pathPkill: "/usr/local/bin/pkill`
