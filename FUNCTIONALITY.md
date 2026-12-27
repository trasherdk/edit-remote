# edit-remote

A desktop editor where each open file belongs to a host and is loaded and saved over SFTP. There is no single remote workspace. The same path can be open on two hosts at once.

## What it does

A **project** is a named `.erproj` file. New project uses the system save dialog. The file name, without `.erproj`, is the project name. The project stores the remote path of each remembered file and the id of the host it belongs to. It is written when a remembered file is added or removed. Typing does not write it. One project is open. Opening or creating another asks first when a buffer is dirty. The last project, the open tabs, and which hosts and folders are collapsed come back on launch. Those open tabs are downloaded again, in the order they were opened, and each host session stays open.

A **host** lives in the settings folder and is shared by every project. The host list, and the host groups on the Files tab, are ordered by display name. Fields are display name, hostname, port, username, private key file, optional key passphrase, and an optional default directory. A new host can be filled from `~/.ssh/config`. Passphrases are encrypted with `safeStorage` and are not in the project file. Duplicate copies the profile, including the stored passphrase, under a new id and a display name that is not already in the list. Saving a host is refused when another host already uses that display name, or the same username, hostname, and port. Remove drops the host from settings and drops its files from the open project. The last browse directory is stored on the host.

Connect and disconnect are per host. The state is disconnected, connecting, connected, or failed. One SFTP session per host is shared by every file on that host, with up to eight requests in flight. A session stays open after a transfer. It closes on disconnect, host removal, a dropped server, or quit. The next load, save, or listing opens a session again if there is none. Unknown or changed host keys require an explicit accept, and the accepted fingerprint is stored. Editing stays allowed while the host is disconnected. Saving reconnects.

**Open** is a dialog on a host. It starts at the last directory, then the host default. Ctrl+click toggles a file in that directory and Shift+click extends the selection. Open loads every selected file, and the last one is focused. A plain click or the arrow keys leave a single file selected. The side panel is a tree of remembered paths only, not the remote disk. A host in that list collapses with the same marker as a directory. A file can sit in the tree without a tab. A click selects that file, so the next command can remove it. If the file already has a tab, the click focuses it. A double-click loads it. Closing a tab unloads the buffer and leaves the file in the tree. Removing a dirty file asks first. A path that fails to load stays in the tree, and the row shows the error. Files that were open and could not be loaded because the host was unreachable are tried again every few seconds until they load, or until that host is disconnected or the file is removed.

The editor is tabbed. A tab and a tree row use the short file name. Hover and the status bar use `alias:/path`. Tabs can be dragged. Each tab keeps its scroll position and cursor. Ctrl+Tab switches between the last two tabs. Alt+1 through Alt+9 pick a tab in strip order, file tabs first. The editor is CodeMirror: undo, find and replace, syntax highlighting from the file name, tab indent, and completion of words already in the buffer (Ctrl+Space). Ctrl+Up and Ctrl+Down scroll the view and leave the cursor where it is, until it would leave the view, where it stays on the top or bottom line. Files over 5 MB, files with a NUL byte, and files that are not UTF-8 are refused.

Compare, from the editor toolbar or the Project menu, opens one tab for two open files. The previous file is the source on the left. The current file is the destination on the right. With only two files open, the other file is the source. Lines that are only in the source are green. Lines that are only in the destination are red. A blank spacer on the shorter side keeps the next shared line level, and unchanged stretches stay open. The chevron beside the left pane replaces the right lines with the left lines. The insert mark under it adds the left lines at that spot and leaves the right lines in place. The right pane has the same pair, the other way. The lines on the side you copied from stay put. The buffer that changed is marked dirty, and nothing is uploaded until Save. Vertical scrolling stays aligned. Horizontal scrolling stays on each pane. Ctrl+F finds and replaces in the focused pane. Ctrl+Up and Ctrl+Down scroll the focused pane and keep that cursor on screen. The tab label is the two short names. Closing the compare tab drops the view and leaves both files open. Closing a file drops a compare that was using it.

One icon row spans the window. Host, project, save, and compare icons are on the left. Settings is on the right. Icons that belong together sit on their own panel. The same commands are in the Project and Host menus.

- Project: New project (Ctrl+N), Open project (Ctrl+O), Save (Ctrl+S), Save all (Ctrl+Shift+S), Reload all open files (F5), Compare, Close tab (Ctrl+W), Close all tabs.
- Host: Add, Edit, Duplicate, Remove, Connect, Disconnect, Open file, Remove file.

