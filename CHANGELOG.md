## 1.3.1 (2026-12)

- Signed with Developer ID and notarized by Apple. macOS opens the app without the Open Anyway step, and the Location prompt for the Wi-Fi name no longer comes back after each update: ad hoc builds changed identity with every version, so macOS forgot the answer. Expect the prompt once more after installing 1.3.1.

## 1.3 (2026-12)

- Battery health in the battery panel: beside the charge ring, health (full charge against design capacity) and cycles against the rated count, each with a bar, and the full charge in mAh ("7,929 / 8,579 mAh"). The tile header shows the condition: Normal, or Service recommended below 80 % or when the battery reports a permanent failure. The normal and airy panels show the same in their Health card. The cycle count moved from the tile header to the health column.

## 1.2 (2026-12)

- Loading states: before a module's first sample, its dropdown shows the panel's shape in skeleton form under a soft shimmer, with the module title, and the values fade in over it. Modules a Mac lacks still say "Not supported on this Mac".
- Network: the latency rows and the public IP lookup show skeleton slots while they wait for an answer.
- Cleaner: a gliding loader bar while scanning, and skeleton rows while it measures categories and findings, lists apps and their leftovers, reads login items and actions, or writes advice.
- Reduce Motion keeps the skeletons and the loader still.
- Bubbles: the rounded background behind menu bar items can be switched on or off from any item's right-click menu (Bubbles, with a checkmark), from a checkbox next to the menu bar preview in Settings, or in Settings > General. It applies to every item at once.

## 1.1 (2026-11)

- Release builds: hardened runtime, Developer ID signing and notarization in `build.sh`, a Homebrew cask, and a distribution guide (docs/distribution.md).
- Vitals Lite: a Mac App Store edition from the same code, sandboxed and limited to public APIs (no processes, sensors, power, SSD health or cleaner). See docs/appstore.md.
- Dense dropdown style by default for new configs: a 296 pt graphite panel (light panel in light mode) with rings, small bars and monospaced values. Stored configs keep their density, and the normal and airy densities keep the old layout.
- CPU dropdown folds GPU in as three rings (usage, memory, temperature). The GPU menu bar item opens the CPU panel.
- Memory dropdown: pressure pill, rings, page ins and outs, and swap.
- Disk dropdown: volume rings, activity graph, and per-process read and write rates.
- Network dropdown: interface rows, and the public IP stays opt-in.
- Sensors dropdown: rings, a full temperature list that scrolls past 9 rows, fans, and system power.
- Battery dropdown: a 12 hour history of 48 bars of 15 minutes, kept in memory.
- New data: per-process disk read and write, memory page ins and outs, system power from the SMC `PSTR` key, and the battery history.
- Menu bar: values in 12 pt monospaced digits, tighter padding and element gap, network on two rows by default, and sensors shown as a stacked TMP label with the hottest value.
- Settings window rebuilt: an icon rail, a live preview stage with an item popover (style, metric, width 16 to 96, colour, remove), drag to reorder, a plus button to add items, and an inspector for colours, process count, graph range and sections. Editing a colour on a preset theme keeps the preset's other colours.
- Docs: dropdown screenshots for all seven modules, dark and light, generated from fixture data.
- Network: interfaces show their readable name ("Wi-Fi", "Ethernet") instead of the BSD name, in the interface list and the headers.
- Battery history is kept across launches in `battery-history.json` next to the config file. It is saved each time a 15 minute slot closes.
- Dense CPU: uptime is a row of the Details tile and no longer has its own empty card in Customize.
- Docs: process icons in the generated memory and disk shots no longer fall back to the generic icon.
- Rings, core bars, process share bars and battery bars glide to new values (off with Reduce Motion).
- Graph hover: the hovered bar stays bright, each series gets a dot, and the chip lists every series with its colour. The battery history has hover too.
- Battery history projects the charge to empty or full with the estimated time.
- Cores tile: a Now / 60s switch shows a per-core heatmap of the last minute, with hover per cell.
- Temperature rows: 5 minute sparklines and cool to hot gradient bars.
- Menu bar alerts: per-module warning and critical levels colour the value amber then red (battery: when low). Off by default, set in the inspector.
- CPU: per cluster and GPU clocks from IOReport, in the dense Details and GPU tile, sampled only while the CPU panel is open.
- Disk: internal SSD health from the NVMe SMART data (wear, data written and read, temperature, errors), read hourly and when the panel opens. Read and write operations per second in the Activity tile.
- Network: a Latency tile with router round trips and opt-in internet round trips and loss, over unprivileged ICMP every 5 s while the panel is open. Wi-Fi band in the interface row, with channel, width, rate, SNR and PHY in a hover chip.
- Battery: charge rate in watts and adapter details. A Devices tile lists Bluetooth accessory batteries when macOS reports them.
- Sensors: a thermal state pill; serious and critical states raise the sensors alert.
- Cleaner: a new window, opened from the Settings rail or the disk dropdown, with four tabs. Analyze scans the home folder by category (caches, logs, developer files, Trash, old installers, mail and message attachments, iOS backups, app leftovers, large old files, duplicates). Clean previews the selection and moves it to the Trash. Uninstall lists apps by size with their leftovers, and the leftovers of apps already deleted. Optimize lists login items and maintenance actions.
- Cleaner safety: nothing is deleted, items go to the Trash. Every move needs a preview the user saw (a token valid 5 minutes). Paths are resolved before checks, and a denylist keeps out Keychains, iCloud Drive, Mail, Messages, Photos, contacts, calendars, `.ssh`, `.gnupg` and `.git`. A journal records counts and bytes, never file names. A running app cannot be uninstalled.
- Cleaner engine: `vitals-agent`, a Go helper inside the app bundle that talks JSON-RPC over a private Unix socket. It walks the disk in parallel and counts allocated blocks, so APFS clones and hard links are not counted twice.
- Cleaner advice: Apple's on-device model explains each finding, ranks them, writes a short plan and flags categories that grew since the last scan. Without Apple Intelligence the rule text is used instead. Claude can be turned on in Settings as an opt-in, off by default; it gets anonymised paths only, and the API key stays in the Keychain. The advice never selects items.

