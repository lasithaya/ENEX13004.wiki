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

https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html

---

## ⚙️ Step 4: System Setup

### Update system

```bash
sudo apt update
sudo apt upgrade -y
```

### Set locale

```bash
sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
```

---

## 📦 Step 5: Add ROS 2 Repository

```bash
sudo apt install software-properties-common
sudo add-apt-repository universe
```

Add ROS 2 GPG key:

```bash
sudo apt update
sudo apt install curl
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
```

Add repository:

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

---

## 📥 Step 6: Install ROS 2 Jazzy

```bash
sudo apt update
sudo apt install ros-jazzy-desktop
```

---

## 🔧 Step 7: Environment Setup

Add ROS 2 to bash:

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 🧪 Step 8: Test ROS 2 Installation

### Terminal 1:

```bash
ros2 run demo_nodes_cpp talker
```

### Terminal 2:

```bash
ros2 run demo_nodes_cpp listener
```

If working correctly, you should see messages being published and received.

---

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
