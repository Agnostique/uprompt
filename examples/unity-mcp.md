# Example adaptation — Unity (with Unity-MCP)

This is the setup the command was originally born from: a Unity mobile game driven
through an MCP server, where screenshot-based verification was unreliable and
expensive, so everything is verified numerically instead.

Fill the placeholders in `.claude/commands/uprompt.md` like this:

```
- **VERIFY WITH:** EditMode/PlayMode test runner + `dotnet build -c Release` + console-log assertions (`read_console`).
- **NO SCREENSHOTS:** the MCP render-capture returns gray frames here and burns enormous context — verify only with numeric asserts (transform/position/rotation/bounds, value == state) + console logs + tests. The user does visual sign-off in the Game/Scene view.
- **PROTECTED — do not touch:** engine Core/Rules/State, board geometry, physics constants, generated meshes, the shipped game's own systems.
- **QUALITY BAR:** EditMode tests green, dotnet build 0/0, no new warnings, localization keys complete.
```

Usage:

```
/uprompt the checkers don't sit flat on the board, they float
/uprompt the right-side panel overlaps the board in landscape — move it into the letterbox
/uprompt play a sfx when the dice land, reuse the existing roll sound
```

### Why "no screenshots" matters here
A render-capture tool was burning ~700k tokens per call and returning unreadable
gray frames, so it produced *fake* visual PASS verdicts. The fix that generalized
into this command: **verify with numbers and logs; let the human confirm the
pixels.** That discipline turns out to help on every kind of project, not just Unity.
