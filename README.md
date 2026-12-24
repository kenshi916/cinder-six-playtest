# Cinder Six  ·  Windows playtest

**[Download CinderSixSetup.exe for Windows](https://github.com/kenshi916/cinder-six-playtest/releases/download/v0.1.0-friends.1/CinderSixSetup.exe)**

Windows 10 or 11 x64 · 16 GB free to install · 7.45 GB game · No wallet or GitHub account required

Open **CinderSixSetup.exe** and choose **Install**. Setup downloads and verifies the game automatically. To resume an interrupted download, reopen setup and choose the same location.

**Already have 0.1.0?** Download only this new launcher (2.66 MB) and run it. If you see **Install**, choose **Change folder** and select your existing `Cinder Six 0.1.0` folder. The default is `%LOCALAPPDATA%\Cinder Six 0.1.0`.

## Play with friends  ·  Ward 09

This is an experimental player-hosted Team Deathmatch. Both players need the Friends launcher and a trusted private network. There is no match password. Anyone who can reach the host on UDP 18749 may join.

1. **Host** — Choose **Friends**, enter a callsign, select your home Wi-Fi or Ethernet address, then choose **Copy my address** and **Host match**. Pick a loadout and **Deploy**. Send the copied address privately to your teammate once you are in the map.
2. **Guest** — Choose **Friends**, select your connection to the same network, paste the host's IPv4 address without a port and choose **Join match**. Pick a loadout and **Deploy**. Hold **Tab** in the match to check the roster.
3. Keep the host's game running. When the host leaves, the session ends.

**Different homes?** Both players can try an existing [Tailscale connection](https://tailscale.com/kb/1022/install-windows) with permission to reach the host. Both select Tailscale in Friends and use the host's Tailscale IPv4 address. Check [device sharing and access controls](https://tailscale.com/kb/1084/sharing) first. Device sharing can expose other services on that PC. Restrict access to the game port and trusted players. Never post a private address or invite publicly. The launcher installs no VPN and changes no firewall settings. Separate-PC and remote play remain unverified.

If joining fails, check that the host has deployed, both players selected the right network and the private network permits UDP 18749. Guest Wi-Fi may isolate players. Keep your firewall enabled and do not forward the port to the public internet.

## Play solo

- **Play vs Bots** starts Ward 09 Team Deathmatch. Left-click to fire, right-click to aim and press **R** to reload. Left-click at the respawn prompt after a death.
- **Play** opens the practice lobby. Select a map and mode in **Practice**, choose **Start Practice**, pick a loadout and **Deploy**.

**Public Quick Play and rewards are offline.** Practice, bots and player-hosted games earn no points. Reopen setup to play again.

## Installation help

Use a local NTFS drive and .NET Framework 4.8. On first launch Windows may prompt for the bundled Microsoft Visual C++ runtime. This test build is unsigned. Keep Windows protections enabled.

Friends launcher SHA-256 is `86050594e3b8fce0b2caf6e7e788296892001034b19dcc117a350f8d01c71ea0`. [Game file checksums](https://github.com/kenshi916/cinder-six-playtest/releases/download/v0.1.0/SHA256SUMS.txt) cover the original game archive. Its older installer has a different checksum. The numbered ZIP parts are for automatic installation. The source archives contain the download guide only.
