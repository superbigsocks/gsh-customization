# GSH customization

This independent repository contains declarative themes and screensaver presets.
Keep it alongside `gsh-core` and `gsh-config`. Edit or add `.ini` files, then point
`gsh-config\shell.ini` at them and run `reload` in GSH. No recompilation is needed.
For a temporary selection, use `theme <file>` or `saver <file>` inside GSH.

## Themes

`themes\midnight.ini`, `themes\amber.ini` and `themes\paper.ini` are included.
Each color is exactly six hexadecimal RGB digits, optionally prefixed by `#`:

```ini
background=#101218
foreground=#e6e6e6
```

Omitted colors use midnight defaults. RGB palette control works best with
Windows Console Host; Windows Terminal can override host palette settings.

## Screensavers

`screensavers\bounce.ini` and `screensavers\stars.ini` are included:

```ini
style=bounce
message=GSH
frame_ms=80
color=10
```

`style` is `bounce` or `stars`; `frame_ms` is 16-1000; `color` is a Windows console
palette index 1-15 (0 is the theme background, 7 is the theme foreground).
`message` must be nonempty and at most 127 bytes; it is used by `bounce`, while
`stars` draws a star field. Missing values use `bounce`, `GSH`, 80 ms and color 10.

Files use `key=value`; whitespace around keys/values is trimmed. Blank lines
and full-line `#`/`;` comments are allowed. There are no sections, inline comments,
quoted values, executable plugins or scripts. Unknown/duplicate keys are errors.
Use the active Windows code page for non-ASCII text.
