Key Router 4 (BETA)
=======================

BETA - BEST EFFORT, NO GUARANTEES. Make a save before installing. The Move feature edits other
mods' config files; every change is written to KeyRouter.log so it can be undone by hand.

Targets: Skyrim AE 1.6.1170 (the only version tested). Should work on other 1.6.x and 1.7.x
  versions (untested). Not for SE 1.5.x or VR: key routing refuses to install there.
Requires: SKSE, Address Library for SKSE Plugins.
Optional: SKSE Menu Framework (keyboard map and in-game settings).
Source: https://github.com/Tonycubed2/keyrouter
License: Key Router's code is MIT. The DLL links CommonLibSSE NG (GPL-3.0-or-later with
  exceptions), so the DLL as a whole is GPL-3.0-or-later; see KeyRouter_THIRD-PARTY-NOTICES.txt.

What it does
  When you press a key that two or more mods want, the press is held back from all of them and
  a small window lists those mods plus "Nobody". The mod you click gets the press; the others
  never see it. No mod is favored. Unless you tell it to remember, the window comes back on every
  press of that key; to make it stop for good, change the key in one of the named mods (the
  keyboard map below can do that for most DLL mods).

  Remember my choice: the window has a "Remember my choice: OFF" button. Click it to switch it ON
  (the window reopens), then pick a mod or Nobody. From then on that key goes straight to your pick
  whenever those mods want it, without asking. If the mods on that key change later (a mod added
  or removed), your pick still holds as long as the mod you picked still wants the key; Nobody
  still holds as long as no new mod joined. Otherwise it asks again.
  Choices are saved in Data\SKSE\Plugins\KeyRouter_Choices.ini (under MO2 the file lands in the
  overwrite folder). Delete a line there to be asked again.

  The window is the game's own message box, so it works with the mouse and keyboard and with
  ENB, DXVK, ReShade and upscalers (nothing is drawn on top of the game). The game is not paused
  by Key Router itself; with Skyrim Souls RE handling MessageBoxMenu, the world keeps running
  while the window is open. Without Skyrim Souls RE the vanilla message box pauses.

Who counts as wanting a key
  1. Papyrus mods (MCM hotkeys and any script using RegisterForKey): found live, every press.
     SKSE's key listener is run first with its Papyrus events held back, so Key Router sees
     exactly which scripts would get OnKeyDown for that key. Named by their plugin (.esp/.esl).
  2. SKSE DLL mods: their config files are read at game start (Data\SKSE\Plugins\<Name>.ini,
     .toml, .json, a <Name> folder there, and MCM Helper settings). Every hotkey found is in the
     log; wrong or missing ones can be corrected in KeyRouter.ini [DllKeys].
     Left and Right Alt/Ctrl/Shift are separate keys in combos; plain Alt/Ctrl/Shift in a
     config file means either side.
  3. Skyrim's own controls: read from the game's live control map, so key remapping mods
     (custom controlmap.txt, ControlMap_Custom.txt, mods that free up keys) are taken into
     account automatically.

How the picked mod gets the press
  - Papyrus mods: the held OnKeyDown/OnKeyUp events are sent to that mod's scripts only.
  - DLL mods using the game's input events: each listener is given only the events it is
    allowed to see during each frame, and the press is replayed to the picked one.
  - Mods that plug a handler into the game's own MenuControls or PlayerControls lists (Dragon's
    Eye Minimap does): the game skips a handler whose enabled byte is 0, so for an event a
    handler must not see, that byte is cleared for that one event and restored right after.
  - DLL mods that read the keyboard themselves (GetAsyncKeyState, GetKeyState,
    GetKeyboardState, DirectInput): those calls are hooked in each DLL that has a known
    hotkey; while a key is held back they read it as up, and the picked DLL reads it as down.
  - Skyrim's own controls: the press is replayed to the game's control handler, and scripts
    listening with OnControlDown/OnControlUp get it too.
  If you are still holding the key when you click, the picked mod gets the rest of that hold
  and the release. If you already let go, it gets a short tap (SyntheticPressMs, 50 ms).

