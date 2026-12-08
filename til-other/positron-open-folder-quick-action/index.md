---
title: "How to add an 'Open in Positron' Quick Action for folders on macOS"
date: '2026-12-08'
category: Other
image: thumbnail.jpg
output: html_document
---

While there are various ways of opening a folder in [Positron](https://positron.posit.co/), I wanted to be able to right-click a folder in Finder and open it directly. On macOS, you can do this with an Automator Quick Action!

![](automator.jpg){fig-align="center" width="30%"}

1.  Open Automator and choose "New Document," then "Quick Action".
2.  Set "Workflow receives current" to **files or folders** in **Finder** (you could select just **folders** if that is all you want to apply the action to).
3.  In the search, look for the "Run Shell Script" action and double click.
4. Set "Pass input" to **as arguments**, and paste this in the text box:

```bash
open -a "Positron" "$1"
```

![](automator.png)

4.  Hit {{< kbd Cmd-S >}} and save it as something like "Open in Positron."

Now right-click any folder in Finder and look under "Quick Actions" to find "Open in Positron"! 🎉

![](folder.png){fig-align="center"}

::: callout-warning
This action only opens the folder. When you open a Python project this way, Positron will still [automatically discover](https://positron.posit.co/python-installations.html) a `.venv` at the project root. If your environment lives elsewhere, you may need to select the interpreter yourself.
:::