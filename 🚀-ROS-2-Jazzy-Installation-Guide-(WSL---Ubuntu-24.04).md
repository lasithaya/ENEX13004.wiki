# 🚀 ROS 2 Jazzy Installation Guide (WSL + Ubuntu 24.04)

---

## 🖥️ Step 1: Install Ubuntu on Windows 11 (WSL)

1. Open **Microsoft Store**
2. Search for **Ubuntu**
3. Click **Install**
4. Launch Ubuntu after installation
5. Create:
   - Username
   - Password (⚠️ remember this)
6. Restart your computer

---

## 🔍 Step 2: Verify Ubuntu Version

ROS 2 Jazzy requires **Ubuntu 24.04 (Noble)**

Run:

```bash
lsb_release -a
```

Expected output:

```
Distributor ID: Ubuntu
Description:    Ubuntu 24.04 LTS
Release:        24.04
Codename:       noble
```

---

## 🔗 Step 3: Official Installation Guide

Follow the official ROS 2 guide:
Do the Desktop Installation.

[# # Installation Link](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)
---


## 🔧 Step 7: Environment Setup

Add ROS 2 to bash:

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 🧪 Step 8: Install GEDIT Text Editor
```bash
sudo apt install gedit -y
```

## ⚠️ Important Notes (WSL Users)

- Use **WSL2 only**
- RViz may be slow without GPU acceleration
- For better performance:
  - Increase RAM in WSL
  - Use Windows Terminal

---

## ✅ Summary

You have now:
- Installed Ubuntu 24.04 on WSL
- Installed ROS 2 Jazzy
- Configured environment
- Verified installation

---

## 🚀 Next Steps

- Create ROS 2 workspace
- Build your first package
- Install MoveIt 2
- Start robot simulation

---
