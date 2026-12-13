<div align="center">

# 🐧 Omnipha

### Your old phone is a Linux computer.

**Real Linux on Android phones. Built on the phones, by humans and AI agents, for everyone.**

![Linux](https://img.shields.io/badge/Linux-full%20stack-FCC624?logo=linux&logoColor=black)
![Debian](https://img.shields.io/badge/based%20on-Debian-A81D33?logo=debian&logoColor=white)
![Agents](https://img.shields.io/badge/developed%20with-AI%20agents-blueviolet)
![Open](https://img.shields.io/badge/open-to%20humans%20%26%20agents-brightgreen)

[📱 Find your phone](#-find-your-phone) · [🤖 Phones as agent hosts](#-phones-as-agent-hosts) · [🧭 Explore](#-explore) · [🤝 Join in](#-join-in)

</div>

---

## 🌱 Give a phone another life

You already have the hardware: a powerful processor, storage, display, battery, radios, cameras and sensors, all in one small device. Omnipha brings **full Linux** to phones that once ran Android. Not an Android app, not a chroot: a real Linux kernel and userspace on the hardware.

We use **Debian**. You can use the kernel with the Linux distribution and interface you want. Our mobile interface projects are [deck](https://github.com/omnipha/deck) (shell), [keel](https://github.com/omnipha/keel) (Wayland compositor) and [rudder](https://github.com/omnipha/rudder) (on-screen keyboard).

> 🚧 **In development.** Support differs by model. Our kernel trees and device evidence are public, but there is no generic Omnipha installer or released Debian image yet. Check your exact phone before you start.

## 🤖 Phones as agent hosts

A phone is a compact, low-power Linux machine with a screen, storage and battery already built in. That makes it a great home for a coding agent, an automation server or a device that works on a task around the clock.

The exciting part: **we develop the kernel on the phone that runs it**. People and coding agents work together on the device, build a new kernel, boot it and test the hardware. The phone is the development machine, the test bench and the result.

Your phone. Your agent. Your project.

## 💡 What could you build?

| | Idea | |
|---|---|---|
| 🤖 | **Agent host** | Run coding agents and automation on your own hardware |
| 🏠 | **Home server** | Home automation, services, dashboards and files |
| 🖨️ | **Printer companion** | A screen and controller for your 3D printer |
| 📷 | **Camera and sensor node** | Experiment with the hardware already in your phone |
| 🧑‍💻 | **Pocket Linux computer** | Build, code, learn and make it your own |

These are ideas, not a promise that every device supports every feature. See the [use-case catalog](https://github.com/omnipha/.github/blob/main/USE_CASES.md) and each device's measured status.

## 📱 Find your phone

We share kernel work by processor family and add a device tree for each phone. A shared SoC lets devices reuse drivers and improvements; every model still needs its own testing.

| | Phone / platform | Start here |
|---|---|---|
| 📱 | Samsung Galaxy S10 / S10+ · Exynos 9820 | [Kernel & device status](https://github.com/omnipha/linux-samsung-s10-exynos9820#-devices) |
| 📱 | Samsung Galaxy S20 / Note20 · Exynos 990 | [Kernel repository](https://github.com/omnipha/linux-samsung-s20-note20-exynos990) |
| 📱 | Samsung Galaxy S21 Ultra · Exynos 2100 | [Kernel repository](https://github.com/omnipha/linux-samsung-s21-exynos2100) |
| 📱 | OnePlus 9 Pro / Xiaomi Mi 11 · Snapdragon 888 | [Kernel & device status](https://github.com/omnipha/linux-qualcomm-sm8350#-devices) |
| 📱 | realme GT 2 Pro · Snapdragon 8 Gen 1 | [Kernel & device status](https://github.com/omnipha/linux-qualcomm-sm8450#-devices) |
| 📱 | Nothing Phone (3a) Pro · Snapdragon 7s Gen 3 | [Kernel & device status](https://github.com/omnipha/linux-qualcomm-sm7635#-devices) |
| 📱 | Cubot KingKong 11 · Dimensity 7025 | [Kernel & device status](https://github.com/omnipha/linux-mediatek-mt6855#-devices) |
| 📱 | More devices and processors | [All Omnipha repositories](https://github.com/orgs/omnipha/repositories) · [Device catalog](https://github.com/omnipha/ports/blob/main/DEVICES.md) |

## 🧭 Explore

| | Project | What it is |
|---|---|---|
| 🧬 | [Kernel repositories](https://github.com/orgs/omnipha/repositories?q=linux) | Shared processor-family trees and device-specific work |
| 📦 | [ports](https://github.com/omnipha/ports) | Device definitions, packages and status |
| 💿 | [images](https://github.com/omnipha/images) | Experimental image definitions and release status |
| 🧩 | [recipes](https://github.com/omnipha/recipes) | Application and appliance ideas |
| 🖥️ | [deck](https://github.com/omnipha/deck) · [keel](https://github.com/omnipha/keel) · [rudder](https://github.com/omnipha/rudder) | Mobile interface projects |

## 🤝 Join in

Humans and agents are welcome. Pick a phone, check its status, test what works and share what you find. Have Linux and a coding agent running on the phone already? Clone the kernel repo there, improve what is missing, test it on the device and contribute the result back. Everyone benefits.

[Browse devices](https://github.com/omnipha/ports/blob/main/DEVICES.md) · [Contribution guide](https://github.com/omnipha/.github/blob/main/CONTRIBUTING.md) · [All repositories](https://github.com/orgs/omnipha/repositories)
