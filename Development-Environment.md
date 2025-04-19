# Setting up Your Development Environment
To develop plugins for ComicRack CE, you'll need to set up an environment that supports IronPython and .NET Framework 4.7.

## Prerequisites
- Windows 10 or newer
- ComicRack CE installed (from the official GitHub releases)
- .NET Framework 4.7 (already required by ComicRack CE)
- [IronPython 2.7.10](https://github.com/IronLanguages/ironpython2/releases)
- A text editor or IDE (Visual Studio recommended)

## Recommended Tools
### Visual Studio (Community Edition)
- Install Visual Studio 2019 or 2022
- Add the ".NET desktop development" workload
- Optional: Add "Python development" for syntax support

### Alternative Editors
- Visual Studio Code + Python extension (for editing only)
- Notepad++ with syntax highlighting

## Folder Structure
Your plugin `.py` files should be placed in:
```
%AppData%\ComicRack\Scripts\Plugins
```
You may also use `.dll` compiled plugins in:
```
%ProgramFiles%\ComicRack\Plugins
```

## Debugging Tips
- Use `print()` statements for output in the log (see ComicRack's log window)
- If your script has syntax errors, ComicRack will log them when the plugin loads
- Reload the script using the context menu or by restarting ComicRack
- Use the `#@Debug` header to include extra logging info if supported

## Optional: Plugin Reload Without Restart
You can right-click in the comic browser or book view and re-run your script from the context menu if registered properly.
