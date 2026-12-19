# cachyos-noctalia-settings

CachyOS defaults for Noctalia Shell and Noctalia Greeter. Install `noctalia`,
`noctalia-greeter` and `cachyos-wallpapers` alongside the desktop preset.

## Shell profiles

[config.toml](etc/skel/.config/noctalia/config.toml) loads the shared
[shell settings](etc/skel/.config/noctalia/config/shell.toml) for the polkit
agent, session menu and screenshots. It then selects a profile using the
session environment supplied by the compositor.

| CACHYOS_NOCTALIA_PROFILE | Profile | Appearance |
| --- | --- | --- |
| Unset | [Default](etc/skel/.config/noctalia/config/desktop.toml) | Right bar and [Apathy](etc/skel/.config/noctalia/palettes/apathy.json) |
| `umbriel` | [Umbriel](etc/skel/.config/noctalia/config/umbriel/desktop.toml) | Floating top bar, smart dock and wallpaper colors |

[btop](etc/skel/.config/btop/btop.conf) uses the generated Noctalia theme from its first launch.

Each profile includes its own bar, widgets, wallpaper and theme. Umbriel
sets the variable for its session. Leave it unset globally. Existing
`~/.local/state/noctalia/settings.toml` values take precedence over both.

From this checkout, validate both presets with Noctalia 5.8 or later.

```sh
env -u CACHYOS_NOCTALIA_PROFILE noctalia config validate etc/skel/.config/noctalia
CACHYOS_NOCTALIA_PROFILE=umbriel noctalia config validate etc/skel/.config/noctalia
```

## Screenshots

Both profiles open screenshots in Noctalia’s built-in editor. **Done** copies
the result to the clipboard. **Save** also writes a file to your Pictures
folder. Use the image action in clipboard history to reopen the editor.

## Greeter

[config.toml](usr/share/noctalia-greeter/config.toml) starts the greeter via
greetd. The [generic appearance](var/lib/noctalia-greeter/greeter.toml) is
the default. For the Umbriel edition, install the
[Umbriel preset](usr/share/noctalia-greeter/umbriel.toml) as
`/var/lib/noctalia-greeter/greeter.toml` instead. It selects Umbriel and
uses a fixed palette so the login screen is independent of user settings.
