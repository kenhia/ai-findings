# One Black Screen, Five Different Bugs

**Date:** 2026-08-29
**Setting:** Installing Kubuntu 26.04.1 LTS on a Microsoft Surface Studio 1
(2016: i7-6820HQ, GTX 980M, and a gorgeous 4500×3000 PixelSense panel), driven
entirely over ssh from another machine once the screen went dark. The user
watched the panel; the agent drove the box.

## The mechanism

A black screen is the least informative failure state a computer has. Every
layer of the display stack — kernel driver, mode-setting, GL presentation,
compositor, login manager, session routing — collapses to the *same pixel
state* when it fails. Debugging it by theory means guessing which layer died;
every wrong guess costs a reboot-and-squint cycle.

What worked instead: **ladder a crude visual witness up the stack, one layer
at a time**, and let a human eyeball confirm each rung. Each witness is
deliberately dumb — the dumber the witness, the fewer layers it depends on:

| Rung | Witness | Depends on | Result on this machine |
|---|---|---|---|
| 1 | Backlight glow in a dark room | panel power | ✅ lit |
| 2 | `Xorg -retro` + `xsetroot -solid white` | kernel driver + modeset + 2D | ✅ white screen |
| 3 | `glxgears` in a window | + OpenGL presentation | ✅ spinning gears |
| 4 | `sddm-greeter-qt6 --test-mode` | + Qt Quick rendering | ❌ black → found bug #2 |
| 5 | Full session login | + compositor + session routing | ❌ black → found bugs #3 and #4 |

Two details made the ladder work. First, **run the witnesses on a
hand-started bare X server**, not the login manager's — that separates "the
stack can display" from "the product configured the stack correctly" (on this
machine, every hand-run test passed while every SDDM-managed screen was
black, which is itself a diagnosis). Second, in a dark room, **paint the
screen white**: it turns the panel into its own flashlight and cleanly
separates "no backlight" from "no image" — two different bug classes that
look identical in daylight.

The payoff: what presented as one stubborn black screen was **five unrelated
bugs**, each of which would have been quick alone, and none of which could be
seen while the others were in the way.

## The five bugs

### 1. nouveau can't drive this panel

The open-source driver black-screens at KMS handoff on the GTX 980M with this
dual-tile panel (the 4500×3000 PixelSense is physically **two 2250×3000 eDP
tiles**). Both the live installer and the installed system hit it.
**Fix:** `nomodeset` to get through the install ("safe graphics" boot entry),
then the proprietary `nvidia-driver-580` — the legacy branch that still
covers Maxwell.

### 2. Qt 6 picks an RHI backend that renders black

`sddm-greeter-qt6` loaded its theme, created a full-screen view, logged zero
errors — and drew nothing. Qt 6 auto-selects a rendering backend (RHI);
whatever it picked on this driver/panel combination produces black frames
while raw GLX (`glxgears`) works fine. Forcing the backend fixed it:
`QSG_RHI_BACKEND=opengl` (as `GreeterEnvironment=` in the SDDM config and in
`/etc/environment` for the session). `QT_QUICK_BACKEND=software` also
rendered, which is what first proved the failure lived in Qt's GPU path.
*Not fully root-caused:* the greeter stayed intermittently black even with
the fix; autologin ended up bypassing it entirely.

### 3. Every fullscreen GL compositor presents black

kwin_wayland: black. kwin_x11 *with compositing*: black (with a distinctive
backlight blink as it took over). kwin_x11 with **compositing disabled**:
desktop appears. Meanwhile windowed GL and 2D X rendering were provably fine
on the same server. The suspicion is the driver's fullscreen flip path
presenting to a buffer the dual-tile scanout never shows — but that is a
hypothesis, not a verified cause. **Fix (workaround-grade):** X11 session
with `kwinrc → [Compositing] Enabled=false`. Costs: tearing and no desktop
effects; fine for this machine's job. *(This understanding did not survive
the next morning — see the addendum for the real mechanism.)*

### 4. SDDM's session choice is a three-layer precedence maze

Even with the fixes above, the machine kept launching the (broken) Wayland
session. Three separate mechanisms had to be defeated:

1. `/etc/sddm.conf` — the **main file outranks everything in
   `sddm.conf.d/`**, and the distro installer had written `Session=plasma`
   into it when autologin was ticked at install time.
2. `/var/lib/sddm/state.conf` — SDDM records the last session used and
   **rewrites it while running**, so editing it in place loses the race.
3. Kubuntu 26.04 ships Plasma **Wayland-only** by default; the X11 session is
   a separate install (`plasma-session-x11` + `kwin-x11`).

**Fix:** install the X11 session, `dpkg-divert` the Wayland
`plasma.desktop` out of existence (an option that doesn't exist can't be
selected by any layer), and set autologin in the *main* `/etc/sddm.conf`.

### 5. NVIDIA temporal dithering shimmers on this panel

