# Vault: Telegram file manager

Extract the zip, then double-click **run.bat** (needs Rust from https://rustup.rs). First start compiles for a few minutes.
`build-installer.bat` makes a Windows installer.

Vault is Telegram-only: files live in your Telegram channels and are browsed as folders in the desktop app.

## Setup
1. In Settings, paste a bot token from @BotFather, then send the bot `/start` once. It locks to the first user.
2. Make a Telegram channel, add the bot as an admin, then **Channels → Add channel** (use `@username` or a numeric ID).
3. Choose a **Remembered channel** in Channels or Settings. Vault saves there first when auto-save is on. You can also set it from Telegram with `/default`.
4. Optional: double-click **setup-model.bat** (or run `pip install -r model\requirements.txt`) to enable the Python/scikit-learn brain. If Python is missing, Vault automatically uses its built-in model instead.

## Telegram bot
Send any file, photo or video: the bot lists your saved channels and highlights its **learned suggestion**. Tap a destination and the file is copied there — your choice trains the small on-device model (filename, type, size, caption/folder). Files posted directly in a saved channel are indexed automatically and train it too.

- `/files` — browse, download or delete files (paged buttons)
- `/folders` — browse folders
- `/channels` — see saved channels and remember one
- `/default` — pick the remembered channel
- `/find <text>` — search by name
- `/get <id>` — send a file back to the chat
- `/storage` — library overview
- `/auto` — toggle learned auto-save
- `/help` — all commands

A caption on a file picks its folder. If auto-save is on, Vault uses the learned choice or the remembered channel without asking.

## Desktop app
- **Files** is a compact file-explorer view: folder tree, breadcrumb address bar, back/forward/up, sortable columns, list and grid views, filter, and a details panel.
- Create nested folders like `Work/Invoices`; parent folders become browsable automatically. Rename and delete folders from the details panel or right-click menu.
- Drag a file onto a folder row, breadcrumb, or tree node to move it. Drag files from Windows into the app to upload into the current folder.
- Select a file to see its content inline in the right pane: text is shown as text, and images, PDFs, audio, and video use embedded previews. Large or unsupported files show a download hint. Multi-part files preview the first part.
- Right-click a file, folder, tree node, or empty area for actions: download, open in Telegram, move to a folder, new subfolder, rename, delete, refresh, and upload here.
- The 🎨 button cycles five saved color palettes; the choice is remembered on this device.
- **Train** in Settings or the sidebar rebuilds the model from files that still have a known Telegram channel. Settings shows the active engine and can **Reconnect Python** after you install scikit-learn.
- Upload destination can be **Auto (learned)** or a specific channel. Moving files and choosing channels in the bot both improve the model.
- State is saved atomically in the app data folder with a rotating backup. The learned model only considers Telegram channels.

## Brain / model
- Built-in fallback: a small Naive Bayes model stored with your Vault data. Always available, no Python needed.
- Optional Python engine: scikit-learn learns from filename patterns, extension, kind, size class, and folder. It is used automatically when available; training reports accuracy on unseen files.
- Model files live in `model/` next to `src-tauri` and are bundled with installed builds. See `README-AI.md` for details and `python model\test_model.py` for a quick self-test.
"# rustTGvault" 