Kill switch
  Hold K for 10 seconds while Skyrim is the active window and Skyrim is ended at once, even when
  it is frozen. One beep 3 seconds before the end. Key, time and on/off are in KeyRouter.ini
  [KillSwitch]. Meant for remote play (Moonlight/Sunshine) where Task Manager is out of reach.
  It works even with Enabled=0 in [General].

Limits
  - A DLL whose hotkey is in a file Key Router cannot read, or set only in code, is not known
    until you add it under [DllKeys].
  - A DLL that reads the game's own keyboard state directly (not through input events or the
    Windows/DirectInput calls above) cannot be held back.
  - Holding a key down for a "hold" action (sprint, charge) works only if you keep holding it
    while you click.
  - Gamepad buttons are not checked.

Install: with your mod manager. Files (all in Data\SKSE\Plugins):
  KeyRouter.dll, KeyRouter.pdb, KeyRouter.ini (all settings, with explanations),
  KeyRouter_README.txt (this file), and the license files: KeyRouter_THIRD-PARTY-NOTICES.txt,
  KeyRouter_GPL-3.0.txt, KeyRouter_CommonLibSSE-NG-EXCEPTIONS.txt
Building from source: see README.md at https://github.com/Tonycubed2/keyrouter

Log: Documents\My Games\Skyrim Special Edition\SKSE\KeyRouter.log

KEYBOARD MAP (1.2.0)
--------------------
Hold Backspace for 10 seconds (Skyrim must be the active window) and a map of a 104-key
keyboard plus the mouse buttons and a G1-G9 row opens (G-keys: set G1-G9 to F13-F21 in G Hub or iCUE). The game is paused while it is open.

  green  = no mod uses the key
  orange = one mod uses it
  yellow = two or more use it, but all except one are listed in [PassiveMods] (no conflict)
  red    = two or more use it and they conflict
  blue corner = a remembered choice exists for that key (KeyRouter_Choices.ini)

Mouse wheel zooms around the pointer, left-drag moves the map, a click shows every mod using
that key in the panel at the bottom, "Fit" resets the view.
Zoomed in far enough, each key lists the mods using it (cut to fit). Hover a key for the
full list, with where each bind came from. Key combos (Ctrl+L and so on) are listed on the
key but do not change its color. Esc or "Close" closes the map.

The map is built when it opens, from the same data the popup uses: Papyrus registrations
(asked of the game's script system key by key), DLL configs, and the game's controls.
Needs SKSE Menu Framework (Nexus 120352). Without it, Key Router works but has no map.
Settings: [KeyboardMap] Enabled / Key / HoldSeconds in KeyRouter.ini.

IN-GAME SETTINGS (1.2.0)
------------------------
With SKSE Menu Framework, open its menu (F1 by default) and go to Key Router. Three pages:

  Settings            Every KeyRouter.ini option. A change applies at once and is written to
                      KeyRouter.ini right away (comments in the file are kept). A few options
                      only take effect after restarting Skyrim; the page says which ones when
                      you change them: key routing on/off, reading DLL config files, the two
                      "watch DLLs" options, the DLL config part of mouse buttons, and the DLL
                      hotkey corrections. The kill switch and keyboard map keys can be typed or
                      set with "Press a key...".
  Remembered choices  Every "Remember my choice" answer, with Forget and Forget all.
  Keyboard map        Opens the keyboard map.

Key Router does not check key presses while an SKSE Menu Framework window is open (its menu,
the keyboard map), the same as in Skyrim's own menus, unless "Also check while menus are open"
is on.
With key routing off, the settings page and the keyboard map still work, but the map cannot
show script (Papyrus) hotkeys, because finding them needs the routing hooks.

PICKING THE WINNER FROM THE MAP (1.6.4)
---------------------------------------
Double-click a key on the keyboard map: a small menu lists the mods that want that key during
play (the same list the conflict window would show), plus Nobody. Pick one and that key goes
straight to it in game, with no window; Nobody means no mod gets it. It is saved exactly like
"Remember my choice", so it also shows on the Remembered choices page, and it keeps working when
mods on that key are added or removed, as long as the mod you picked still wants it. When a
choice is already saved, the menu marks it and offers "Forget: ask me each time". A key that
only one mod uses has nothing to pick.

FIXING CONFLICTS FROM THE MAP (1.3.0)
-------------------------------------
Click a key on the keyboard map: the panel at the bottom lists every mod that uses it and how
each one can be changed:

  DLL mod with a config file   "iToggleKey in UnsearchedCorpsesIndicator.ini" and a Move... button.
                               Click Move..., press the new key, and Key Router rewrites that line
                               in the mod's file (only the key; Shift/Ctrl/Alt in the same setting
                               stay). If the new key is already used, it asks first. The mod reads
                               its file when the game starts: restart Skyrim to use the new key.
                               Until then the map shows it on the new key, "after restart".
                               For MCM Helper settings the change goes to the player's own file
                               (Data\MCM\Settings\<mod>.ini), which wins over the mod's defaults.
                               Keys written as names (not numbers) are not rewritten, because every
                               mod spells key names its own way: change those by hand.
  Script mod (ESP/ESL)         "change it in this mod's MCM menu" when the mod has an MCM menu
                               (a quest script that extends SKI_ConfigBase), else "the key is set
                               in the mod's scripts".
  Skyrim's own control         change it in the game's Controls settings.

