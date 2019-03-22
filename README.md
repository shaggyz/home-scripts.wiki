# My unix configuration files.

This repository contains all the unix configuration files that I can share between platform/devices. The README file file was omitted, since I don't like the idea of having a README file all the time in my home folder.

## How to use it?

Before anything, make a backup of your local configuration files. Then, clone this repository directly in your home folder. Currently only these platforms are supported: _GNU/linux_, _macOS/OSX_ and _FreeBSD_.

> Optionally, you can fork this repository and remove the things that you don't use/want.

## Configuration notes:

### vim

After install for first time, you need to run `:PlugInstall`. The default `leader` key is `\`.

- Move to previous buffer: <Shift+h>
- Move to next buffer: <Shift+l>
- Close unmodified buffer: <Shift+w>
- Toggle NerdTREE: <Ctrl+n>
- Markdown preview: <leader>mp
- JSON format: <leader>jsf
- Clear highlighted selections: <Ctrl-c><Ctrl-c>
- Open the current file in NerdTREE: <leader>r
- Close all the buffers, except the active one: <leader>ca

#### Vim python-autocomplete

- Completion `<C-Space>`
- Goto assignments `<leader>g` (typical goto function)
- Goto definitions `<leader>d` (follow identifier as far as possible, includes imports and statements)
- Show Documentation/Pydoc `K` (shows a popup with assignments)
- Renaming `<leader>r`
- Usages `<leader>n` (shows all the usages of a name)
- Open module, e.g. :Pyimport os (opens the os module)
