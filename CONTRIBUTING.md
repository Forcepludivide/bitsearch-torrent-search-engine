<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=1,19,8&height=240&section=header&text=BITSEARCH&fontSize=75&fontColor=ffffff&animation=fadeIn&fontAlignY=42&desc=The%20Fastest%20Torrent%20Search%20Engine&descAlignY=68&descSize=22&descAlign=50" width="100%"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&size=22&duration=2800&pause=1000&color=10B981&center=true&vCenter=true&width=750&lines=Search+millions+of+torrents.;Real-time+DHT+crawling.;No+ads.+No+tracking.+Just+results." alt="Typing SVG"/>

<br/><br/>

<a href="https://share.google/VxZQ5mLYln3HZSJaL">
  <img src="https://github.com/user-attachments/assets/6bed5af3-f1d8-4fc5-8ebf-e7f30390fe5b" width="852" height="96" alt="download-banner"/>


<br/><br/>

<img src="https://img.shields.io/badge/version-4.5.0-10B981?style=flat-square&logo=semanticrelease&logoColor=white"/>
<img src="https://img.shields.io/badge/Next.js-14+-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/license-MIT-10B981?style=flat-square&logo=opensourceinitiative&logoColor=white"/>
<img src="https://img.shields.io/badge/downloads-91K%2B-047857?style=flat-square&logo=github&logoColor=white"/>
<img src="https://img.shields.io/badge/status-stable-06D6A0?style=flat-square&logo=checkmarx&logoColor=white"/>

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🔍 The Ultimate Torrent Search

**BitSearch Torrent Search Engine** is a powerful, open-source DHT (Distributed Hash Table) crawler and search interface. 

Unlike traditional torrent sites that rely on user uploads and are constantly taken down, BitSearch crawls the BitTorrent DHT network directly. This means it indexes torrents as they are created in real-time. It provides a clean, ad-free interface to search for movies, TV shows, software, and games.

Built with modern web technologies, it delivers lightning-fast search results, magnet links, and detailed metadata (file lists, sizes, seeders/leechers). It includes a built-in proxy to bypass ISP blocks and supports advanced search filters like size, date, and file type.

> 💡 **Why use BitSearch?** Because you deserve a fast, reliable, and privacy-focused way to find files. No pop-ups, no fake download buttons, just the magnet links you need.

<br/>

<table align="center" width="100%" style="border-collapse: collapse; border: 1px solid #10B981; border-radius: 10px;">
<tr style="background-color: #022C22; color: #10B981;">
<th align="center" width="25%" style="padding: 15px;">⚡ DHT Crawler</th>
<th align="center" width="25%" style="padding: 15px;">🔗 Magnet Links</th>
<th align="center" width="25%" style="padding: 15px;">🛡️ Proxy Support</th>
<th align="center" width="25%" style="padding: 15px;">📊 Seeders/Leechers</th>
</tr>
<tr>
<td align="center" style="padding: 15px; color: #ddd;">Indexes torrents in real-time from the network.</td>
<td align="center" style="padding: 15px; color: #ddd;">Click to copy magnet links instantly.</td>
<td align="center" style="padding: 15px; color: #ddd;">Built-in Cloudflare worker to bypass blocks.</td>
<td align="center" style="padding: 15px; color: #ddd;">Live health stats for every torrent.</td>
</tr>
</table>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ⚡ Why This Engine Stands Out

<div align="center">

| 🧩 **The Challenge** | 💡 **Our Solution** | 📈 **The Result** |
|:---|:---|:---|
| Torrent sites are full of ads | **Clean, minimalist UI** | Fast, distraction-free searching |
| Sites go down frequently | **P2P DHT architecture** | No central point of failure |
| Fake torrents and malware | **Hash verification** | Only real files are indexed |
| Hard to filter results | **Advanced query builder** | Find exactly what you want |

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🎯 Core Features

<div align="center">

