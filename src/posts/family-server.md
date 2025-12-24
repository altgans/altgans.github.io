---
title: "Family Multimedia Server"
date: 2025-11-29T00:08
tags:
  - posts
---

Just had the random thought that Sunshine+Moonlight+Tailscale could be used for a headless family multimedia server.

- Sunshine on Linux distro (Ubuntu server?)
- Headless virtual monitor
- Tailscale remote access
- Windows client for family

This would allow to share pictures and videos with the whole family while keeping the tech stack on-site, 
where I can easily maintain it.

Requirements (dedicated server)

- hardware accelerated GPU
	- Nvida GPU with NVENC
    - AMD with VCE
    - Intel iGPU with VAAPI
- strong firewall (?)
- ZeroTier or Tailscale for private internet connection

However,
I doubt this can be done in a power-saving way.

