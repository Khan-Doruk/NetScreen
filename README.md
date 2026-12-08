# NetScreen

NetScreen is a Windows app that shows which app each phone on your PC's Mobile Hotspot is
using (YouTube, social media, messaging, gaming or idle). It does this from the shape of the
encrypted traffic only; it never reads what is inside it.

NJIT ECE 422 project.

## Download

Get **NetScreen-Setup.exe** from the [latest release](https://github.com/Khan-Doruk/NetScreen/releases/latest)
and run it. It installs for your user only, with no admin rights needed, and adds NetScreen to the Start menu.

- Windows 10 or 11, 64-bit.
- Live capture needs [Npcap](https://npcap.com). Npcap is not bundled, because its licence does
  not allow that. If it is missing, setup offers to download it from npcap.com and opens
  Npcap's own installer.
- Turn on Mobile Hotspot in Windows settings and connect the phones to it.
- NetScreen opens a console window and the dashboard in your browser. To quit, close the
  console window.

To uninstall, use Settings > Apps. This removes NetScreen and leaves Npcap installed.
