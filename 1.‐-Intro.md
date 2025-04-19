# What is a Plugin in ComicRack CE?
A **plugin** in ComicRack CE is a small program written in **IronPython** that extends or customizes the behavior of the ComicRack application. It allows users to:
- Automate tasks
- Enhance the user interface
- Process metadata
- Integrate with external tools or APIs
- Create new menu entries or overlays

Plugins give power users and developers the ability to **go beyond the built-in features** of ComicRack CE.

## What can a plugin do?
Here are some examples of what you can achieve with plugins:
- Batch rename or reorganize comic files
- Translate summary or metadata fields
- Automatically fetch missing data from online sources
- Generate reading lists based on tags or properties
- Add extra UI functionality (like overlays or context menu options)
- Sync data with external services (e.g., Discord, databases, websites)

## How do plugins work?
Plugins hook into ComicRack’s runtime using predefined **hooks**, such as:
- `Books` — executed for selected comics
- `Startup` — runs when ComicRack starts
- `Shutdown` — runs when ComicRack is closing
- `DrawThumbnailOverlay` — allows drawing on comic thumbnails

They are usually stored as `.py` files in the `Plugins` folder and follow specific conventions using **script headers**, like:
```python#@Hook Books#@Name Translate Summary#@Description Translates the summary field to English```
## Why ComicRack CE supports plugins
ComicRack CE was designed to be **user-extensible**. The plugin system empowers users to shape their reading environment, automate complex workflows, and integrate ComicRack into larger ecosystems (e.g., server-based indexing, reading progress sync, etc.).
