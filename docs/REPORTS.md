# Anonymous reports

Evolve can send one small report a day about the PC it runs on. It is **off by default**, you are asked once
in Setup, and you can see every byte before anything is sent. This page says what the report holds, what it never
holds, when it is sent, and how to turn it off.

## What it is for

Two things:

1. Basic facts: which Evolve version and Windows version people use, roughly what hardware, and which settings
   (switches) are used. That tells the project what is worth testing and which switches nobody touches.
2. A census of **input devices**: the USB wireless dongles of mice, keyboards and headsets, and Bluetooth devices,
   by vendor id and product id. Reading a wireless device's battery needs a different protocol for each
   vendor. The census shows which devices people really have, so the project builds support for those first
   instead of guessing. Nothing about batteries is read or sent by the report itself.

## Opt-in

- The setting is **Help improve Evolve by sending automated anonymous reports**. It is off until you switch it on.
- Setup asks once, on the page that lists the changes of a **new** installation, with a box that is not ticked.
  An update or a repair keeps the choice you already made and does not ask again. An unattended install
  (`/install-user /quiet`) leaves it off.
- Change it any time in Evolve Settings > **About** > **Reports**. "Reset preferences" keeps your choice.
- Only the installed copy of Evolve takes part, and only in a build that carries the update key (the same rule
  as automatic updates). A copy that runs without being installed never sends a report. A build
  without the key contains the code but never runs it.
- While the setting is off nothing is sent, no reports file is created and no extra process is started.

## What is sent

The report is a small JSON document (at most 64 KB, usually 2 to 10 KB), sent over HTTPS to
`updates.evolveperf.com`. Schema 1:

| Field | Meaning | Example |
|-------|---------|---------|
| `schema`, `product` | The format version and the product, always `1` and `evolve-explorer` | `1` |
| `install` | The random install id (see below) | `0123456789abcdef0123456789abcdef` |
| `app.version` | Evolve version, three numbers | `0.1.1` |
| `app.label` | Prerelease label, empty for a final release | `alpha` |
| `app.channel` | The update channel this installation follows | `alpha` or `stable` |
| `app.mode` | `desktop` when Evolve is registered as your sign-in shell, otherwise `explorer` | `desktop` |
| `os.build` | Windows build number | `26200` |
| `os.revision` | Windows update revision (the number after the dot in "26200.7171") | `7171` |
| `os.arch` | Architecture of the PC | `x64`, `arm64`, `x86` |
| `hardware.cores` | Logical processors | `16` |
| `hardware.ram_gb` | Memory in whole gigabytes | `32` |
| `hardware.gpu` | PCI vendor ids of the graphics adapters, four hex digits each | `["10de"]` |
| `displays[]` | For each monitor: `width`, `height` in pixels, `hz` refresh rate, `scale` in percent | `2560, 1440, 240, 100` |
| `features` | The Evolve switches and small numbers: setting name and value, `true`/`false` or a whole number | `{"updateAuto":true,"wallFps":60}` |
| `devices[]` | The input devices, one entry per model (see below) | |

Each entry of `devices`:

| Field | Meaning | Example |
|-------|---------|---------|
| `bus` | `usb`, `bluetooth` (classic) or `ble` (Bluetooth LE) | `usb` |
| `vid`, `pid` | Vendor id and product id, four hex digits each | `046d`, `c547` |
| `maker`, `name` | **USB only**: the strings the manufacturer wrote into the device. Empty for Bluetooth | `Logitech`, `USB Receiver` |
| `battery` | `true` when Windows itself knows a battery level for the device | `false` |
| `audio` | `true` when the same USB device also has an audio function (a headset dongle) | `false` |
| `collections[]` | What kind of device each interface is: `page` and `usage` (HID usage page and usage, four hex digits) and the sizes in bytes of its `in`, `out` and `feature` reports | `ff00`, `0001`, `7`, `7`, `0` |

A complete example:

```json
{"schema":1,"product":"evolve-explorer","install":"0123456789abcdef0123456789abcdef",
 "app":{"version":"0.1.1","label":"alpha","channel":"alpha","mode":"desktop"},
 "os":{"build":26200,"revision":7171,"arch":"x64"},
 "hardware":{"cores":16,"ram_gb":32,"gpu":["10de"]},
 "displays":[{"width":2560,"height":1440,"hz":240,"scale":100}],
 "features":{"updateAuto":true,"wallFps":60},
 "devices":[{"bus":"usb","vid":"046d","pid":"c547","maker":"Logitech","name":"USB Receiver","battery":false,"audio":false,
   "collections":[{"page":"ff00","usage":"0001","in":7,"out":7,"feature":0}]}]}
```

