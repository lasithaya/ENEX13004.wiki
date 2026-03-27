# VirtualBox Shared Folder Setup Guide

## 🔹 Step 3: Add Shared Folder in VirtualBox

1. **Power OFF** the virtual machine  
2. Go to:  
   `Settings → Shared Folders`  
3. Click **➕ (Add Folder)**  

Fill in the details:

- **Folder Path** → Select your host folder  (Example c:\shared on your windows computer)
  
- ✅ Enable **Auto-mount**  
- ✅ Enable **Make Permanent**  

---

## 🔹 Step 4: Access Shared Folder in Ubuntu VM

After starting the VM, check available mounts:

```bash
ls /media
```

The shared folder is usually mounted at:

```bash
/ media/sf_shared
```

---

## 🔹 Step 5: Fix Permission Issue (VERY COMMON)

If you get a **permission denied** error, run:

```bash
sudo usermod -aG vboxsf $USER
```

Then **log out or reboot**:

```bash
sudo reboot
```

---

## 🔹 Step 6: Test It

Inside the VM:

```bash
cd /media/sf_shared
touch test.txt
```

Now check on your **host machine** → the file should appear ✅
