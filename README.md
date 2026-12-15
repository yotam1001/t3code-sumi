# Sumi, a living theme for T3 Code

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/yotam1001)

An ink-wash landscape on brown paper that reacts to the agent. Mist drifts through the valley, geese cross the sky, and a pine on the cliff sways in the wind. While the agent works, the wind picks up. Every message you send is written out in your bubble with a gold pen nib.

![Sumi in T3 Code](media/screenshot.png)

**[Watch the 16-second demo](media/demo.mp4)**

## What you get

- **A live background.** A full-screen WebGL scene, not a video: the painting is composited from ink-density layers, with moving mist, wind strokes, loose pine needles and a wedge of geese.
- **It follows the agent.** The wind rises while a turn is running and settles when it ends.
- **A pen on send.** When your message lands in the chat, it is written out line by line, with a short shimmer of fresh ink.
- **Paper for every piece of text.** Replies sit on soft-edged sheets of paper with a dry-brush mark. Your messages are indigo cloth. Code, work rows and status lines are toned paper with a vermilion edge.
- **Quiet on the GPU.** The scene runs at 30 fps at reduced resolution, pauses when the window is hidden, and stops if animations are turned off (Windows "Show animations", macOS "Reduce motion").

## Install (Windows and macOS)

You need [T3 Code](https://github.com/pingdotgg/t3code) and Python 3.9 or newer.

1. Quit T3 Code completely (on macOS you can also install while it runs and restart it afterwards).
2. Run:
   ```
   git clone https://github.com/yotam1001/t3code-sumi
   cd t3code-sumi
   python install.py
   ```
3. Open T3 Code and pick **Sumi** in its theme menu.

An app update replaces T3 Code's files and removes the theme. Run `python install.py` again after updating.

| Command | What it does |
| --- | --- |
| `python install.py` | Build and install (or update) the theme |
| `python install.py check` | Build and verify the patch without writing anything |
| `python install.py status` | Show whether Sumi is installed |
| `python install.py restore` | Put the original T3 Code files back |

On macOS the installer finds `T3 Code.app` or `T3 Code (Beta).app` in Applications and keeps its backup in `~/Library/Application Support/t3code-sumi`. If T3 Code is installed somewhere else, set `T3CODE_ASAR` to the path of its `resources\server.asar` (Windows) or `T3 Code.app/Contents/Resources/app.asar` (macOS).

## How it works

T3 Code serves its interface from `resources\server.asar`. The installer:

1. Appends the theme's stylesheet to T3 Code's main stylesheet and the scene engine to its main script. Every rule is scoped to `html[data-theme-id="sumi"]`, so nothing changes unless you pick Sumi.
2. Updates the integrity hashes of those two files and checks that every other file in the archive is byte-for-byte unchanged before writing.
3. Keeps a verified backup of the original archive in `%LOCALAPPDATA%\t3code-sumi`, so `restore` is exact.
4. Adds a small colors-only entry to `~\.t3\userdata\themes`, which is how Sumi shows up in the theme menu.

The updater, the executable, your settings and your conversations are never touched.

| Path | Contents |
| --- | --- |
| `sumi/theme.css` | Paper, ink and indigo styling for the interface |
| `sumi/scene.js` | The WebGL scene, the wind and the pen (ink layers embedded) |
| `engine/scene-host.js` | Runs the scene and reads what the agent is doing (working, typing, message sent) |
| `art/` | The ink-density layers before embedding |

## Art

The landscape, pine and geese were painted with an image model on white paper, then converted to ink density (0 = bare paper, 1 = full ink) so the shader can lay them onto the brown paper and move parts of them. The composition follows Southern Song "one-corner" landscapes: one heavy corner, wide empty mist, and a single path for the eye from the near cliff to the far peaks.

## Notes

This is an unofficial community theme; it is not made by or affiliated with the T3 Code team. It patches the app locally, so a future T3 Code release could change its layout. The installer refuses to write if it does not recognize the app's files.

## License

MIT