Which devices are listed: the USB and Bluetooth devices that Windows presents as HID (human interface devices)
and that are connected now. Touchpads on an internal bus, virtual devices and devices without a vendor id are left
out. Devices are only asked what they are; Evolve never reads input from them, writes to them or requests
reports from them. Which settings count as `features` is decided by the kind of setting: switches, choices from a
list and small numbers such as a frame-rate limit. Text, paths, names, colors, window positions and sizes are never
included.

## What is never sent

- Files, file names, folder names or paths, the contents of any folder, your tabs, search terms or history.
- Your user name, PC name, account, SID, domain or e-mail address.
- Serial numbers of any device.
- **Bluetooth names and Bluetooth addresses.** A Bluetooth device name is one its owner typed ("Anna's headphones"),
  so it is never read. Bluetooth devices appear only as vendor id, product id and the fields above.
- USB or Bluetooth device paths, device instance ids and container ids.
- Your IP address is part of any network connection, but the server does not store it (see below).
- Anything that appears in no row of the tables above.

## When it is sent

About once every 24 hours, plus a random delay of up to 4 hours so that PCs do not all report at the same
moment. The first report comes at the earliest a few minutes after Evolve started, and only while the setting
is on. Reports work whether or not automatic updates are on. After a failure Evolve waits 1 hour, then 2, 4 and
so on, never more than 72 hours; when the server refuses a report (HTTP 400, 404 or 413) it is not tried again
before the next day. On a metered connection nothing is sent unless "Download updates on metered connections" is
on; Evolve looks again a few hours later.

The request is made by a short-lived process, `Evolve Explorer.exe /report-send`, that has no window, so the
network code never runs inside the desktop or the taskbar. The request is an HTTPS `POST` to
`https://updates.evolveperf.com/explorer/report/v1` with the header `User-Agent: EvolveExplorer/<version> (<label>)`
(the same as an update check) and `Content-Type: application/json`. No cookies, no credentials, no redirects, no
other headers. The answer is `204` with no content, and Evolve ignores the body of any answer.

## The install id

A report needs a name so that the server can keep the latest report of an installation instead of counting it
again every day. That name is the **install id**: 32 random hex digits from the system's cryptographic random number
generator (`BCryptGenRandom`), created when the first report is sent. It is **not** derived from your hardware, user
name, SID, machine GUID or anything else, so it cannot be recomputed or tied to you. It is stored only in
`reports\state.txt` beside the installed program. When you switch reports off, it is deleted; switching on later
makes a new, unrelated id. Uninstalling Evolve deletes it as well.

## See what is sent

- **Before** anything is sent: Evolve Settings > About > Reports > **Show what is sent**. Evolve builds the report as it
  would be sent right now and opens it in Notepad. Nothing is sent when you press the button. Until the first
  report has created an id, the `install` field shows zeros. The file is `reports\preview.json`, or a file in
  your temporary folder while the `reports` folder does not exist yet.
- **After**: `reports\last-report.json` beside the installed program (`%LOCALAPPDATA%\Evolve\Explorer\reports`) holds
  exactly the bytes of the last report that the server accepted.

## Turning it off

Switch off Evolve Settings > About > Reports > **Help improve Evolve by sending automated anonymous reports**.
From then on nothing is sent. Evolve also starts `Evolve Explorer.exe /report-forget`, which asks the server to delete
everything stored under your install id (one try; if you are offline at that moment the server still deletes your
data automatically after 180 days without a report) and then deletes the state file, `last-report.json` and
`preview.json` from your PC. Uninstalling Evolve deletes the `reports` folder as well. Editing `helpImprove=0` into
`settings.ini` by hand also stops reports, but does not ask the server to delete anything.

## On the server

The reports go to the project's own server, the one that also serves updates. A small service accepts a report
only if it matches the format above exactly; anything else is refused, never stored as it arrived. It keeps, in one
SQLite file on that server:

- the **latest report** of each install id, and the device models in it, for counting;
- the **days** on which an install id reported (no times of day), to count how many installations use which version;
- no IP addresses: the web server in front of it does not pass them on and the service does not read them.

An install id that has not reported for 180 days is deleted with everything stored for it. Nothing is shared with
third parties.
