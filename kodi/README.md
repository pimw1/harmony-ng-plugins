# Kodi Plugin

One Kodi device for the Hub: the keys, and what Kodi really does, whoever controls it: playing, paused or idle,
volume, mute, title, artist, album and position. Both go over Kodi's own network interface. What is reported is
read from Kodi, never what a key was supposed to do.

> **Tested in part** with one real Hub and one real Kodi. See [Compatibility](#compatibility).

## Setup

1. In Kodi, turn on **Settings > Services > Control > Allow remote control from applications on other
   systems**. This is another switch than the web server of the template's HTTP commands.
2. Device Studio > Add Device > **Kodi**. Set Kodi's address and save.
3. Set the device's **State source** to the plugin (`"stateSource": "plugin"`).
4. Press **Check connection**. It says what is wrong when Kodi cannot be reached.

| Field | Default | What |
|---|---|---|
| `host` | | Address of the box Kodi runs on. A fixed IP address is best |
| `port` | 9090 | Kodi's WebSocket port. Not 8080: that is its web server |

**A device that you already have from the Kodi template** can keep its keys (HTTP or Bluetooth) and get the state
from this plugin, without a second device: in its settings, tick the plugin among the transports, choose Kodi, set
the address, and set the State source. Its commands and activities stay as they are. This follows the Hub's
documentation and is not tested on a Hub yet. The template does not offer the plugin by itself yet.

**No password.** Kodi asks for none on port 9090, not even when its web server has one: whoever can reach
the port can control Kodi. Use it on a network you trust, and do not forward the port.

## Commands

The 22 commands of the Kodi template, with the same names, methods and parameters:

| Commands | What is sent |
|---|---|
| `DirectionUp` `DirectionDown` `DirectionLeft` `DirectionRight` `Select` `Back` | `Input.ButtonEvent` with keymap `R1`, so Kodi's own remote settings count |
| `Home` `Info` `Menu` | `Input.Home`, `Input.Info`, `Input.ContextMenu` |
| `PlayPause` `Stop` `NextTrack` `PreviousTrack` `FastForward` `Rewind` `Subtitles` `OSD` `Fullscreen` | `Input.ExecuteAction` |
| `VolumeUp` `VolumeDown` `Mute` | `Application.SetVolume`, `Application.SetMute` |
| `UpdateLibrary` | `VideoLibrary.Scan` |
| `Refresh` (optional) | Nothing for Kodi: reads its state now |

- A press runs a command once, however long the button is held. Only the four arrows go on while they are held.
- **A held arrow scrolls**, faster and faster: the plugin tells Kodi every 50 ms how long the arrow is down
  (`holdtime`), and Kodi's lists do the rest, as with a remote of its own: about 10 items a second at first, 30 or more
  after 3 s. Only in the direction of the list. Elsewhere each message is a step. While a video plays it is one step
  every 150 ms, since each can be a jump in the film. It ends with the release, or 600 ms after the Hub's last word. An
  arrow with a long press of its own in Kodi's keymap does that instead.
- In the web app, holding works on the **Remote** tab, not in the list of commands.
- A command succeeds when Kodi says so. Else it fails with a reason, within 3 s. One that was sent over a connection
  that then broke is not sent again: it may have worked.
- Without a connection a key makes the plugin connect at once. After Kodi said that it quits, sleeps or shuts down,
  keys are refused for 10 s.
- In a Combined device where this is not the first plugin, the keys work and the state is not reported.

HTTP and Bluetooth are not in this plugin: those are the Hub's own transports, and the template has them.

## What the Hub gets

| Field | From |
| :--- | :--- |
| `available`, `power` | `true` and `on`: connected, and everything was read. `true` and `off`: Kodi shut the system down, see below. Otherwise `false` and `unknown` |
| `playing` | `playing`, `paused` or `idle`. Unknown (null) for a video that can be a screensaver's, see below |
| `volume`, `muted` | Kodi's own, also when idle. Unknown (null) when the volume keys work on something else, see below |
| `title`, `artist`, `album` | What plays. An episode: its title, with the show as artist. Live TV: the programme, with the channel as artist; without a guide, the channel. At most 127 bytes each |
| `elapsed`, `duration` | In seconds. None for live TV and pictures, and none while something new loads; no `duration` for a stream |
| `input`, `app` | Always null |

The media fields go to firmware with `device_state_media` only. The address of a file is never used as a
title: it can contain a password.

### On, off and unknown

| What happens | The Hub gets |
|---|---|
| Kodi shuts the system down, and says so | `off` at once, checked after 10 s |
| Kodi quits, restarts, reboots or sleeps, and says so | `unknown` at once |
| The connection drops without a word | the last state for 15 s, then `unknown` |
| Kodi is back | `unknown` until everything was read again, then `on`. After `off` mostly straight to `on`, see below |

**Off is a well-founded guess, not a proof.** Kodi announces a shutdown *before* it happens, and nothing tells that
it did. The plugin takes it as off when both are true: Kodi said on this connection that the system can be shut down
(`canshutdown`), and it quits with exit code 64, a shutdown. "At once" is within 1.1 s: the Hub takes one report a
second. During the next 10 s nothing is sent to the box. Then, for 3 s:

| | How it is asked | Result |
|---|---|---|
| The box answers | an echo request (ping), or port 9090 takes or refuses a connection | stays `off` for now: it may be slow. Checked again every 5 s, and `unknown` when it still answers 60 s after Kodi said that it shuts down |
| The router does not answer, or there is none | an echo request to the Hub's default gateway | `unknown`: the silence says nothing |
| The box is silent and the router answers | | stays `off` |

Later the plugin keeps trying to connect. When the box takes or refuses a connection, it is starting: it stays `off`
for 10 s at most, and is `on` as soon as Kodi was read. When that takes longer it is `unknown`. So for those seconds
`off` is said of a box that already runs: wait for `on` before a power toggle is sent again. Each shutdown has a number
that its echo requests carry, so a late answer to an older check does not count.

Where the guess can be wrong:

- **Off, but it still runs, for 60 s at most**: the shutdown is slow, or failed.
- **Off, but it runs**: the shutdown failed and a firewall on the box drops pings and connections without an answer,
  or the box lost its network (cable, Wi-Fi) just then. Also when a network between the router and the box fails.
- **Unknown, but it is off**: the router does not answer pings, the box took longer than 10 s to go down, or its
  network port still answers while it is off. It then stays unknown until Kodi is back.
- A shutdown that does not come from Kodi (the power button, SSH, a power cut) is never `off`.
- The router is asked once. An off that was confirmed stays when the network fails later.

While something new loads, Kodi already gives its title, but still the position and length of what played before. So
both are unknown until Kodi says that it runs (`Player.OnAVStart`), or for 60 s when that does not come.

### Volume and mute

Kodi can pass the volume and mute keys on to a soundbar or receiver (HDMI-CEC), and with passthrough audio a volume key
does nothing. Kodi's own volume then stays as it was, mostly 100%, and nothing tells how loud it really is. So:

- After each volume or mute key the plugin reads Kodi again. Kodi announces every change it makes itself, also at the
  limit. When nothing is announced and the volume did not move within 1.5 s, the key worked on something else: `volume`
  and `muted` are unknown, until a key does work on Kodi.
- At 100% both are unknown as well, until a key of this plugin showed that it is Kodi's own volume. That is asked anew
  after each new connection.
- Any other volume is reported as Kodi's own. With a soundbar that can be wrong until the first volume or mute key.
- A mute with the soundbar's own remote is never seen: Kodi does not know of it either.

### Screensavers

Some screensavers play videos with Kodi's ordinary player. Such a video is reported as `idle` when all of this is true:

- it starts within 3 s after Kodi said that the screensaver starts, or right after such a video ended by itself;
- Kodi knows nothing of it but its file name: no title, artist, show or channel, and it is not in the library;
- no key came through this plugin in between.

**When the plugin connects while such a video plays already** (the Hub restarted, the network was gone), it missed what
Kodi said before, and Kodi does not tell later. What plays is then unknown (null) and the power `on`, also for the next
such video that follows by itself, and for one that starts within 3 s after the connection. It ends when Kodi gives a
title, when somebody pauses, resumes or stops it, or with a key through this plugin. A film of yours without any title
is unknown in the same way.

All else is reported as what plays. So a screensaver's video can still show as `playing`: when it has a title, or when
the box needs longer to start it. The other way around, a video without any title that somebody starts with another
remote within those 3 s shows as `idle`.

### Several players

Video counts most, then music, then pictures, also when it is paused. Music that plays on after a slideshow
ends stays. Between two tracks the old one stays until the new one is completely read, so the state does
not flicker to idle.

## Compatibility

The plugin runs on the Hub. It knows nothing of the box: no chip, maker, model or operating system, and no
code for one of them. What it needs is **Kodi 19 to 22** with port 9090 reachable from the Hub. There is no
check of the version, so an unofficial build is treated as any other Kodi.

**1. Based on Kodi's standard interface** (read in Kodi's source code, tested against a fake Kodi only):