On the Hosts tab, host actions follow a selected host row. With no row selected they are off, even if a file tab is open. On the Files tab, selecting a file selects its host. Close all tabs asks once when any buffer is dirty, then unloads every tab and leaves the files in the tree.

**Reload all open files** downloads every open tab again from its host. A dirty buffer asks first, and a yes discards those edits. The editor text is replaced without adding an undo step. A file that fails to reload stays as it was, and the tab shows the error.

Every few seconds, while a host is connected, each open file on that host is checked with `STAT`. The check does not open a session. If the size or modification time differs from the values taken after the last read or save, a clean buffer is downloaded again. A dirty buffer asks whether to discard the unsaved edits and reload. A no leaves the buffer as it is, marks the tab as changed on the server, and does not ask again until that file changes again. Save still asks before overwriting.

**Save** writes the active buffer back to the same path. Save all writes every dirty buffer. Before writing, the save compares the remote size and modification time from `STAT` with the values taken after the file was read. `STAT` carries the same size and time as `ls -l`. If either differs, it asks before overwriting and shows only the value that changed. The bytes go to a temporary name in the same directory, then replace the target with the OpenSSH rename when the server allows it. Otherwise the save overwrites in place, says so in the status bar, and the buffer stays dirty if that write fails. The mode captured at load is applied again when the server accepts it. A failed save leaves the buffer dirty. The tab and the tree row show the error.

A file whose mode has no owner-write bit opens read-only. A missing mode is treated as writable. Line endings are kept as loaded and shown in the status bar as LF, CRLF, CR, or Mixed. Encoding in the status bar is UTF-8, which is the only encoding the editor accepts. The bar also shows the connection state, the cursor, and the app version (`dev` or `portable` when that is what is running).

A packaged build, installer or portable, keeps `config-location.json` next to the exe and the settings in a `config` folder there. An installer upgrade replaces the program files and leaves that folder, along with any project file saved there. `pnpm run dev` asks once and remembers the folder with `config-location.json` in the project directory. Dev and the portable build each keep a Chromium cache folder of their own, so either can run while an installed copy is open. A passphrase copied to another Windows user still cannot be decrypted. Settings, from the gear or the Settings menu, are stored in that folder. Updates follow stable releases, beta builds, or rc builds, or they can be turned off. Beta also includes rc builds. Rc includes stable releases and leaves beta builds out. Off skips the startup check. A manual check from the Settings menu or the version in the status bar says that updates are turned off. Otherwise a packaged build checks on startup, from Settings, from the Settings menu, and when the version in the status bar is clicked. A stable release of the same version is still newer than its beta or rc.

The app does not look for git, OpenSSH, or an openssl program. Startup checks `safeStorage.isEncryptionAvailable()` and refuses to store a passphrase when encryption is unavailable.

## Next

- **Transfer progress and cancel** for a slow load or save.
- **Dirty text across a restart.** A crash cache in the settings folder, not in the project file. Opening the project still does not download every remembered file. A cached dirty buffer reloads from the cache and stays dirty.
- Word wrap and visible whitespace.

## Later

- Password login, FTP, and explicit FTPS.
- Create, rename, delete, download a local copy, upload a local file.
- Encoding picker, line-ending conversion, and files over 5 MB.
- Themes, font, tab size, command palette, remote search.
- Language servers, formatters, git, terminal, tasks, extensions.

## Release

Ship from a clean `develop` that matches `origin/develop`. `master` is the release branch.

```bash
pnpm release
pnpm release:patch
pnpm release:minor
pnpm release:major
pnpm release:patch -- beta
pnpm release -- beta
pnpm release -- rc
```

`pnpm release:patch`, `release:minor`, and `release:major` move the version numbers. With `beta` or `rc`, that new version starts at `vX.Y.Z-beta.1` or `vX.Y.Z-rc.1`. Repeating `pnpm release -- beta` (or `rc`) on that same version increments the number (`beta.2`, `rc.2`). `pnpm release` with no channel then tags the stable `vX.Y.Z`. The script merges `develop` into `master`. That merge commit is `Release vX.Y.Z`, and its message lists the changes since the previous release. It then fast-forwards `develop` to that commit and pushes the tag. GitHub Actions publishes the GitHub Release with Windows (NSIS setup and portable) and Linux (AppImage and .deb) binaries, then writes notes from commits since the previous tag. Stable notes skip prerelease tags. `beta` and `rc` tags are GitHub prereleases. Settings chooses which of those the update check includes: beta includes rc and stable, rc includes stable, and Off skips the check. Do not create that GitHub Release locally. On the stable choice, a packaged beta is offered the stable release when it exists.
