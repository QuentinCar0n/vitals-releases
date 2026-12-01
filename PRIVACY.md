# Vitals privacy policy

Last updated: November 30, 2026

This policy covers Vitals and Vitals Lite (on the Mac App Store as "Vitals: Menu Bar Monitor").

## Data we collect

None. Vitals has no account, no analytics, no ads, no tracking and no server of its own. The readings it shows (CPU, GPU, memory, network, disk, battery) stay on your Mac. Your settings are stored in a file on your Mac and never leave it.

## Network use

Vitals only reaches the network when you ask it to:

- **Public IP.** When you click Show, Vitals sends one HTTPS request to ipapi.co, which answers with your public IP address and country. The answer is shown and kept in memory only. ipapi.co sees that request like any website would.
- **Internet latency.** Off by default. When you turn it on, Vitals sends ping (ICMP echo) packets to the host you choose (1.1.1.1 by default) every 5 seconds while the panel is open.

Router latency stays on your local network.

## Location

macOS shows the Wi-Fi network name only to apps with Location access. Vitals asks for it once, to show that name. It reads nothing else from Location Services and stores nothing.

## Full edition only

The full edition (downloaded from this repository, not the App Store) has a Cleaner. Its optional Claude advice is off by default. When you turn it on, it sends anonymised paths and sizes to Anthropic with your own API key, which stays in your Keychain. File names are never sent in the clear and the Cleaner journal records counts and bytes only.

## Contact

Questions: open an issue at https://github.com/QuentinCar0n/vitals-releases/issues
