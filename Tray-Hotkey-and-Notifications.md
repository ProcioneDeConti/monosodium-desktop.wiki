# Tray, hotkey and notifications

## Close to tray

Clicking the window's **X** button **hides the app to the system tray** rather than quitting it. This keeps the unread-mail and forum polling alive so you still get notifications.

To actually exit:

- right-click the **tray icon -> Quit**, or
- (dev builds) `Ctrl+C` in the terminal running `tauri dev`.

## Global hotkey

**`Ctrl+Shift+E`** shows or hides the window from anywhere in Windows, even when another app has focus.

If another program - including a stale copy of this app still sitting in the tray - already holds that shortcut, the app simply starts without it rather than failing to launch. Quit the other instance and restart to get the hotkey back.

## Notifications

While the window is **hidden or minimized**, the app raises a native Windows notification for:

- **new dmail** - "You have a new message" (or a count)
- **new forum activity** on a topic you have posted in

These are driven by the same once-a-minute poll of your profile that updates the Account-menu badge. They only fire when you are [signed in](Accounts-and-Sign-In).