| 🔍 **Instant Search** | 🗂️ **Categories** | 📱 **Mobile Ready** |
|:---:|:---:|:---:|
| Search millions of torrents in milliseconds | Filter by Movies, TV, Music, Games, etc. | Fully responsive interface for phones |

| 🌙 **Dark Mode** | 🔗 **Magnet Links** | 📈 **Popularity Sort** |
|:---:|:---:|:---:|
| A sleek dark theme built-in | One-click copy to clipboard | Sort by seeders to find healthy files |

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🖼️ Engine Interface

<div align="center">

<img width="1280" height="720" alt="BitSearch-Alternatives-1 (1)" src="https://github.com/user-attachments/assets/cc5286dd-fb06-4a1d-9cb5-051d853822a1" />

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🚀 Quick Start

> **Three steps. Under two minutes. No installation required.**

### 1️⃣ Open the web app
Click the **Get App** button at the top of this README to open the search engine.

### 2️⃣ Search for a title
Type the name of the movie, game, or software you are looking for.

### 3️⃣ Copy the magnet
Click the magnet icon next to the result to copy the link, then paste it into your torrent client (like qBittorrent).

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ⚙️ How It Works

<div align="center">

| Layer | Responsibility | Tech |
|:---|:---|:---|
| 🕷️ **DHT Crawler** | Listens to BitTorrent network traffic | `Node.js` |
| 🗄️ **Database** | Stores torrent hashes and metadata | `Elasticsearch` |
| ⚡ **Backend API** | Handles search queries | `FastAPI` |
| 🖥️ **Frontend UI** | Beautiful search interface | `Next.js` |

</div>

The crawler connects to thousands of DHT nodes globally. It intercepts `announce_peer` requests and extracts the info hash, which it then uses to fetch the metadata (file list, size) from the network.

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🧠 Pro Tips

<table align="center" width="100%">
<tr>
<td width="50%">

**For safe downloading**
- 🛡️ Always use a VPN when downloading torrents.
- 📉 Sort by "Seeders" to get the fastest downloads.
- 📁 Check the file list before downloading.
- ⚠️ Avoid torrents with 0 seeders (dead files).

</td>
<td width="50%">

**For developers**
- 🚀 Self-host the crawler to index specific categories.
- 🗄️ Use the API to build your own client.
- 🌐 Deploy the frontend on Vercel for free.
- 🔄 Keep the Elasticsearch index updated.

</td>
</tr>
</table>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ❓ Frequently Asked Questions

<details>
<summary><b>Is this legal?</b></summary>

The search engine itself is legal (it just indexes public DHT data). However, downloading copyrighted material via BitTorrent may violate local laws. Use this tool responsibly and respect copyright holders.
</details>

<details>
<summary><b>Do I need to install anything?</b></summary>

No. The search engine runs entirely in your browser. You only need a torrent client (like qBittorrent or Transmission) to download the files.
</details>

<details>
<summary><b>Why are some torrents missing?</b></summary>

The DHT network is vast. Our crawler might not have indexed every single torrent yet. Search for exact titles or use alternative spellings to get better results.
</details>

<details>
<summary><b>Does it track my searches?</b></summary>

No. BitSearch does not log IP addresses or search queries. Your privacy is our top priority.
</details>

<details>
<summary><b>How do I report a bug?</b></summary>

Open an issue on the GitHub repository. Include the search query you used and a screenshot of the error.
</details>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 📜 License & Disclaimer

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

<br/>

<div align="center">

<a href="https://share.google/VxZQ5mLYln3HZSJaL">
  <img src="https://github.com/user-attachments/assets/6bed5af3-f1d8-4fc5-8ebf-e7f30390fe5b" width="852" height="96" alt="download-banner"/>
</a>

<br/><br/>

**⭐ If this engine found your files — star the repo!**

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=1,19,8&height=140&section=footer&text=Search.+Find.+Download.&fontSize=22&fontColor=10B981" width="100%"/>

</div>