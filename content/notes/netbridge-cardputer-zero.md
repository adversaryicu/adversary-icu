+++
title = "NetBridge: Portable Wi-Fi Tap on the Cardputer Zero"
date = "2026-11-28"
draft = false
summary = "Field note on NetBridge, an on-demand inline Wi-Fi tap and browser-based traffic inspector built for the M5Stack Cardputer Zero."
tags = ["netbridge", "cardputer-zero", "network-tap", "traffic-analysis", "mitmproxy"]
+++

**Repository:** [github.com/adversaryicu/Netbridge](https://github.com/adversaryicu/Netbridge)

I built [NetBridge](https://github.com/adversaryicu/Netbridge) to turn an M5Stack Cardputer Zero into a pocket-sized Wi-Fi network tap. Launching it from APPLaunch brings up an isolated hotspot bridged to Ethernet so I can inspect traffic from a test device, and pressing `ESC` shuts everything down and restores my previous Wi-Fi connection.

<figure>
  <img src="/images/netbridge-screen-preview.png" alt="NetBridge Cardputer Zero 320x170 framebuffer onboarding screen" loading="lazy">
  <figcaption>Figure 1: The Cardputer Zero onboarding screen showing the AP SSID, masked passphrase, setup URLs, and stop control.</figcaption>
</figure>

Putting an inline tap on the network path lets me see what actually leaves a device, including not just browser requests, but desktop software, mobile apps, background updaters, and games. Instead of jumping straight to reverse engineering, I can live-sandbox an application on the tap, approve the device in the browser, and observe what it transmits and how much data it sends back and forth across HTTP, HTTPS, WebSocket, and raw TCP, while filtering out OS noise, searching payloads, and exporting captures for deeper analysis.

<figure class="breakout">
  <img src="/images/netbridge-inspector-preview.jpg" alt="NetBridge browser-based Traffic and Application Inspector interface" loading="lazy">
  <figcaption>Figure 2: The browser-based Traffic & Application Inspector showing live flows, category filters, and request details.</figcaption>
</figure>

Because hotspot control and inline traffic redirection require elevated network privileges, NetBridge isn't packaged for the Cardputer Store. The source and SSH install script are on [GitHub](https://github.com/adversaryicu/Netbridge) under a noncommercial license for testing devices you own or are authorized to administer. If you have a Cardputer Zero, give it a try and open a pull request, feature request, or [issue on GitHub](https://github.com/adversaryicu/Netbridge/issues) if you run into anything.
