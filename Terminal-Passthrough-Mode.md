Enabling pass-through removes SSH Pilot's custom copy/paste/zoom controllers so every key press is delivered straight to the embedded Termina widget. This is particularly useful if the built-in shortcuts interfere with an app, or for text expanders like Espanso.

Pass-through mode is disabled by default.

You can toggle it from Preferences → Terminal → Keyboard → Terminal Shortcut Pass-through or directly inside the keyboard shortcuts window using the pass-through switch in the header.

When to enable
Use pass-through when you need 100 % of your keyboard to reach the remote shell—ideal for tmux/screen workflows, Vim/Emacs users with many custom bindings, or when experimenting with terminal apps that override traditional shortcuts.

What changes while pass-through is active
All application-level accelerators are unregistered, so actions like New Connection, Toggle Sidebar, or Broadcast Command no longer respond to their usual keyboard shortcuts until you turn pass-through off (menu buttons and the mouse still work).

Terminal copy, paste, select-all, and zoom won't work in passthrough mode. The keyboard shortcuts editor also becomes read-only.