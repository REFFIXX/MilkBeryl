<p align="center">
  <img src="media/banner.svg" width="100%" alt="MilkBeryl. The Beryl, polished. For the GL-MT1300: small router, big trips. Coming Soon.">
</p>

<p align="center">
  <b>A small stone, polished until it shines.</b><br>
  Same milk, smaller glass. No account. No cloud.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-Coming%20Soon%E2%84%A2-ffd866?style=flat-square&labelColor=2d2a2e" alt="Coming Soon">
  <a href="https://openwrt.org"><img src="https://img.shields.io/badge/base-OpenWrt-78dce8?style=flat-square&labelColor=2d2a2e" alt="Based on OpenWrt"></a>
  <a href="https://milkflint.dk/demo4/"><img src="https://img.shields.io/badge/taste%20it-live%20demo-a9dc76?style=flat-square&labelColor=2d2a2e" alt="Live demo"></a>
  <a href="https://milkflint.dk"><img src="https://img.shields.io/badge/website-milkflint.dk-ab9df2?style=flat-square&labelColor=2d2a2e" alt="milkflint.dk"></a>
</p>

<h2><img src="https://img.shields.io/badge/%E2%97%8F-ff6188?style=flat-square" alt=""> Coming Soon™</h2>

The **GL.iNet Beryl (`GL-MT1300`)** has been around the world in many backpacks. It still has three gigabit ports, USB 3.0, and a slot for a microSD card. **MilkBeryl** will give it a second life: stock **OpenWrt**, open Wi-Fi drivers, and the smooth UI of the Flints.

