# Troubleshooting

## Ghost Chat Does Not Detect That I Am Live

Check:

1. Auto Connect is enabled for the correct platform.
2. The channel name/username is correct.
3. The configured live detection interval has elapsed.
4. The platform account/channel is actually live.
5. Ghost Chat is still running in the tray/background.

## Ghost Chat Detects the Stream but Does Not Connect

Check the connection status and diagnostics in the application.

For YouTube, Ghost Chat may report whether it is using StreamList or Innertube.

## YouTube Chat Is Delayed

Ghost Chat uses YouTube's low-latency StreamList transport when available and falls back to Innertube when necessary.

Transport availability can depend on the stream and YouTube.

## Ghost Chat Disappears

Check:

- **Minimize to Tray**
- **Bring to Front and Vanish When Live**
- Windows system-tray status
- The configured live stream state

Use the tray menu to restore the window.

## Update Problems

If the application was installed with the Windows installer, the built-in updater can download the latest installer.

If using the portable build, open the fork's latest release page and download the newest version manually:

https://github.com/superchilpil/ghost-chat/releases/latest

## Still Having Problems?

Please file a bug report in this fork's GitHub Issues:

https://github.com/superchilpil/ghost-chat/issues