- JSON-RPC over the WebSocket on port 9090, without a login.
- The methods `JSONRPC.SetConfiguration`, `JSONRPC.Ping`, `System.GetProperties`, `Application.GetProperties`,
  `Player.GetActivePlayers`, `Player.GetItem` and `Player.GetProperties`, and those of the commands.
- The notifications of players, volume, the screensaver and quitting. They only trigger a read, so a changed or missing
  detail in one does little harm.

**2. Expected to work, not verified:**

- Every box on CoreELEC's [list of supported devices](https://wiki.coreelec.org/coreelec:devsupported),
  when it runs Kodi 19 to 22: those of Banana Pi, Beelink, BuzzTV, Hardkernel (Odroid), Khadas, Libre
  Computer, Minix, Radxa and Ugoos.
- Unofficial CoreELEC builds, such as P3i.
- LibreELEC, and Kodi on other Linux systems, Windows, macOS and Android.
- Kodi 23 is not a target: it changes notifications.

What can differ from box to box, and why nothing here counts on it: whether and when a shutdown or sleep is
announced, what the network port does while the box sleeps, how long a restart takes, whether Wake-on-LAN
works, and how fast Ethernet or Wi-Fi comes back. Only a shutdown that Kodi announces itself can be `off`; all else
ends in `unknown` until Kodi can be read again.

