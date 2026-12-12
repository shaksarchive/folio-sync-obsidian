# Folio Sync

End-to-end-encrypted sync for an Obsidian vault, through your own Folio Sync server. The server
stores encrypted files and their history and cannot read them.

This repository holds releases only. Install it with
[BRAT](https://github.com/TfTHacker/obsidian42-brat): **Add beta plugin**, then this repository.

- It needs a Folio Sync server address and a device token from whoever runs the server.
- The first device sets the password. Every other device needs the same one. Nobody can reset it.
- It will not run in a vault that Obsidian Sync or iCloud already syncs.
- When two devices edit the same note before syncing, both versions are kept: one under the note's
  name, the other beside it as a "Conflicted copy".
