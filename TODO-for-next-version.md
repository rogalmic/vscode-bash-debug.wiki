## 0.1.1 (Released)
- [x] Step into (F11) `source <path>`
- [x] Step into (F11) functions defined in `source`d scripts (needs verification)
- Update README.md 
  - [x] Update GIF animation
  - [x] Info about non-interactive scripting only
  - [x] Check if displaying GIF works correctly when vsix installed
- Test
  - [x] Windows Wow6432
  - [x] Windows native
  - [x] Linux (Ubuntu 17.10)
  - [x] macOS
- Update CHANGELOG.md
  - [x] new launch parameters
  - [x] deprecated parameters
- Update CONTRIBUTING.md
  - [x] info about CI
  - [x] change name to [CONTRIBUTING.md](https://blog.github.com/2012-09-17-contributing-guidelines/)
- [x] macOS: add validation of avoid use of [proctools](http://proctools.sourceforge.net/)' `pkill` (modify `validatePath()`)

## 0.2.0
- [x] Fix for space in cwd folder path + other paths
- [x] Fix for automatic configuration when selected to enter script manually
- [x] investigate usage of https://github.com/conventional-changelog/standard-version, or https://github.com/semantic-release/semantic-release 

## 0.3.0 
- [x] Review travis config and [standarize release tag](https://github.com/rogalmic/vscode-bash-debug/commit/9c879020a637f4c08fcf796a2c30f0995865dbe2)
- [x] Arguments with white-spaces; `arg: ["--opt", "some file name with spaces.txt"]` (is this done?)
- [x] Debug interactive scripts (#37) (c.f. "External Terminal/Console" and "Integrated Terminal/Console" configurations in vscode-python)
- [x] Download proper version of bashdb scripts and use it without installation (if possible), see Omnisharp download in Csharp plugin
- [x] Fix pause functionality
- [x] Remove polling (responsivity factor)
- [x] Support for [conditional breakpoints](http://bashdb.sourceforge.net/bashdb.html#Set-Breaks) 

## 0.4.0 or later
- [ ] Document pathBash properly (wsl case)
- [ ] Show local variables in *VARIABLES* view
- [ ] Pass environment variables (c.f. `env` attribute in vscode-python) (#100)
- [ ] Quick debug a opening file, without workspace or without `launch.json` (c.f. [mock-debug](https://github.com/Microsoft/vscode-mock-debug/blob/master/src/extension.ts#L49))
- [ ] Investigate support `msys2` in Windows as a secondary solution to WSL (#99)
- [ ] Investigate docker support via 2 ssh channels (script, debugger) (#101)
