# 🎬 Awesome Live Streaming & Video Infrastructure 🚀

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Live-Streaming-Video-Infrastructure/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Live-Streaming-Video-Infrastructure?style=social" alt="GitHub_Stars" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Live-Streaming-Video-Infrastructure/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Live-Streaming-Video-Infrastructure?style=social" alt="GitHub Forks" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

<br/><br/>

<a href="#table-of-contents">
  <img src="assets/banner.svg" alt="Awesome Live Streaming Video Infrastructure Banner" width="100%" />
</a>

<p align="center">
  <b>A curated directory of high-performance live media servers, WebRTC SFUs, distributed transcoding pipelines, low-latency streaming engines, and video player SDKs.</b>
</p>

<sub>🌟 Star this repository if you find it helpful! 🌟</sub>

</div>

---

## 📑 Table of Contents

- [🌐 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Video Platforms](#️-saashosted-video-platforms)
- [🛠️ Open-Source Equivalents & Tools](#️-open-source-equivalents--tools)
  - [⚡ High-Performance Live Media Servers](#-high-performance-live-media-servers-rtmp--srt--webrtc--hls)
  - [📡 Real-Time WebRTC & Interactive Audio/Video SFUs](#-real-time-webrtc--interactive-audiovideo-sfus)
  - [📺 Self-Hosted Live Streaming & Broadcast Platforms](#-self-hosted-live-streaming--broadcast-platforms)
  - [🔄 Video Transcoding, Packaging & Edge Delivery Engines](#-video-transcoding-packaging--edge-delivery-engines)
  - [▶️ Streaming Clients, Protocols & Web Video Players](#️-streaming-clients-protocols--web-video-players)
- [📈 Star History](#-star-history)
- [💖 Support & Sponsorship](#-support--sponsorship)
- [🤝 Contributing](#-contributing)

---

## 🌐 Sector Overview & Market Dynamics

The global video streaming infrastructure and software market is valued at approximately **$8 billion to $45+ billion** (with the broader global video streaming ecosystem surpassing **$190+ billion**), expanding at a rapid **9% to 15% CAGR** propelled by live sports broadcasting, sub-second latency expectations, and edge computing.

Market dynamics reflect a **hybrid structure: highly fragmented at the application and developer tooling layer**—where hundreds of specialized media servers, real-time WebRTC SFUs, AI transcoding pipelines, and player SDKs flourish without a single dominant monopoly—yet **concentrated and oligopolistic at the physical cloud and CDN bandwidth foundation** (where hyperscalers like AWS, Cloudflare, Akamai, and Google Cloud command massive scale and structural economies of scale).

---

## ☁️ SaaS / Hosted Video Platforms

Commercial, cloud-hosted video APIs, managed live transcoding pipelines, enterprise OTT platforms, and real-time WebRTC networks. Sorted by company scale (market cap / valuation / revenue descending).

| Platform | Scale / Valuation | Starting Paid Tier Pricing | Free Tier / Trial Limits | Description |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Elemental MediaLive](https://amazon.com)** | ~$2.64T Market Cap (Parent Amazon; AWS revenue ~$100B+/yr) | Pay-as-you-go starting at ~$0.12/hour for basic SD encoding (input ~$0.05/hr + output ~$0.03/hr) | Free tier: 100 GB/month data transfer out across AWS; MediaLive has no permanent free encoding hours (idle resources billed ~$0.01/hr) | Managed broadcast-grade live video processing service by AWS for encoding high-volume streams into adaptive bitrate outputs. |
| **[Cloudflare Stream](https://cloudflare.com)** | ~$101.5B Market Cap (TTM Revenue ~$2.5B–$2.9B) | $5.00/month minimum subscription (includes 1,000 storage mins; delivery at $1.00/1,000 mins, live ingest at $0.75/1,000 mins) | Free tier: 100 minutes video storage and 10,000 minutes video delivery per month included on Cloudflare Pro/Business plans | Serverless live and on-demand video streaming platform integrating ingestion, encoding, storage, and global CDN delivery. |
| **[Twilio Live / Interactive Video](https://twilio.com)** | ~$27.5B Market Cap (TTM Revenue ~$5.8B) | Pay-as-you-go starting at $0.004 per participant minute for Video Group Rooms ($0.004/recorded min) | Free trial: $15.50 free trial balance on account signup; first 10 GB/day of media recording cloud storage is free | Cloud API platform for building scalable, interactive live audio/video rooms and low-latency HLS broadcasts. |
| **[Vimeo Enterprise](https://vimeo.com)** | ~$1.31B Market Cap (TTM Revenue ~$411M) | Self-serve plans start at $20/month (Starter billed annually); Enterprise tier is custom-quoted (~$400+/mo for Studio / custom annual contracts) | Free tier: Free plan includes 3 video uploads and up to 1 GB total storage (Enterprise requires sales demo/trial POC) | Cloud video hosting and live event broadcasting platform featuring enterprise security, analytics, and interactive webinars. |
| **[Mux](https://mux.com)** | ~$1.0B Valuation (Series D; ~$46M est. revenue) | Pay-as-you-go ($0/mo base; live input starts at $0.025/min, storage at $0.0024/min, delivery at $0.0008/min) or Launch Plan at $20/month ($100 credit) | Free tier: 100,000 delivery minutes/month, 10 stored video assets, and $20/month usage credit on Pay-As-You-Go (VOD testing) | Developer-first cloud video API for live streaming, just-in-time HLS/DASH encoding, adaptive bitrate delivery, and real-time video analytics. |
| **[Agora.io](https://agora.io)** | ~$280M Market Cap (TTM Revenue ~$152M) | Pay-as-you-go starting at $0.59 per 1,000 RTC minutes beyond free monthly allowance | Free tier: 10,000 RTC minutes free every month (voice/video/interactive live streaming), plus 1M signaling messages/month | Commercial real-time engagement (RTE) cloud network providing ultra-low-latency interactive live video, voice, and broadcast SDKs. |
| **[Brightcove](https://brightcove.com)** | ~$202M Market Cap (TTM Revenue ~$190M–$201M) | Custom quote-based annual enterprise contracts (typically starting at $500–$1,000+/month or $10,000+/year) | Free trial: 30-day trial limited to 5 video uploads and basic features; full features require sales demo | Enterprise cloud video platform for media companies and broadcasters offering live streaming, SSAI ad insertion, and OTT delivery. |
| **[Livepeer Studio](https://livepeer.studio)** | ~$55M Market Cap (Protocol FDV; ~$630K/yr protocol fees) | Growth Plan starting at $100/month minimum spend ($0.33 per 60 transcoding minutes) | Free sandbox tier: 1,000 transcoding minutes per month and 60 storage minutes per month for testing | Decentralized and cloud-hosted live video transcoding and streaming infrastructure powered by a distributed GPU network. |
| **[Wowza Video](https://wowza.com)** | Private (~$28M–$50M+ est. revenue; backed by Clearhaven Partners) | Starting at $25/month for pay-as-you-go / one-month plans (or $175/month annual plans) | Free trial: 30-day free trial limited to 5 stream processing hours, 10 concurrent viewers, 20-min max live stream duration, and 25 GB storage | Enterprise cloud streaming platform and managed media engine supporting ultra-low-latency WebRTC, SRT, and HLS workflows. |
| **[Dacast](https://dacast.com)** | Private (~$10M–$25M est. revenue; bootstrapped / seed-funded) | Starter Plan starting at $39/month (billed annually; 2.4 TB bandwidth/year, 500 GB storage) | Free trial: 14-day free trial capped at 10 GB bandwidth, 2 GB storage, and 1 channel | Commercial B2B live streaming and Video-on-Demand (VOD) hosting platform with white-label HTML5 players and monetization tools. |

---

## 🛠️ Open-Source Equivalents & Tools

Free and open-source software (FOSS) media servers, WebRTC SFUs, self-hosted streaming platforms, transcoding engines, and web players. Each category is sorted by GitHub Stars_Count in descending order.

### ⚡ High-Performance Live Media Servers (RTMP / SRT / WebRTC / HLS)

* **[SRS (Simple Realtime Server)](https://github.com/ossrs/srs)** [![Stars](https://img.shields.io/github/stars/ossrs/srs?style=social&color=white)](https://github.com/ossrs/srs/stargazers) - Industrial-grade, high-concurrency real-time video server supporting RTMP, WebRTC, HLS, HTTP-FLV, and SRT.
* **[MediaMTX](https://github.com/bluenviron/mediamtx)** [![Stars](https://img.shields.io/github/stars/bluenviron/mediamtx?style=social&color=white)](https://github.com/bluenviron/mediamtx/stargazers) - Zero-dependency, multi-protocol real-time media server and proxy supporting WebRTC, WHIP/WHEP, SRT, RTMP, RTSP, and LL-HLS.
* **[ZLMediaKit](https://github.com/ZLMediaKit/ZLMediaKit)** [![Stars](https://img.shields.io/github/stars/ZLMediaKit/ZLMediaKit?style=social&color=white)](https://github.com/ZLMediaKit/ZLMediaKit/stargazers) - High-performance, event-driven C++ RTSP/RTMP/HLS/HTTP-FLV/WebSocket-FLV/GB28181/WebRTC media server.
* **[NGINX-RTMP-Module](https://github.com/arut/nginx-rtmp-module)** [![Stars](https://img.shields.io/github/stars/arut/nginx-rtmp-module?style=social&color=white)](https://github.com/arut/nginx-rtmp-module/stargazers) - Battle-tested NGINX extension for RTMP live streaming, live transcoding, and HLS/DASH packaging.
* **[Livego](https://github.com/gwuhaolin/livego)** [![Stars](https://img.shields.io/github/stars/gwuhaolin/livego?style=social&color=white)](https://github.com/gwuhaolin/livego/stargazers) - Simple, efficient live video streaming server written in pure Go supporting RTMP, HLS, and HTTP-FLV.
* **[Node-Media-Server](https://github.com/illuspas/Node-Media-Server)** [![Stars](https://img.shields.io/github/stars/illuspas/Node-Media-Server?style=social&color=white)](https://github.com/illuspas/Node-Media-Server/stargazers) - Lightweight Node.js RTMP/HTTP-FLV/WS-FLV live media streaming server with reverse proxy support.
* **[Red5 Server](https://github.com/Red5/red5-server)** [![Stars](https://img.shields.io/github/stars/Red5/red5-server?style=social&color=white)](https://github.com/Red5/red5-server/stargazers) - Pioneering open-source media streaming engine written in Java supporting RTMP, RTSP, and WebRTC streaming.
* **[OvenMediaEngine](https://github.com/AirenSoft/OvenMediaEngine)** [![Stars](https://img.shields.io/github/stars/AirenSoft/OvenMediaEngine?style=social&color=white)](https://github.com/AirenSoft/OvenMediaEngine/stargazers) - Sub-second ultra-low latency streaming engine ingesting RTMP/SRT/WebRTC and outputting WebRTC and LL-HLS.
* **[LAL](https://github.com/q191201771/lal)** [![Stars](https://img.shields.io/github/stars/q191201771/lal?style=social&color=white)](https://github.com/q191201771/lal/stargazers) - High-performance, clean-architecture audio/video live streaming server and framework written in Go.
* **[MistServer](https://github.com/DDVTECH/mistserver)** [![Stars](https://img.shields.io/github/stars/DDVTECH/mistserver?style=social&color=white)](https://github.com/DDVTECH/mistserver/stargazers) - Modular, lightweight open-source media toolkit written in C++ handling adaptive streaming across multi-codecs.

---

### 📡 Real-Time WebRTC & Interactive Audio/Video SFUs

* **[LiveKit](https://github.com/livekit/livekit)** [![Stars](https://img.shields.io/github/stars/livekit/livekit?style=social&color=white)](https://github.com/livekit/livekit/stargazers) - Scalable, distributed WebRTC Selective Forwarding Unit (SFU) written in Go for real-time video, audio, data, and voice AI agents.
* **[Pion WebRTC](https://github.com/pion/webrtc)** [![Stars](https://img.shields.io/github/stars/pion/webrtc?style=social&color=white)](https://github.com/pion/webrtc/stargazers) - Pure-Go implementation of WebRTC stack, enabling low-level media servers, proxies, and decentralized nodes.
* **[Janus WebRTC Server](https://github.com/meetecho/janus-gateway)** [![Stars](https://img.shields.io/github/stars/meetecho/janus-gateway?style=social&color=white)](https://github.com/meetecho/janus-gateway/stargazers) - Modular, plugin-based WebRTC gateway written in C supporting video rooms, live broadcasts, and SIP integration.
* **[Mediasoup](https://github.com/versatica/mediasoup)** [![Stars](https://img.shields.io/github/stars/versatica/mediasoup?style=social&color=white)](https://github.com/versatica/mediasoup/stargazers) - Cutting-edge C++/Node.js/Rust WebRTC SFU library designed for high-density, low-latency multi-party video conferencing.
* **[Ant Media Server](https://github.com/ant-media/Ant-Media-Server)** [![Stars](https://img.shields.io/github/stars/ant-media/Ant-Media-Server?style=social&color=white)](https://github.com/ant-media/Ant-Media-Server/stargazers) - High-performance streaming engine delivering sub-0.5s ultra-low latency WebRTC, RTMP, and CMAF live broadcasts.
* **[Jitsi Videobridge](https://github.com/jitsi/jitsi-videobridge)** [![Stars](https://img.shields.io/github/stars/jitsi/jitsi-videobridge?style=social&color=white)](https://github.com/jitsi/jitsi-videobridge/stargazers) - Battle-tested WebRTC SFU component of the Jitsi ecosystem capable of routing thousands of video streams per server.
* **[OpenVidu](https://github.com/OpenVidu/openvidu)** [![Stars](https://img.shields.io/github/stars/OpenVidu/openvidu?style=social&color=white)](https://github.com/OpenVidu/openvidu/stargazers) - Developer-friendly platform for adding multi-party video calls and live broadcasting with ready-to-use SDKs.
* **[Galène](https://github.com/jech/galene)** [![Stars](https://img.shields.io/github/stars/jech/galene?style=social&color=white)](https://github.com/jech/galene/stargazers) - Lightweight, easily deployable WebRTC videoconferencing server written in Go designed for lectures and conferences.

---

### 📺 Self-Hosted Live Streaming & Broadcast Platforms

* **[PeerTube](https://github.com/Chocobozzz/PeerTube)** [![Stars](https://img.shields.io/github/stars/Chocobozzz/PeerTube?style=social&color=white)](https://github.com/Chocobozzz/PeerTube/stargazers) - Federated, ActivityPub-compatible video hosting and live streaming platform powered by WebTorrent P2P delivery.
* **[Streamlink](https://github.com/streamlink/streamlink)** [![Stars](https://img.shields.io/github/stars/streamlink/streamlink?style=social&color=white)](https://github.com/streamlink/streamlink/stargazers) - Command-line utility and Python library extracting live video streams from various services to local players.
* **[Owncast](https://github.com/owncast/owncast)** [![Stars](https://img.shields.io/github/stars/owncast/owncast?style=social&color=white)](https://github.com/owncast/owncast/stargazers) - Self-hosted, single-binary live video streaming and interactive web chat server built as a private alternative to Twitch.
* **[Restreamer (datarhei)](https://github.com/datarhei/restreamer)** [![Stars](https://img.shields.io/github/stars/datarhei/restreamer?style=social&color=white)](https://github.com/datarhei/restreamer/stargazers) - Complete live video streaming solution with web GUI to ingest RTMP/SRT and restream to YouTube, Twitch, and web.
* **[AzuraCast](https://github.com/AzuraCast/AzuraCast)** [![Stars](https://img.shields.io/github/stars/AzuraCast/AzuraCast?style=social&color=white)](https://github.com/AzuraCast/AzuraCast/stargazers) - Modern, full-featured self-hosted web radio management suite for live audio streaming, AutoDJ, and station management.
* **[Castopod](https://github.com/ad-aures/castopod)** [![Stars](https://img.shields.io/github/stars/ad-aures/castopod?style=social&color=white)](https://github.com/ad-aures/castopod/stargazers) - Open-source podcasting and live audio streaming platform built for the open Fediverse with ActivityPub.

---

### 🔄 Video Transcoding, Packaging & Edge Delivery Engines

* **[FFmpeg](https://github.com/FFmpeg/FFmpeg)** [![Stars](https://img.shields.io/github/stars/FFmpeg/FFmpeg?style=social&color=white)](https://github.com/FFmpeg/FFmpeg/stargazers) - The universal open-source multimedia framework for decoding, encoding, transcoding, muxing, filtering, and streaming.
* **[HandBrake](https://github.com/HandBrake/HandBrake)** [![Stars](https://img.shields.io/github/stars/HandBrake/HandBrake?style=social&color=white)](https://github.com/HandBrake/HandBrake/stargazers) - Open-source multiplatform video transcoder supporting batch conversions, hardware encoding (NVENC, QSV, VCN), and modern codecs.
* **[GStreamer](https://github.com/GStreamer/gstreamer)** [![Stars](https://img.shields.io/github/stars/GStreamer/gstreamer?style=social&color=white)](https://github.com/GStreamer/gstreamer/stargazers) - Flexible pipeline-based multimedia framework powering broadcast-grade live workflows, WebRTC, and hardware acceleration.
* **[GPAC](https://github.com/gpac/gpac)** [![Stars](https://img.shields.io/github/stars/gpac/gpac?style=social&color=white)](https://github.com/gpac/gpac/stargazers) - Open-source multimedia framework specializing in MP4/ISOBMFF packaging, Low-Latency DASH, HLS, and media processing pipelines.
* **[Shaka Packager](https://github.com/shaka-project/shaka-packager)** [![Stars](https://img.shields.io/github/stars/shaka-project/shaka-packager?style=social&color=white)](https://github.com/shaka-project/shaka-packager/stargazers) - Media packaging SDK by Google for VOD/Live DASH and HLS streams with multi-DRM Widevine and PlayReady encryption.
* **[Bento4](https://github.com/axiomatic-systems/Bento4)** [![Stars](https://img.shields.io/github/stars/axiomatic-systems/Bento4?style=social&color=white)](https://github.com/axiomatic-systems/Bento4/stargazers) - Comprehensive C++ class library and tools for parsing, packaging, and encrypting MP4, DASH, and HLS streams.
* **[go-livepeer](https://github.com/livepeer/go-livepeer)** [![Stars](https://img.shields.io/github/stars/livepeer/go-livepeer?style=social&color=white)](https://github.com/livepeer/go-livepeer/stargazers) - Official Go implementation of the Livepeer decentralized GPU live video transcoding node and broadcaster software.

---

### ▶️ Streaming Clients, Protocols & Web Video Players

* **[OBS Studio](https://github.com/obsproject/obs-studio)** [![Stars](https://img.shields.io/github/stars/obsproject/obs-studio?style=social&color=white)](https://github.com/obsproject/obs-studio/stargazers) - The industry-standard free and open-source software for live video recording, mixing, and RTMP/SRT/WHIP broadcasting.
* **[Video.js](https://github.com/videojs/video.js)** [![Stars](https://img.shields.io/github/stars/videojs/video.js?style=social&color=white)](https://github.com/videojs/video.js/stargazers) - World's most popular HTML5 web video player framework supporting HLS, DASH, live DVR, and an extensive plugin ecosystem.
* **[IJKPlayer](https://github.com/bilibili/ijkplayer)** [![Stars](https://img.shields.io/github/stars/bilibili/ijkplayer?style=social&color=white)](https://github.com/bilibili/ijkplayer/stargazers) - Cross-platform mobile video player framework for Android and iOS based on FFmpeg with hardware acceleration.
* **[Plyr](https://github.com/sampotts/plyr)** [![Stars](https://img.shields.io/github/stars/sampotts/plyr?style=social&color=white)](https://github.com/sampotts/plyr/stargazers) - Simple, lightweight, accessible and customizable HTML5, YouTube and Vimeo media player with HLS integration.
* **[HLS.js](https://github.com/video-dev/hls.js)** [![Stars](https://img.shields.io/github/stars/video-dev/hls.js?style=social&color=white)](https://github.com/video-dev/hls.js/stargazers) - Production-standard JavaScript library implementing HTTP Live Streaming (HLS) and Low-Latency HLS via MSE in browsers.
* **[Shaka Player](https://github.com/shaka-project/shaka-player)** [![Stars](https://img.shields.io/github/stars/shaka-project/shaka-player?style=social&color=white)](https://github.com/shaka-project/shaka-player/stargazers) - Google's open-source JavaScript library for adaptive media playback of DASH and HLS with multi-DRM support.
* **[dash.js](https://github.com/Dash-Industry-Forum/dash.js)** [![Stars](https://img.shields.io/github/stars/Dash-Industry-Forum/dash.js?style=social&color=white)](https://github.com/Dash-Industry-Forum/dash.js/stargazers) - Reference client implementation of the MPEG-DASH standard for browser playback using JavaScript and MSE.
* **[SRT (Secure Reliable Transport)](https://github.com/Haivision/srt)** [![Stars](https://img.shields.io/github/stars/Haivision/srt?style=social&color=white)](https://github.com/Haivision/srt/stargazers) - High-performance low-latency video transport protocol designed to optimize streaming performance over noisy networks.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Live-Streaming-Video-Infrastructure&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Live-Streaming-Video-Infrastructure&type=date&legend=top-left)

---

## 💖 Support & Sponsorship

If you find this curated collection of live streaming and video infrastructure resources valuable:

- 🌟 **Star** this repository to help other engineers discover it.
- 🍴 **Fork** it and build your own custom video streaming stack.
- 📢 **Share** it on Twitter/X, LinkedIn, Discord, and Reddit with your fellow media engineers!
- ☕ **Buy me a coffee / Sponsor**: If you'd like to support ongoing maintenance and new tools updates, consider sponsoring on the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007). Thank you for your support! 🙏

---

## 🤝 Contributing

Contributions are always welcome! Feel free to open a Pull Request to add more open-source media servers, WebRTC SFUs, transcoding engines, or video infrastructure tools.

1. 🍴 Fork the repository.
2. 📝 Add your project under the appropriate category with an informative description and link.
3. 🚀 Submit a Pull Request.