It follows **[MilkFlint4](https://github.com/REFFIXX/MilkFlint4)**, just like **[MilkFlint2](https://github.com/REFFIXX/MilkFlint2)** does: new features and fixes are made there first, and then they trickle down to here.

<table>
  <tr>
    <td width="50%"><a href="https://milkflint.dk/demo4/#/dashboard"><img src="media/home.png" alt="Home: ping, internet, Wi-Fi, and devices"></a></td>
    <td width="50%"><a href="https://milkflint.dk/demo4/#/vlans"><img src="media/vlans.png" alt="VLANs and Ports: a map of the sockets on the router"></a></td>
  </tr>
</table>

<p align="center"><sub>This is MilkFlint4, where it all comes from. <b><a href="https://milkflint.dk/demo4/">▶ Click around in the live demo</a></b>, no router needed.</sub></p>

<h2><img src="https://img.shields.io/badge/%E2%97%8F-fc9867?style=flat-square" alt=""> What we want to bring to the Beryl</h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <p><b>🧳 Your network travels with you</b><br>
      Your phones and laptops know one Wi-Fi: yours. The Beryl joins the hotel, and everything else just works.</p>
    </td>
    <td width="50%" valign="top">
      <p><b>🪶 Light on purpose</b><br>
      Only what a small router needs, so it stays quick. The heavy extras are yours to add.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><b>💾 Room on a microSD card</b><br>
      A card in the slot gives space for more packages, logs, and files.</p>
    </td>
    <td width="50%" valign="top">
      <p><b>🔐 A private line on public Wi-Fi</b><br>
      <b>WireGuard</b> with a kill switch, and your own network at home from anywhere.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><b>🛟 You can’t lock yourself out</b><br>
      A change that cuts you off goes back by itself. That matters most when you are far from home.</p>
    </td>
    <td width="50%" valign="top">
      <p><b>🌱 Easy to use</b><br>
      Clear words, and a <b>Why?</b> where a choice matters. It works as well on a phone as on a big screen.</p>
    </td>
  </tr>
</table>

<h2><img src="https://img.shields.io/badge/%E2%97%8F-78dce8?style=flat-square" alt=""> The router</h2>

<table>
  <tr>
    <th width="150"></th>
    <th align="left">GL.iNet Beryl (<code>GL-MT1300</code>)</th>
  </tr>
  <tr>
    <td width="150"><b>Processor</b></td>
    <td>MediaTek MT7621A, 2 × MIPS 1004Kc at 880 MHz</td>
  </tr>
  <tr>
    <td width="150"><b>Memory</b></td>
    <td>256 MB DDR3</td>
  </tr>
  <tr>
    <td width="150"><b>Storage</b></td>
    <td>32 MB flash, and a microSD slot</td>
  </tr>
  <tr>
    <td width="150"><b>Wi-Fi</b></td>
    <td>Wi-Fi 5: 2.4 GHz up to 400 Mbit/s, 5 GHz up to 867 Mbit/s (MT7615D)</td>
  </tr>
  <tr>
    <td width="150"><b>WAN</b></td>
    <td>1 × 1 Gbit/s</td>
  </tr>
  <tr>
    <td width="150"><b>LAN</b></td>
    <td>2 × 1 Gbit/s</td>
  </tr>
  <tr>
    <td width="150"><b>USB</b></td>
    <td>1 × USB 3.0, for a disk, a modem, or a phone</td>
  </tr>
  <tr>
    <td width="150"><b>Controls</b></td>
    <td>Reset button and a mode switch</td>
  </tr>
  <tr>
    <td width="150"><b>OpenWrt</b></td>
    <td><code>ramips/mt7621</code>, <code>glinet_gl-mt1300</code></td>
  </tr>
</table>

> [!NOTE]
> **32 MB is a small glass.** The full MilkFlint image is more than twice that size, so MilkBeryl gets a slim image of its own. Big programs such as AdGuard Home and Tailscale will need the microSD card.

<h2><img src="https://img.shields.io/badge/%E2%97%8F-ffd866?style=flat-square" alt=""> The road to milk</h2>

- [x] 🧪 Prove it on one router: **[MilkFlint4](https://github.com/REFFIXX/MilkFlint4)**
- [x] 👯 Prove it can move to another: **[MilkFlint2](https://github.com/REFFIXX/MilkFlint2)**
- [x] 🐧 OpenWrt supports the Beryl
- [x] 🔍 Teach the UI to find out what a router can do
- [ ] 🔧 Make the milk fit: a slim image for 32 MB of flash
- [ ] 🧩 Extra packages on the microSD card
- [ ] 🧭 Build the first image for the `GL-MT1300`
- [ ] 🧳 **Travel mode**: join the hotel Wi-Fi in a few clicks, with its login page
- [ ] 🤖 Test every change by itself, before it gets to your router
- [ ] 🤝 First testers with a Beryl
- [ ] 🚀 First release
- [ ] 🥛 Milk for everyone :D :D

There is nothing to flash yet, and no date. It comes when it is smooth.

<h2><img src="https://img.shields.io/badge/%E2%97%8F-ab9df2?style=flat-square" alt=""> The milk family</h2>

| Firmware | Router | What it is | Status |
|---|---|---|---|
| [MilkFlint4](https://github.com/REFFIXX/MilkFlint4) | Flint 4 (`GL-BE14000`) | Wi-Fi 7 router, where it all starts | **[Ready](https://github.com/REFFIXX/MilkFlint4/releases/latest)** |
| [MilkFlint2](https://github.com/REFFIXX/MilkFlint2) | Flint 2 (`GL-MT6000`) | Wi-Fi 6 router | **[Ready](https://github.com/REFFIXX/MilkFlint2/releases/latest)** |
| [MilkBeryl7](https://github.com/REFFIXX/MilkBerylBeryl7) | Beryl 7 (`GL-MT3600BE`) | Travel router with Wi-Fi 7 | [Beta](https://github.com/REFFIXX/MilkBerylBeryl7/releases) |
| [MilkBerylAX](https://github.com/REFFIXX/MilkBerylAX) | Beryl AX (`GL-MT3000`) | Travel router with Wi-Fi 6 | [Beta](https://github.com/REFFIXX/MilkBerylAX/releases) |
| **MilkBeryl** | Beryl (`GL-MT1300`) | Small travel router with a microSD slot | You are here |
| [MilkBrume2](https://github.com/REFFIXX/MilkBrume2) | Brume 2 (`GL-MT2500 / A`) | Security gateway without Wi-Fi | [Beta](https://github.com/REFFIXX/MilkBrume2/releases) |
| [MilkUI](https://github.com/REFFIXX/MilkUI) | Any OpenWrt router | The UI as a package | [Beta](https://github.com/REFFIXX/MilkUI/releases) |

<h2><img src="https://img.shields.io/badge/%E2%97%8F-a9dc76?style=flat-square" alt=""> Want to help?</h2>

- ⭐ **Star the repo** to hear when the milk is served.
- 💬 **[Open an issue](https://github.com/REFFIXX/MilkBeryl/issues)** if you have a Beryl and want to test, or to tell us what you would miss the most.
- 🧈 Have a Flint 2 or Flint 4? You can have the whole thing **today**: [MilkFlint2](https://github.com/REFFIXX/MilkFlint2) · [MilkFlint4](https://github.com/REFFIXX/MilkFlint4)

<br>

<p align="center">
  <b>Smooth. Milky. AMAZE AMAZE.</b><br>
  <sub>MilkBeryl is a community project for <a href="https://openwrt.org">OpenWrt</a>, and not made by GL.iNet or the OpenWrt project.</sub>
</p>