## 1.0 (2026-10)

First release.

- Seven modules, each with its own menu bar item and dropdown: CPU, GPU, memory, network, disk, battery and sensors (temperatures and fans). An optional Combined item packs several modules into one slot.
- Menu bar elements per module: framed graph, bars, pie, text, icon, stacked label and capsule gauge. Add, remove and reorder them in Settings, with a live preview using real data.
- Dropdowns with a history graph (1 min, 10 min, 1 h range, hover crosshair), per-core rings grouped by cluster, top processes, load average, uptime, interface list, Wi-Fi name and signal, local IP addresses, and shortcuts to Activity Monitor, Console, Terminal and System Information.
- Wi-Fi name needs Location permission (a macOS rule), asked once, the first time the Network dropdown opens. Declined, the dropdown shows "Wi-Fi" without the name.
- A module that fails to sample keeps its last values, drawn dimmed until it reads again.
- Public IP lookup on demand, from a button, never polled.
- Three themes: System, Cocaine and Custom (accent, series colours, corner radius, text weight).
- Per-module update interval (0.5 to 10 s), bits or bytes for network, Celsius or Fahrenheit, toggles for each dropdown section, launch at login, import and export of the whole config as JSON.
- Universal binary (Apple silicon and Intel), macOS 15 or later, ad-hoc signed. Tested on Apple silicon only; Intel, including its temperature keys, is untested.
- Measured against `top`, `vm_stat`, `netstat`, `iostat`, `ioreg` and `pmset`; CPU use stays under 1 % with all modules on (see docs/accuracy-2026-10.md).