**3. Tested on a real device:**

| Device | System | Kodi | Result |
|---|---|---|---|
| Ugoos AM6B+ | CoreELEC, P3i build | 21.3 | In part. With a Hub (4.1.3, versions 0.1.0 to 0.1.3): connecting, a restart (unknown), an orderly shutdown (off), on again, the pace of the tries after a refusal, `PowerOn` and a toggle, a film, a screensaver, 7 of the keys, and held arrows in a list, a menu and a film. Without a Hub: connecting, the state of films, no position while a film loads, a restart, an orderly shutdown, and 16 of the 22 commands worked. Volume and mute with a soundbar are unknown, and a screensaver video is idle, as meant. Not tested: a shutdown that fails, sleep (this box offers none), music, live TV |

The restart and the shutdown on that box, on 1 January 2027, with the plugin on a computer in the same network:

| What was done | What Kodi said | What was reported |
|---|---|---|
| Restart from Kodi's menu | `System.OnQuit`, exit code 66 | `unknown` at once, never `off`; `on` when Kodi was back and read |
| Power off with an infrared remote | `System.OnQuit`, exit code 64, with `canshutdown` true | `off` within 0.1 s. The box was silent after 7 s; the check after 10 s found the box silent and the router there, so it stayed `off` for the 4 minutes until the box was on again. Then `unknown`, and `on` once Kodi was read |

The box was really off. The router's address was given by hand there; that the plugin finds it on a Hub is not tested. Kodi
was ready 24 s before the plugin tried again; it waited up to 30 s between two tries then. The shorter times
it has now were not tried on that box.

A result counts for that device and build only; it does not move the others out of list 2.

## How it behaves

- One connection per device, kept open. Next to the notifications it reads everything again every minute
  while something is loaded, every 5 minutes when idle, and every 5 s while winding.
- After 20 s of silence it asks Kodi for a sign of life; without one in 5 s it connects again.
- Without a connection it tries after 1 and 2 s, then every 5 s. A try that nothing answers takes 3 s more. After Kodi said
  that it goes, the first try comes after 10 s.
- It waits only 1 s between two tries when Kodi may be starting, for at most 60 s:
  - after a try that was refused: the box runs, and Kodi may be on its way. A refusal is never `on`;
  - after the Hub sent a `PowerOn` of this Kodi device by another way, such as infrared (`command_sent`).
- A power toggle does not count as that. The Hub says `toggle` when it cannot tell where one goes, and `on` also for one
  that an activity expects to switch the box on. So the plugin wants both: the direction `on` and the name `PowerOn`.
- At most one report in 2 s, and one every 25 s without a change. A shutdown, and the volume after a volume key, do
  not wait for those 2 s, only for the 1.1 s the Hub needs between two reports.
- The Hub tells when its devices were saved (`config_changed`), and the plugin reads them at once. A connection to a
  Kodi whose address did not change stays. On firmware without plugin events it reads them once a minute.
- The times are constants at the top of `kodi.c`, not settings. They are design values for Kodi in general:
  a single box that behaves differently is no reason to change them.
- Log: `/tmp/plugins/kodi.log`. It has the value of `canshutdown` for each connection.

## Test

`scripts/run_host_tests.sh` runs `test_fake_kodi.py` against fake Kodis, a fake Hub and a fake router, in eleven
parts: what is reported (`state`), the commands, compared with `devices/kodi.json` (`keys`), who the volume keys work on
(`sound`), held arrows (`scroll`), screensavers (`saver`, `joins`), a film that loads
(`loading`), a changed device list (`config`), changes at every point of a read (`races`), quitting and sleep (`leaving`), lost or dead connections
(`outages`), when it tries to connect (`retry`) and shutdowns (`shutdown`, `slow` and
`wakes`, with 2 s in place of 10 s). `test_kodi.c` checks the
times of a real build, the tries on a clock of its own and, where the user may, a real echo request.