With the desktop finally up, bright content flickered like a failing
fluorescent tube. NVIDIA's temporal dithering (faking color depth by
flickering pixel values) is visible on this panel. **Fix:**
`nvidia-settings --assign "[DPY:DP-0]/Dithering=2"` (and DP-1), persisted via
an autostart script. *Confounder noted:* the wallpaper was changed to a
darker image around the same time, which independently masks the effect.

## Sidebar: the NVMe that Linux cannot see

A Samsung 990 PRO installed in the Studio's M.2 slot is invisible to Linux:
the storage controller runs in Intel RST/RAID mode, which remaps the NVMe
device under the AHCI controller (`ahci: Found 1 remapped NVMe devices.
Switch your BIOS from RAID to AHCI mode to use them.`) — and the Surface UEFI
exposes **no AHCI toggle**. Windows sees such drives through Intel's RST
driver, which is why years of Windows use never revealed it. On this machine
class, Linux storage lives on the 2.5″ SATA bay, full stop.

## Ops footnote: the self-terminating ssh session

Twice during this session, `pkill -f <pattern>` run over ssh killed the ssh
session itself: the remote shell's command line *contains the pattern text*,
so `-f` (full-command-line match) matches the shell running the command and
kills it — which presents as a random connection drop and is very easy to
blame on the network. The old trick: write the pattern with a character class
(`pgrep -f "test[-]mode"`) so the pattern text no longer matches itself.

## The working recipe (Surface Studio 1, Kubuntu 26.04)

- `nvidia-driver-580`, Secure Boot off
- Plasma **X11** session (`plasma-session-x11`, `kwin-x11`); Wayland session
  dpkg-diverted away
- `kwinrc`: `[Compositing] Enabled=false`
- `QSG_RHI_BACKEND=opengl` in `/etc/environment` and SDDM's
  `GreeterEnvironment`
- SDDM autologin set in `/etc/sddm.conf` (the main file)
- NVIDIA dithering off on both tiles via autostart script
- Result: full 4500×3000 across both tiles, 150% scale, entirely usable

## Addendum — the real mechanism (2026-08-30)

The configuration above survived one evening and then failed the next morning
in a way that falsified bug #3's workaround-level understanding. After a power
cycle, the machine black-screened on *every* boot — including the bare-X
white-root witness that had passed all evening. Two observations settled it:

1. **The firmware drives this panel perfectly.** The vendor logo, GRUB (at
   the full 4500×3000, spanning both tiles), and the distro boot splash all
   display on every boot. The firmware's link training works.
2. **A ~50 ms flash of red stripes appears at the exact moment the NVIDIA
   driver takes over the display** — and everything after it is black. The
   driver's own eDP link retraining is what kills the panel. The evening's
   "works after the Nth restart" pattern was the driver's retrain
   *occasionally* sticking — a marginal operation masquerading as five
   different software behaviors.

The stable end state abandons driver mode-setting entirely: the desktop runs
on the firmware's framebuffer, which nothing may touch after boot. Kernel
command line `nomodeset nvidia-drm.modeset=0` — **both** are required:
`nomodeset` is ignored by the proprietary driver, and a `modprobe.d` override
loses alphabetically to the distro's own `nvidia-graphics-drivers-kms.conf`
(underscore-spelled `options nvidia_drm modeset=1`), so the kernel command
line is the only spelling that reliably wins. X is pinned to the `fbdev`
driver on simpledrm, rendering 4500×3000 via llvmpipe.

Costs, stated plainly: no GPU acceleration, and no brightness control at all
(the backlight device belonged to the NVIDIA KMS layer, and fbdev exposes no
gamma — `xrandr` reports "Gamma size is 0"). For an occasional-use desk
machine, both were judged acceptable against a display that reliably exists.

Two more mechanisms surfaced on the way here:

- **Suspend wedges the machine unrecoverably** — a stuck suspend froze
  systemd's manager so hard that `systemctl reboot --force` returned
  "Transport endpoint is not connected" and only a wall-unplug recovered it.
  Sleep targets are now masked at the systemd level.
- **A desktop settings change that doesn't persist is a time bomb**: power
  settings configured in the GUI never reached disk (no `powerdevilrc` was
  written), so the defaults — including auto-suspend — silently came back.

## Caveats

- **n = 1**, one machine, one evening. Versions: Kubuntu 26.04.1, kernel
  7.0.0-30, Plasma/kwin 6.6.4, NVIDIA 580.173.02.
- Bug #3's original mechanism guess (fullscreen flip vs. dual-tile scanout)
  was **falsified the next morning** — the addendum's driver-link-retraining
  finding replaces it, and likely explains the greeter's residual flakiness
  in bug #2 as well.
- Bug #5's improvement is confounded with a wallpaper change, as noted.
- The five-way split is honest, not tidy: bugs #1–#3 are all "GPU stack vs.
  unusual panel," but they live in three different codebases (nouveau, Qt,
  kwin/driver presentation) with three different fixes. Bug #4 is pure
  configuration archaeology and would bite on ordinary hardware too.
