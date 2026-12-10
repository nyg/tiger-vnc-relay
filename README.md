# tiger-vnc-relay

Lets current macOS Screen Sharing connect to a Mac running Mac OS X 10.4 Tiger.

## Why

Tiger's built-in VNC server (Apple Remote Desktop client 2.2) announces RFB 3.889 and offers two logins: Apple's Diffie-Hellman login (security type 30) and the VNC password (type 2). Screen Sharing always picks type 30 and never falls back to type 2. Tiger refuses type 30 for accounts without Apple Remote Desktop access, so Screen Sharing ends with "Connection failed".

`vnc-relay` sits in front of the server on port 5901. It announces RFB 3.8, offers only the VNC password, and passes everything else through to the server on `127.0.0.1:5900`. Apple Remote Desktop access stays off, and your account password is never sent.

## Install

On the Tiger Mac, with the three files in the current folder:

1. Turn on Apple Remote Desktop in System Preferences > Sharing.
2. Set the VNC password. Only its first 8 characters count.

   ```sh
   sudo ./set-vnc-password
   ```

3. Install the relay and its launchd job:

   ```sh
   sudo mkdir -p /usr/local/sbin
   sudo cp vnc-relay /usr/local/sbin/
   sudo cp local.vnc-relay.plist /Library/LaunchDaemons/
   sudo launchctl load /Library/LaunchDaemons/local.vnc-relay.plist
   ```

## Use

In Screen Sharing, connect to `vnc://your-tiger-mac:5901` and enter the VNC password. No user name is needed.

## Files

| File | What it does |
|---|---|
| `vnc-relay` | The relay. launchd starts it for each connection; it uses Tiger's own Python 2.3. |
| `local.vnc-relay.plist` | The launchd job: listens on port 5901 and runs the relay as `nobody`. |
| `set-vnc-password` | Writes the VNC password in the format ARD 2.2 reads, turns on VNC password access and restarts the agent. ARD 2.2's own `kickstart -setvncpw` writes a password that never authenticates. |

## Notes

- The session is not encrypted. Use it on a network you trust, or tunnel it over SSH.
- AppleVNCServer still checks the login the client picks: a client that asks for no authentication through the relay is disconnected.
- Errors are logged to syslog as `vnc-relay`.
- Without the relay: give your account access in System Preferences > Sharing > Apple Remote Desktop > Access Privileges, then connect to `vnc://you@your-tiger-mac` with your Tiger login. Screen Sharing first warns that it can't verify the server's authenticity, because the login method dates from macOS 10.12 or earlier.
- TigerVNC rejects the 512-bit Diffie-Hellman key of type 30 ("DH key is too short"). It can use the VNC password directly with `SecurityTypes=VncAuth`.

## Uninstall

```sh
sudo launchctl unload /Library/LaunchDaemons/local.vnc-relay.plist
sudo rm /Library/LaunchDaemons/local.vnc-relay.plist /usr/local/sbin/vnc-relay
```

Tested on an iMac G5 with Mac OS X 10.4.11, connecting from macOS 27.

## License

[MIT](LICENSE)
