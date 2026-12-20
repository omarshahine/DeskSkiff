## DeskSkiff 0.7.3 beta for macOS 26 and later

Already using DeskSkiff? Choose **DeskSkiff → Check for Updates…** to upgrade. Finish any live sessions before installing.

### What’s new

- When a remote desktop sends audio with its video, choose **Listen** to hear it on your Mac. **Mute** silences just that window.
- **Video only** means the stream has no live audio track. DeskSkiff checks again during playback, so you can listen if audio arrives later. **Waiting for audio** means a track is present but isn’t ready yet.
- DeskSkiff checks for computers again when Site Manager becomes visible after a background launch.

Audio depends on what the remote desktop sends. The Remote Agent session we tested sent video only. DeskSkiff doesn’t record audio, use your microphone or change the volume on either Mac.

### First install

Download the DeskSkiff ZIP below, unzip it, and move DeskSkiff.app into Applications. Quit an older copy before opening the beta. The app is signed with Developer ID and notarized by Apple.

- Choose **Open Site Manager** and sign in to discover paired desktops.
- Search the gallery, star favorites and double-click a machine to open its own window.
- Focus a remote text field and use **⌘V** for plain text. Check the destination before pasting.
- Choose **DeskSkiff → Check for Updates…** to check for another beta. Automatic installation is optional.

**Known limits** · Passkey sessions stay in the external browser. Discovery and paste rely on the current Site Manager interface. If a control is missing, use the original **Site Manager** or **Clipboard** control. Multiple simultaneous live connections have not been verified.

The ZIP contains the app and license notices. SHA256SUMS records the download checksum. Sparkle uses the signed appcast.xml automatically.
