# MetroVPN for Android

Official release hub for **MetroVPN** (`site.metrodens.vpn`) — fast, battery-friendly VPN client for **Metro Dens**.

---

## 📱 Download APK (`v1.5.6`)

Go to the **[Latest Release (v1.5.6)](https://github.com/Metro-dens/MetroVPN-for-Android/releases/tag/v1.5.6)** and pick the APK for your Android device (**Android 6.0+ & Android TV**):

| Phone Type | File to Download | Size |
|---|---|---|
| **Most Android Phones (2018–2026) — Recommended** | `MetrodensVPN-1.5.6-arm64-v8a.apk` | ~16 MB |
| **Older / Budget 32-bit Android Phones** | `MetrodensVPN-1.5.6-armeabi-v7a.apk` | ~16.5 MB |
| **Not sure which phone you have? (Universal)** | `MetrodensVPN-1.5.6.apk` | ~28 MB |

---

## ✨ What's New in `v1.5.6`

- **Hotspot Proxy Sharing Fixed for iOS, Windows & Android TV:**
  - Rewrote the embedded PAC auto-config server (`PacHttpServer`) to be **100% zero-DNS** (removing blocking `isInNet` DNS lookups that hung/timed out on zero-rated SIMs), removed the invalid `SOCKS5` PAC keyword rejected by Windows WinHTTP, and added `/wpad.dat`, absolute-form URI, and `/health` support.
  - Fixed Android 13–16 hotspot broadcast reception (`RECEIVER_EXPORTED`) and background polling so Xray's SOCKS5 UDP IP automatically syncs when Mobile Hotspot turns on after VPN connects (fixing Android TV / full-tunnel UDP drops).
  - Added LAN & `10.x` SoftAP subnet TUN exclusions on **Android 6–12** (via complement IPv4 routes) and **Android 13–16**, enabled `routeOnly: true` on `http-in` sniffing for clean `CONNECT` tunnels, and added a **Server IP Only** copy button + 4-platform Setup Guide (`iOS` | `Windows` | `TV` | `Android`).

---

## ✨ Previously in `v1.5.5`

- **Auto-Updater & Security Hardening:** Fixed ABI asset matching for universal `MetrodensVPN-<version>.apk` releases, enforced `Metro-dens/MetroVPN-for-Android` allowlist and SemVer prerelease ordering, and avoided proxy retries after signature verification failures.
- **Full Xray-core `v26.12.22` Schema & Config Codec Fixes:** Completed `mKCP` (`finalmask.udp` `mkcp-legacy`) and `QUIC`/`H3` (`xhttp` `stream-one`) migrations, stripped private quota data when sharing QR codes, fixed VMess gRPC exports & Trojan password spaces, and pruned stale shared config cache files.
- **UI & Diagnostics Polish:** Live profile binding in Edit/QR dialogs, storage-failure Retry banner, landscape `displayCutout` insets, scrollable Update dialog, Diagnostics Logs Copy confirmation, Hotspot copy/PAC guards, and Settings Reset confirmation.

---

## ✨ Previously in `v1.5.4`

- **Xray-core `v26.12.22` Upgrade & Flat Outbound Schema:** Upgraded embedded `AndroidLibXrayLite` from `v26.11.9` to `v26.12.22`, migrated VLESS, VMess, Trojan, and Shadowsocks outbounds to `v26.12.22`'s flat `settings` schema, and migrated legacy `h2` transport configs to `xhttp` `stream-one`.

---

## ✨ Previously in `v1.5.3`

- **UI & Release Packaging Polish:** Resized Speed tab icon, enlarged QR preview with centered red wolf emblem, screen-fit logs and QR dialogs, and renamed release APKs to `MetrodensVPN-<version>[-<abi>].apk`.

---

## ✨ Previously in `v1.5.2`

- **Fixed Allow Insecure TLS Error (Xray-core v26.11.9):** Xray-core v26.x removed `"allowInsecure": true`. MetroVPN now automatically fetches and caches the server's leaf X.509 SHA-256 certificate fingerprint over a protected TLS handshake (`TlsCertPinFetcher`) and emits `"pinnedPeerCertSha256"` (`pcs`) so self-signed and mismatched-SNI configs connect cleanly with zero errors.
- **Exit IP, Country Flag & Ping Moved to Servers Swipe-Left:** Removed the IP/flag/ping pill from the Home screen for a cleaner layout and added it as a swipe-left panel on server cards in the **Servers** tab (with tap-to-copy IP, live ping refresh, and one-tap menu access; swipe right keeps Data Quota).
- **Clean Flat 2D Material 3 Expressive Power Button & Shield Checkmark:** Replaced the flat grey square disconnected toggle with a pure flat 2D Material 3 Expressive 4-sided cookie + calm outer track (morphing 4 → 8 → 12 lobes) and fixed the connected shield icon with an `EvenOdd` cutout so the checkmark stays razor-sharp.
- **Reworked Settings Tab Icons:** Rebuilt Settings icons into clean, cohesive Material 3 Rounded 24dp vectors with uniform optical weight and `EvenOdd` cutouts.
- **Wolf-Only QR Code:** Removed the white rounded-corner square and box border around the centered wolf logo in generated QR codes — only the transparent red MetroVPN wolf emblem sits cleanly in the center.
- **Stability & Bug Fixes:**
  - Fixed spurious VPN auto-reconnect drops when both Wi-Fi and Mobile Data are enabled (`MetroVpnService` `NetworkCallback`).
  - Protected saved configs from transient lock-screen/Direct-Boot `AndroidKeyStore` errors in `ProfileStorage`.
  - Fixed `EditProfileDialog` for `gRPC` `serviceName` editing and filtered Split Tunneling `+ SL Telco & Banks` presets to installed apps only.
  - Guarded against post-disconnect ghost notifications, added Cloudflare `204` fallback for tunnel verification, prevented stuck ping spinners, and added tap-to-focus + screenshot center-crop in the QR scanner.

---

## ✨ Previously in `v1.5.1`

- **Fixed "Show QR Code" Crash in Servers Tab:** Fixed an immutable `Bitmap` allocation bug in `QrHelper.generateQrBitmap` that threw `IllegalStateException` when drawing the centered MetroVPN app icon onto the QR code, and added resilient error handling in `ProfileQrDialog`.
- **Fixed Thick Upper Bar on Notch / Punch-Hole Phones:** Removed duplicate top `displayCutoutPadding()` below the status-bar-padded Top App Bar (now applies display-cutout insets horizontally only for landscape) and slimmed down the top bar padding and split-button height.
- **Unique Icons Across the Entire App:** Replaced duplicate/aliased icons with dedicated vector icons — **Speed** tab now uses a speedometer, **Tunnel Nodes** uses a server rack (distinct from the **Fastest** bolt), **Edit Node** uses a pencil, **Show QR** uses a clean QR matrix (distinct from the QR viewfinder scanner), **Allow Insecure TLS** uses an unlocked padlock, **Ad & Tracker Blocker** uses a block symbol, **DNS Resolver** uses a cloud-DNS icon, **TUN MTU** uses a packet-width icon, **Haptics** uses a vibrating phone icon, **About & Diagnostics** uses an info icon, **Reset Tunnel Settings** uses a restore icon, and the QR Scanner torch uses a flashlight icon.

---

## ✨ Previously in `v1.5.0`

- **QR Code Scanner Fix + Branded App Icon in QR Codes:**
  - Fixed false `"Camera In Use"` blocks on multi-camera phones (now tracks only the primary back camera), upgraded live CameraX analysis resolution to `1280×720` with continuous center autofocus and a **Flashlight/Torch** toggle, and added multi-pass ZXing decoding (`HybridBinarizer` → `GlobalHistogramBinarizer` → inverted dark-mode pass + center-crop retry) for reliable live & gallery scanning.
  - Embedded the **MetroVPN app icon** centered inside generated QR codes using High (`H` — 30%) error correction so shared QR codes look sharp and scan cleanly.
- **No More "Clear App Data" — Auto-Recovery & Self-Healing Storage:**
  - Added automatic **Network Switch Auto-Reconnect** (`ConnectivityManager.NetworkCallback`) so switching between Wi-Fi and mobile data cleanly recovers the VPN tunnel instead of hanging on dead sockets.
  - Self-heals corrupted/invalidated `AndroidKeyStore` blobs and invalid DNS/MTU settings automatically, guards OS null-intent service restarts, and adds one-tap **Reset Tunnel Settings** in **Settings → About & Diagnostics** (resets network settings & clears temp cache without deleting your saved configs).
- **Allow Insecure TLS (Global & Per-Node) + In-App Config Editor:**
  - Promoted **Allow Insecure TLS** into **Settings → VPN & Connection** to make self-signed or mismatched-SNI configs work immediately, plus added **Edit Node** in each server's `⋮` menu to rename nodes and tweak Address, Port, SNI, Host, Path, VCN, and per-node **Allow Insecure TLS**.
- **6 New Flagship Features:**
  - **Android Quick Settings Tile + Live Speed in Persistent Notification** (`↓ / ↑ / Total`, paused automatically when screen is off).
  - **Real Tunnel Verification + Exit IP & Country Flag** clickable badge on the Home screen.
  - **Custom Per-App Split Tunneling Picker** with search and one-tap **+ SL Telco & Banks** preset.
  - **One-Tap "Fastest" Server Auto-Connect** in the **Servers** tab (pings nodes, sorts by latency, and connects to the lowest-latency server).
  - **Ad & Tracker Blocker** powered by AdGuard DNS (`94.140.14.14` / `94.140.15.15`).
  - **Cleaner, Decluttered Settings:** Removed redundant/harmful toggles (duplicate Strict VCN switch, non-interactive DNS Leak row, IPv6 dual-stack toggle, LAN bypass toggle, Auto-Update toggle, duplicate Speed Test link, and fake device fingerprint footer).

---

## ✨ Previously in `v1.4.5`

- **One-Tap Automatic Config Switching:** Tapping another server config in the **Servers** tab while connected (or connecting) now automatically disconnects the current tunnel and reconnects to the newly selected config—no manual disconnect needed. Hardened `MetroVpnService` with clean TUN/port teardown and cancellation guards for rapid switching.
- **Copy URL in Servers Tab:** Added a **Copy URL** action (alongside crisp Material 3 icons for every menu item) in each server node's overflow (`⋮`) menu to copy `vless://`, `vmess://`, `trojan://`, or `ss://` links directly to the clipboard, with proper VMess Base64 JSON, IPv6 bracketing, and `%20` fragment encoding on canonical rebuilds.
- **Battery, CPU & Reliability Optimizations:**
  - Stopped idle 60fps animations on the Home hero toggle and status dot when inactive, reused `Path` objects, and deferred Servers wavy-bar phase reads to the Canvas draw phase so server cards no longer recompose at 60fps.
  - Paused the Home session timer and Settings hotspot IP polling automatically when backgrounded (`repeatOnLifecycle`).
  - Offloaded 640×640 QR code bitmap generation off the Main Thread, bounded bulk ping concurrency to 4 concurrent probes (`Semaphore(4)`), parallelized GitHub/manifest update checks, switched `MetroLogStore` to O(1) `ArrayDeque` with keyed `LazyColumn` rows, made config imports atomic, and cleaned orphan starred IDs on profile deletion.

---

## ✨ Previously in `v1.4.2`

- **Accurate Speed Test Upload & High-Speed Download Engine:**
  - **4x Server-Acknowledged HTTP/1.1 Upload:** Uses 4 parallel HTTP/1.1 POST chunk streams (128 KB initial, adaptive up to 1 MB) and counts bytes strictly after `200 OK` server acknowledgement, discarding the first 1.3s warm-up window, driving the live gauge via a 1s sliding window, and computing final Upload Mbps from steady-state confirmed bytes / duration.
  - **Instant Socket Cleanup & Idle Battery Fix:** Immediately aborts all active sockets with `SO_LINGER(true, 0)` on completion, Stop, or ViewModel teardown, cleans up `SSLSocket` on TLS handshake/hostname verification failures, and stops the idle 60fps `withFrameMillis` loop when the gauge is idle.
  - **8x Parallel Download & Warm Keep-Alive Ping/Jitter:** Keeps 8 isolated TCP download streams, warm keep-alive latency/jitter probes, and a 0–1000+ Mbps gauge curve.
- **Android 8+ VPN Service & Error Lifecycle Hardening:**
  - Synchronously satisfies `startForegroundService()` on `ACTION_RESTART_HOTSPOT` and null-profile `ACTION_START` before stopping, displays `"MetroVPN Connecting…"` while handshaking, clears active profile/foreground state on stop, preserves `VpnStatus.ERROR` across failed tunnel `onDestroy()`, and splits UI banner vs VPN error snackbars so stale VPN errors never shadow app snackbars.
- **Xray Routing, Delay Tests & Multi-Protocol Fixes:**
  - Passes active `MetroSettings` into delay tests and merges ping/speed-test latencies atomically; restricts `tlshello` fragment outbound/`dialerProxy` to TCP TLS/Reality profiles (skipping Shadowsocks and UDP `kcp`/`quic`); sanitizes comma/wildcard VCN before HTTP `Host` headers; enforces RFC1918 direct rules whenever Hotspot Sharing is enabled; defaults VMess TLS SNI to single host when blank; URL-decodes Shadowsocks `method%3Apassword` credentials; live-reconnects VPN when tunnel settings change; stops VPN if the active profile is deleted; and clears stale update APK paths if signature verification rejects them.
- **QR, Share-to-Import, Updater, Storage & UI Polish:**
  - Synchronizes ZXing `MultiFormatReader`, downscales QR bitmaps > 1440px, and offloads gallery QR decoding to `Dispatchers.IO` with bitmap recycling.
  - Adds Android Share (`ACTION_SEND`) support for `.mv` files and config text plus `ClipData` URI permissions when sharing `.mv` files.
  - Hardens `PacHttpServer` (`reuseAddress = true`, `finally` reset, exception isolation), `AppUpdateChecker` (requires real `.apk` asset, Android TV safe installer launch, validated redirects), and `ProfileStorage` (self-healing invalidated AndroidKeyStore keys).
  - Offloads Hotspot IP scanning off the Main Thread, adds direct one-tap server switching on HomeScreen (`Active: <server> • Tap to switch to <selected>`), fixes protocol/import/Google DNS (`8.8.8.8`) labels and empty-filter tap-to-clear on ServersScreen, skips redundant `NO_PROXY` quota passes after clean VPN responses, and adds an **Open Source Licenses** notice in **Settings → About**.

---

## ✨ Previously in `v1.4.1`

- **High-Speed Multi-Connection Speed Test Engine:** Upgraded to 8 parallel isolated TCP download streams with warm keep-alive ping/jitter, 1.5s slow-start warmup discard, steady-state trimming, and a `0 → 1000+ Mbps` gauge curve.

---

## ✨ Previously in `v1.4.0`

- **Video Call Camera Conflict Fix:** Fixed a CameraX lifecycle leak where opening/closing the QR scanner kept the device camera locked to `MainActivity` until the MetroVPN app was closed. MetroVPN now immediately unbinds CameraX on scan, dialog close, `onPause`, and `onStop`, and detects active video-call cameras (`CameraManager.AvailabilityCallback`) so ongoing video calls never get blocked.

---

## ✨ Previously in `v1.3.9`

- **Universal Haptics on Every Android Device:** Switched hardware vibrator pulses to `USAGE_MEDIA` with multi-motor `VibratorManager` fallback and full ERM/LRA drive amplitude so tactile haptics fire reliably across Samsung, Xiaomi MIUI/HyperOS, Oppo/Realme, Vivo, Motorola, and Pixel even when system Touch Feedback is off.
- **VLESS TLS SNI Auto-Verification Fix:** Automatically populates `verifyPeerCertByName` (`address,sni`) for domain-based VLESS TLS links that use spoofed ISP SNIs (`sni=st1.zoom.us`) without an explicit `&vcn=` parameter, fixing TLS handshake failures.
- **Full Multi-Protocol & Multi-Transport Support:** Added support for **VMess (`vmess://`)**, **Trojan (`trojan://`)**, and **Shadowsocks (`ss://`)** alongside **VLESS (`vless://`)**, plus **TCP+HTTP, WebSocket, gRPC, XHTTP, SplitHTTP, HTTPUpgrade, H2, mKCP, and QUIC**.

---

## ✨ Previously in `v1.3.8`

- **Hotspot Share & Android TV 11 Fixes:**
  - Fixed HTTP proxy half-close stalls (`uplinkOnly: 2`, `downlinkOnly: 5`, `handshake: 8`, `connIdle: 300`) that caused Android TV Wi-Fi Manual Proxy to hang on "Connecting...".
  - Fixed SOCKS5 UDP relay (`socks-in` now binds and advertises the real Hotspot LAN IP instead of `127.0.0.1`) so full-tunnel UDP/DNS/QUIC works on Android TV via SOCKS5 (`:10808`).
  - Switched Xray routing `domainStrategy` to `AsIs` and removed `; DIRECT` PAC fallback to eliminate carrier DNS stalls and silent fallback onto normal Mobile SIM data.
  - Added instant Hotspot Gateway IP auto-detection (excluding cellular/IMS/P2P interfaces like `pdp0`, `seth_lte0`, `epdg0`, `p2p-wlan0-0`), serialized FGS-safe Hotspot proxy restarts, Android 13+ LAN `excludeRoute`, and live **`PROXY READY`** status verification in Settings.
  - Added native **Android TV** launcher & feature compatibility (`LEANBACK_LAUNCHER`, non-required touchscreen) plus an in-app **Android TV Setup (Stop SIM Data Leak)** guide.

---

## ✨ Previously in `v1.3.7`

- **Security Hardening & Vulnerability Audit Fixes:**
  - Verified downloaded update APK package ID, monotonic `versionCode`, and signing certificate SHA-256 against the installed app, plus HTTPS GitHub-only allowlist for update URLs and redirects.
  - Encrypted saved VPN profiles (`profiles_json`) at rest with Android Keystore AES-256-GCM (auto-migrating existing profiles) and added Android 12+ `dataExtractionRules` / `fullBackupContent` backup exclusions.
  - Fixed Android 6.0/7.0 (`minSdk 23`) crashes (`Base64` & `contentLengthLong` `[NewApi]` Lint errors resolved to 0 errors).
  - Hardened Hotspot PAC HTTP server against JS injection and header/thread DoS, blocked SSRF private/loopback/metadata IPs & redirects in quota lookups, and redacted UUIDs/keys from in-app logs.

---

## ✨ Previously in `v1.3.6`

- **Redesigned Glowing Wavy Speedometer & Scalloped Medallion UI:** 12-lobe Material 3 Expressive scalloped medallion, glowing 28-cycle flowing sine-wave arc (`0 → 500 Mbps` logarithmic scale) with 6° split-gap inactive track, leading tip dot, active-phase metric card highlights, and live **Test Data Cost** breakdown (`↓ MB · ↑ MB`).
- **Ookla / Fast.com-Grade Multi-Stream Speed Test:** 8-sample unloaded ping, RFC 3550 jitter, and packet loss % probes, 4-stream parallel download saturation with trimmed outlier filtering and concurrent **Loaded Ping** measurement, plus 3-stream real HTTP `POST` upload throughput testing.
- **Data Quota Sync Fix & Auto-Refresh:** Fixed Data Quota syncing over active VPN tunnels (via proxy/direct fallback) and IP/VCN server nodes, plus automatic quota refresh right after connecting.
- **Cancellable In-App Auto-Update & Installer:** Proxy-aware in-app APK downloader with live progress bar, **Cancel**, and **Browser** fallback controls.
- **Xiaomi MIUI / HyperOS & Android 13+ Haptics Fix:** Added `FLAG_IGNORE_GLOBAL_SETTING`, `VibrationAttributes.USAGE_TOUCH` (Android 13+), and `AudioAttributes.USAGE_ASSISTANCE_SONIFICATION` (Android 8–12) plus full haptic triggers across hero toggle, Settings rows, switches, navigation bar, and server swipe cards.
- **Settings About Tab & Telegram Links:** Expandable **About** tab above **Build Version & Updates** with direct links for **@MetroVpnPaidProof** (Channel) and **@Metrodens_bot** (Bot).
- **Material 3 Expressive + Slide-Right Data Quota + Hotspot Share:** Shape-morphing hero toggle, Hotspot Share in Settings, swipe right on server cards for Data Quota, compact QR camera + Gallery upload, Airtel & Mobitel filters, and Android 6.0+ (`minSdk 23`) support.

---

## 🛡️ Install Guide (Play Protect)

When installing directly outside the Play Store, Android may show a prompt before installing:
1. Tap **Scan app** (takes ~5 seconds to verify).
2. Tap **Install**.

---

## 💬 Official Channels

- Bot & VIP Plans: **[@Metrodens_bot](https://t.me/Metrodens_bot)**
- Updates & Notices: **[@METRODENSVPN](https://t.me/METRODENSVPN)**
- Speed Proofs: **[@MetroVpnPaidProof](https://t.me/MetroVpnPaidProof)**
