# AGENTS.md

Rozszerzenie GNOME Shell (GJS, ESM, GNOME 45-51) sterujące klientem Twingate z górnego panelu. Wydane na extensions.gnome.org (EGO).

## Komendy
- `node --check extension.js && node --check prefs.js` (tylko składnia).
- `glib-compile-schemas schemas/` po zmianie schematu XML (`gschemas.compiled` jest w gicie).
- Brak testów i lintu. Brak sieci: nie instaluj paczek.

## Reguły
- Kod, komentarze i logi po angielsku; README po angielsku. Komentarze tylko "dlaczego".
- Nic w konstruktorze ani przy imporcie: wszystko w `enable()`, sprzątanie w `disable()` (timery, sygnały, `Gio.Cancellable`). Bez flag `_destroyed` / `_enabled`.
- Root tylko przez `pkexec`, nigdy `sudo`. Argv jako literalna tablica, bez składania z GSettings; adresy waliduj przed użyciem.
- `extension.js` nie importuje `Gtk`/`Gdk`/`Adw`; `prefs.js` nie importuje `St`/`Clutter`/`Meta`/`Shell`.
- Bez zbędnych `?.`, `typeof`, `??` ani `catch` na kodzie, który nie rzuca.
- Nie zmieniaj `version` w `metadata.json`. Nie commituj `WYJASNIENIE.md`, `TODO.md`, `zip/`.
- Nie commituj, nie pushuj, nie buduj paczek (robi Claude).

## Ścieżki
`extension.js`, `prefs.js`, `schemas/`, `stylesheet.css`, `metadata.json`.