The change is made in the mod's own file. Updating or reinstalling that mod can bring its old
key back; move it again then. Every change is written to KeyRouter.log (old and new line).
Each time the map opens, KeyRouter.log gets one [map] line per used key.

1.4.0
-----
- Keyboard map: switchable US (ANSI, 104 keys) or UK (ISO, 105 keys) layout. Use the Layout
  button on the map, the Keyboard map section of the settings page, or Layout=US / UK in
  [KeyboardMap]. The UK map has the tall Enter, the # key, the extra \ key next to Left Shift
  and UK labels (AltGr, #).
- The extra ISO key (scan code 0x56, between Left Shift and Z) is now known everywhere: it shows on
  the map, DLL config files that use it are read, and it can be used as a key name ("ISO \").
- Key routing now installs only on Anniversary Edition (1.6 and newer, including 1.7.x). On SE
  1.5.x the function Key Router hooks has a different Address Library ID, so it refuses instead of
  risking a wrong hook (KeyRouter.log says so).

1.5.0
-----
- Hotkeys kept in Data\Interface\<dll name>\ are now found. Modex keeps its menu key there
  (Interface\Modex\user\settings.json, "Open Menu Keybind", default Delete), so Delete was
  missed before. Settings named "...Modifier" are read as the Shift/Ctrl/Alt held with that
  mod's keys. Theme folders are skipped (their color lists are not keys). Move works there too.
- Early input hook: some mods (Modex among them) read every key in the game's input poll,
  before the function Key Router hooks, so Key Router could not hold a key back from them.
  Key Router now also hooks that call (PollInputDevices +0x7B), after every plugin has loaded,
  so it runs in front of them: a key in conflict is kept from them until you pick, and they get
  it when you pick them. The mods found reading input there are listed in KeyRouter.log.

1.5.1
-----
- Settings in a [Hotkeys] / [Keybinds] / [Shortcuts] / [Keys] section are now read even when
  their names do not say "key". SkyrimUpscaler's toggles were missed this way
  ([Hotkeys] mTogglePDFrameWarp = NumpadAdd), so its Num + conflict with CHIM was not shown.
- Key names "NumpadAdd", "NumpadSubtract", "NumpadMultiply", "NumpadDivide", "NumpadDecimal"
  are understood.
- KeyRouter.log now names the mod the early input hook was installed in front of.

1.5.2
-----
- DLL mods that read the keyboard themselves every frame (GetAsyncKeyState and friends; for
  example SkyrimUpscaler, which polls its hotkeys this way) could see a key in the moment
  between the key going down and Key Router's next input frame, and act on a press Key Router
  then held back (End opened SkyrimUpscaler's menu even when the press went to another mod).
  Now such a DLL sees its own hotkeys as up until Key Router has looked at the press (at most
  0.15 s), then gets them or not as decided.

1.5.3
-----
- Window gate: some DLL mods take their hotkeys from the game window's key messages
  (WM_KEYDOWN) instead of the game's input. SkyrimUpscaler does: its window procedure checks
  every key message against its hotkeys (End opens its menu). Key Router could not keep a key
  from it, so End opened its menu even when the press went to another mod. Key Router now sits in
  front of it on the game window: for a key a DLL mod wants, the message waits until Key Router
  has decided about the press, then goes through (the pick was that mod) or is dropped (the pick
  was a script, the game or nobody). Skyrim reads the keyboard through DirectInput, so the game
  itself does not need these messages during play. KeyRouter.log names the mod the gate sits in
  front of. Part of PollHooks.

5
-
- Keyboard map: new G-KEYS row (G1 to G9) under the keyboard. Skyrim only sees a G-key when the
  keyboard software sends a normal key for it: in Logitech G Hub (or Corsair iCUE) assign G1 to F13,
  G2 to F14 and so on up to G9 to F21. The map then shows which mods use each G-key, the same as
  any other key, and conflicts on them are routed like any other key.
- F13 to F24 are now known everywhere: mod config files that use them are read, and they can be
  used as key names ("F13" ... "F24"). Scan codes: F13-F15 = 100-102, F16-F23 = 103-110, F24 = 118.

4
-
- More Informative Console is now a passive mod in the INI that comes with Key Router: its keys
  only work while the console is open, so it no longer counts as a conflict.
- Snapshot is a passive mod too: its key (L) has to be held 8 seconds; a normal press does nothing.
- Keyboard map, Move: KeyRouter.log now records every step (waiting for the new key, the key taken,
  done or failed and why). When Move is cancelled before a key was taken, the log says which key
  was already held down when Move started and which pressed key had no DirectX code, if any.

3
-
- Fixed: keys typed into an SKSE Menu Framework (F1) text box reached the game. Typing "I" opened
  the inventory, "T" the wait menu, and other hotkeys fired. Key Router sent its own copy of each key
  frame, which brought back the keys SKSE Menu Framework had taken out while its window was open.
  Keys any mod takes out of the frame now stay out. Keys Key Router holds back itself, and presses it
  replays after you pick a mod, work as before.

1.6.8
-----
- Quick conflict window: the right-click that makes a mod the default (added in 1.6.6) did not
  work in game. SKSE Menu Framework did not pass the right mouse button on to the list, and it
  did not pass the click on Yes or No on to those buttons either, so nothing happened. Key Router
  now reads both clicks from the game's input itself, the same way it already reads Enter and
  the wheel: a right-click on a line asks "Are you sure you want to make <mod> the default for
  <key>?", and a click on Yes or No answers it. KeyRouter.log notes the right-click and a No.
- Diagnostics (Diagnostics=1 only): KeyRouter.log now says when a key press or mouse button was
  taken out of the input by a mod that reads input before the game hands it out, and, for a key
  that goes to SKSE Menu Framework, whether it still reached the game.

1.6.7
-----
- A remembered choice now also holds while a menu is open. Before, every key press in a menu
  went to everyone, so a key set to Nobody (or to one mod) still reached the other mods there:
  with Delete set to Nobody, Delete in any menu still opened Modex. Now Nobody stays Nobody and
  a picked mod stays the only mod that gets the key, in menus too. Keys with no remembered
  choice still go to everyone in menus, and no window opens in a menu (unless "Also check
  while menus are open" is on). The game's own menus still get the key as before.

1.6.6
-----
- Quick conflict window: a right-click on a line asks "Are you sure you want to make <mod> the
  default for <key>?" with Yes and No. Yes picks it and remembers it for that key from now on,
  the same as "Remember my choice" in the regular window (it shows on the Remembered choices page
  and can be forgotten there or from the keyboard map). No goes back to the list. While the
  question is up, only a click on Yes or No answers it (Enter, the wheel and a wheel click do
  nothing), so a default is never set by accident. A left click, Enter or a wheel click on the
  list still picks just this once. The right-click goes to the list only, not to the game.

1.6.5
-----
- Remembered choices survive changes to the mods on a key. A saved choice used to apply only
  while exactly the same mods wanted the key, so when a mod stopped or started using it (for
  example after changing a mod's hotkeys) the window asked again as if nothing was saved. Now the
  saved pick is still used as long as the mod you picked still wants the key; a saved "Nobody"
  is still used as long as no new mod joined. KeyRouter.log says once per key when this happens.

1.6.4
-----
- Keyboard map: double-click a key to pick which mod gets it during play, or Nobody (or forget
  a saved pick). Saved like "Remember my choice" in the conflict window.

1.6.3
-----
- Fix: a press given to "Nobody" (or to a script or the game) could still reach a DLL mod that
  reads its hotkey from the game window's key messages. When the key was already released by
  the time you picked, the window gate let the held messages through 150 ms later. Choosing
  "Nobody" for Num + this way turned on SkyrimUpscaler's FrameWarp (its Num + hotkey), which
  then froze the game inside its frame generation. Held messages now go exactly where the
  press went: through for the DLL mod you picked, dropped for anyone else.

1.6.2
-----
- Quick conflict window: Enter, Up and Down are now also kept from DLLs in the game folder that
  read the keyboard themselves (ENB, ReShade...) until they are let go. ENB's editor key is
  Shift+Enter, so holding Shift (the key in conflict) and pressing Enter to pick opened the ENB
  editor. KeyRouter.log names the game-folder DLLs this applies to.
- Quick conflict window: right after a game was loaded, before the mouse had moved, the list
  could be placed far off screen: the game waited for an answer nobody could see. It now opens
  in the middle of the screen when the pointer position is not known, always stays fully on
  screen, and a list that has not been drawn after 2 seconds is given up (Nobody gets that
  press, and KeyRouter.log says so).
- Keyboard map: the pop-up for the key under the mouse ends with the key's scan code, in
  decimal and hex (mouse buttons: the 256+ code). That is the number mod config files use.

1.6.1
-----
- Quick conflict window: Enter now picks the highlighted line. SKSE Menu Framework turns on
  ImGui keyboard navigation, so Enter "activated" the first line of the list (whatever the wheel
  had highlighted). Navigation is now off for the list: Enter, keypad Enter and a wheel click
  pick the highlighted line, and a left click picks the line under the pointer.
- Quick conflict window: the Up and Down arrow keys move the highlight too, like the mouse
  wheel. While the list is open they go to the list only.

1.6.0
-----
- Quick conflict window (Settings: Conflict window = Quick, or ConflictWindow=Quick in
  KeyRouter.ini): a small list of the mods at the mouse pointer. Mouse wheel moves the
  highlight (the wheel goes to nothing else while the list is open), left click or Enter picks,
  Esc means nobody. The game pauses while it is open. No Remember my choice in quick mode;
  remembered choices still apply. Needs SKSE Menu Framework.
- Spell Hotbar's Shift/Ctrl/Alt bars are now detected. Spell Hotbar keeps its settings in the
  save, so Key Router asks Spell Hotbar itself after a game is loaded (its isShiftBarEnabled /
  isCtrlBarEnabled / isAltBarEnabled functions). When a bar is on, Left and Right Shift (Ctrl,
  Alt) count as Spell Hotbar keys.
- Mods that read input before the game's input function but pass the frame on with a tail jump
  (Spell Hotbar) left no trace for the early hook to find; a key in conflict is now kept from
  every DLL competitor there unless the press went to a DLL mod.
