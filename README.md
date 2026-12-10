# tiger-vnc-relay

Lets current macOS Screen Sharing connect to a Mac running Mac OS X 10.4 Tiger.

## Why

Tiger's built-in VNC server (Apple Remote Desktop client 2.2) offers two logins: Apple's login with a Tiger account name and password (security type 30), and the VNC password (type 2). Screen Sharing always picks Apple's login and never falls back to the VNC password. Tiger refuses Apple's login for accounts without Apple Remote Desktop access, and no account has it by default, so Screen Sharing ends with "Connection failed".

There are two ways in: give your account ARD access, or install the relay and log in with the VNC password.

## Option 1: give your account ARD access

No install needed.

1. On Tiger, open System Preferences > Sharing and turn on Apple Remote Desktop.
2. Click Access Privileges… and tick your account, with Observe and Control.
3. In Screen Sharing, connect to `vnc://your-tiger-mac` and log in with your Tiger account name and password.

Screen Sharing first warns that it can't verify the server's authenticity, because this login method dates from macOS 10.12 or earlier. Click Continue.

## Option 2: the relay

`vnc-relay` listens on port 5901 in front of Tiger's VNC server. It offers Screen Sharing only the VNC password, then passes everything through to the server on `127.0.0.1:5900`. No account needs ARD access, and your Tiger password is never sent.

### Install

1. On Tiger, open System Preferences > Sharing and turn on Apple Remote Desktop. No account needs access privileges.
2. Copy this folder to Tiger and run, from it:

   ```sh
   sudo sh install
   ```

   It asks for a VNC password, sets it and starts the relay. Only the first 8 characters of the password count.

To change the VNC password later, run `sudo sh set-vnc-password`.

### Use

In Screen Sharing, connect to `vnc://your-tiger-mac:5901` and enter the VNC password. There is no user name: the VNC password belongs to the Mac, not to an account.

### Uninstall

```sh
sudo sh uninstall
```

It removes the relay, deletes the VNC password and turns VNC password access off. Apple Remote Desktop stays on: turn it off in System Preferences > Sharing.

### Files

| File | What it does |
|---|---|
| `vnc-relay` | The relay, in Python 2.3, Tiger's own. launchd starts it for each connection. |
| `local.vnc-relay.plist` | The launchd job: listens on port 5901 and runs the relay as `nobody`. |
| `set-vnc-password` | Writes the VNC password in the format ARD 2.2 reads, turns on VNC password access and restarts the ARD agent. ARD 2.2's own `kickstart -setvncpw` writes a password that never authenticates. |
| `install` | Runs `set-vnc-password`, copies the relay to `/usr/local/sbin` and its job to `/Library/LaunchDaemons`, and loads the job. |
| `uninstall` | Undoes `install`. |

### Notes

- The session is not encrypted. Use it on a network you trust, or tunnel it over SSH.
- AppleVNCServer still checks the login the client picks: a client that asks for no authentication through the relay is disconnected.
- Errors are logged to syslog as `vnc-relay`.

Tested on an iMac G5 with Mac OS X 10.4.11, connecting from macOS 27.

## License

[MIT](LICENSE)
