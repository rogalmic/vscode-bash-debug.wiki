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

## 0.2.0 or later
- Arguments with white-spaces; `arg: ["--opt", "some file name with spaces.txt"]`
- Show local variables in *VARIABLES* view
- Debug interactive scripts (#37) (c.f. "External Terminal/Console" and "Integrated Terminal/Console" configurations in vscode-python)
- Pass environment variables (c.f. `env` attribute in vscode-python)
- Quick debug a opening file, without workspace or without `launch.json` (c.f. [mock-debug](https://github.com/Microsoft/vscode-mock-debug/blob/master/src/extension.ts#L49))
- investigate usage of https://github.com/conventional-changelog/standard-version, or https://github.com/semantic-release/semantic-release 

