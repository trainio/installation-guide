# How to install Linux Ubuntu alongside Windows 10/11 (+ extras)

Tested against Ubuntu 24.04 LTS. Ubuntu 26.04 LTS should work the same way.

## Before the installation

### A) Back up and check BitLocker / Device Encryption

Back up your important files first. Changing partitions always carries some risk.

Many Windows 11 PCs have BitLocker or "Device encryption" turned on. Changing UEFI/BIOS settings can make Windows ask for the **BitLocker recovery key** at the next boot. Before you continue:

- Find your recovery key at https://aka.ms/myrecoverykey (or Control Panel > BitLocker Drive Encryption > Back up your recovery key), and store it somewhere other than this PC.
- Or suspend BitLocker temporarily: Control Panel > BitLocker Drive Encryption > Suspend protection.

### B) UEFI/BIOS

1. Make sure the PC boots in "UEFI mode" (no legacy/CSM).
2. Secure Boot can stay **ON**. Ubuntu supports Secure Boot. (If you install the NVIDIA drivers, Ubuntu will ask you to set a MOK password; see the NVIDIA section below.)
3. Disable "Intel Rapid Start" (if equipped).
4. Disable "Fast boot" in UEFI. (This is different from the "Fast startup" setting in Windows.) Your UEFI might offer options like Full/Minimal/Automatic for the boot mode. Select Full (or Thorough, or Complete, whatever your UEFI vendor calls it).

### C) Windows Fast Startup and hibernation

Fast Startup and hibernation leave the Windows partition "locked", which can cause problems with dual boot.

1. Open the Command Prompt as administrator.
2. Type the following and press Enter:
```
powercfg.exe /hibernate off
```

This also turns off Fast Startup. You can check it under Control Panel > Power Options > "Choose what the power buttons do": "Turn on fast startup" should be unchecked.

Restart the computer once afterwards.

## Prepare the installation USB

1. Download the .iso file of Ubuntu Desktop (latest LTS): https://ubuntu.com/download/desktop

2. Download and install balenaEtcher: https://etcher.balena.io/ (Rufus, https://rufus.ie/, also works)

3. Use Etcher to flash a USB stick (at least 8 GB) with the Ubuntu .iso file. You don't need to format the stick first; Etcher overwrites it completely.

Older video showing the same steps: https://youtu.be/u5QyjHIYwTQ?t=112

## Create free space for Ubuntu (at least 30 GB, preferably more)

1. Open Disk Management (right-click the Start button > Disk Management)

2. Select your Windows (C:) partition

3. Right-click > Shrink Volume

Shrink e.g. 80 GB (remember to leave enough free space for Windows as well). Leave the new space **unallocated**; the Ubuntu installer will use it.

If Windows won't let you shrink as much as you want, the most likely cause is "unmovable" files such as the pagefile (virtual memory). To fix this temporarily:

1. Press Win + R, type `sysdm.cpl` and press Enter
2. Select the Advanced tab, and under Performance click Settings
3. Select the Advanced tab, and under Virtual memory click Change
4. Uncheck "Automatically manage paging file size for all drives"
5. Select "No paging file", and click Set
6. Click OK and restart
7. Shrink the volume, then turn the paging file back on the same way

Older video: https://www.youtube.com/watch?v=5MkmPLL5tQw

## Ubuntu installation

1. Insert the USB stick.

2. Restart your PC and open the one-time boot menu (usually F12, F11, F10 or Esc during startup, depending on the manufacturer). Select the USB stick.

3. In the menu that appears, select "Try or Install Ubuntu".

If the screen goes black or Ubuntu crashes (common with NVIDIA GPUs), restart and pick "Ubuntu (safe graphics)" instead. If that option isn't there, highlight "Try or Install Ubuntu", press `e`, add `nomodeset` after `quiet splash`, and press F10 or Ctrl+X to boot.

4. The installer starts. Choose your language, keyboard and network, then:

- Choose "Install Ubuntu" and "Interactive installation"
- Choose "Default selection" (or "Extended selection" if you want more preinstalled apps)
- Check "Install third-party software for graphics and Wi-Fi hardware" and "Download and install support for additional media formats"
- Select "Install Ubuntu alongside Windows Boot Manager" and choose how much space to give each system
- Follow the instructions and complete the installation

5. Remove the USB stick when asked, and restart.

A menu (GRUB) should appear and let you choose which system to start. If the PC boots straight into Windows, enter the UEFI/BIOS and move "Ubuntu" to the top of the boot order.

## Install NVIDIA drivers

Open "Software & Updates" > "Additional Drivers" and select the driver marked **(proprietary, tested)** or **recommended**. Or type in the Terminal:
```
sudo ubuntu-drivers install
```

If Secure Boot is on, the installer asks you to create a password. After restarting, a blue "MOK management" screen appears: choose "Enroll MOK", then "Continue", and enter the same password. If you skip this, the NVIDIA driver won't load.

Restart, then check that the driver works:
```
nvidia-smi
```

You should see a table with your GPU, the driver version and the highest CUDA version the driver supports.

You **don't** need to install the CUDA Toolkit on the host if you run CUDA inside Docker containers. The host only needs the NVIDIA driver.

## Install Docker

Update and upgrade Ubuntu (type in the Terminal):
```
sudo apt update
sudo apt upgrade
```

Install Docker (type in the Terminal):
```
sudo apt install docker.io
```

(For the newest Docker version, you can follow Docker's official guide instead: https://docs.docker.com/engine/install/ubuntu/)

Start Docker, and make it start automatically at boot:
```
sudo systemctl enable --now docker
sudo systemctl status docker
```

Press `q` to exit.

Allow your user to run Docker without `sudo` (log out and back in afterwards):
```
sudo usermod -aG docker $USER
```

Check the Docker version:
```
docker -v
```

## NVIDIA Container Toolkit (GPU support for Docker)

The NVIDIA Container Toolkit lets Docker containers use your GPU. It replaces the old `nvidia-docker` / `nvidia-docker2` packages, which are deprecated.

Official guide: https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html

Install curl (type in the Terminal):
```
sudo apt install curl
```

Add the package repository:
```
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
```

Install the toolkit and configure Docker to use it:
```
sudo apt update
sudo apt install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

Test GPU access from a container:
```
docker run --rm --gpus all ubuntu nvidia-smi
```

You should see the same GPU table as when running `nvidia-smi` on the host.

## Run an ML project

Many ML projects provide a Docker image or Dockerfile, so you can run them without installing anything else. Add `--gpus all` to give the container access to the GPU.

For example, check that PyTorch sees your GPU:
```
docker run --rm -it --gpus all pytorch/pytorch python -c "import torch; print(torch.cuda.is_available())"
```

It should print `True`. The first run downloads the image, which can take a while.

Note: images built for old CUDA versions may not work on newer GPUs. Prefer images that are still maintained.

## Getting started with Docker

List all images:
```
docker image ls
```

Remove an image:
```
docker image rm <image_name>
```

List all containers (including stopped ones):
```
docker ps -a
```

Remove a container:
```
docker rm <container_name_or_id>
```

Clean up stopped containers and unused images:
```
docker system prune
```
