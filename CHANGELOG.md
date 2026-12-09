# Pet Pantry

## 1.0.6 — Italian translation
- Added Italian interface text and pet dialogue contributed by [Sairiin](https://github.com/Sairiin) ([PR #2](https://github.com/bboymain/PetPantry/pull/2)).
- Added Italian help for the existing feed macro and keybind.

## 1.0.5 — Custom pet frames and macro help
- Find compatible replacement pet unit buttons, including frames created by add-ons after login.
- Restore the frame's own click action when feeding is unavailable or combat starts.
- Added `/pantry feed` to show the secure `/click PetPantryButton LeftButton` macro and the existing keybind fallback.

## 1.0.4 — Performance and more personality
- Avoid rewriting secure click attributes when the current food and binding are unchanged.
- Skip bag scans and click re-arming for item-info, pet portrait, and pet XP-only updates.
- Stop XP animation's per-frame update as soon as it reaches its target.
- Keep hungry-glow pulses running instead of restarting them on every refresh.
- Expand original English pet dialogue across moods, meals, danger, vendors and idle chatter.
- Added performance regression coverage; new lines use English fallback in other locales.

## 1.0.3 — German translation
- Added German interface text and pet dialogue for German WoW clients.
- English remains the main language and fallback for untranslated entries.
- Corrected translation placeholders and gaming terminology.
- Added regression coverage for missing German entries falling back to English.

## 1.0.2 — Translation support
- Moved interface text, warnings, tooltips, and pet dialogue into Locales/enUS.lua.
- Added complete templates for German, French, Spanish (Spain and Latin America), Italian, Portuguese, Russian, Korean, and Simplified/Traditional Chinese.
- Automatically loads overrides for the active client locale; untranslated entries keep English defaults.
- German includes a few starter labels; other new templates initially display English until translated.
- Preserves family-specific sounds and chatter for German pet-family names.
- Added checks across every locale for loading, fallbacks, formatting placeholders, and packaged language files.

## 1.0.1 — WoW Forever compatibility fixes
- Fixed an error when opening a food vendor by using Forever's current merchant item API.
- Restored pet loyalty text and debug snapshots using the current pet API.
- Updated optional emote and group chat sharing to the current chat API.
- Made portrait and keybind disarming in combat use WoW's secure state handler; feeding rearms after combat.
- Keeps existing food priorities, settings, meal counts, and pet dialogue.

## 1.0.0 — first release
- Click your pet portrait (or press a keybind) to feed your pet.
- Food priority list: only foods you list are ever used, top of the list first. Drag food in or use "+ Add food from bags".
- Pet card: portrait, name, mood, loyalty, level, meal count, next meal and an animated XP bar.
- Hungry glow on the pet portrait.
- "Don't feed when Happy" option (with sassy jokes if you try anyway).
- Low food warning and vendor pet-food alert.
- Your pet talks: mood lines, idle chatter, combat lines (low health, death, healed), meal reactions — with species-specific noises and lines.
- Optional sharing of pet lines as an emote or in party/raid chat (off by default).
- Milestone titles at 10 / 50 / 100 / 250 / 500 / 1000 meals.
- Sounds: munch, whimper and milestone fanfare.
- Four themes: Forever, Obsidian, Teal, Crimson.
- Minimap button, movable speech bubble.
