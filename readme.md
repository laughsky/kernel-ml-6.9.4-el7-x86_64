## CentOS 7 Kernel 6.9.4 (x86_64)


This repository provides a pre-compiled Linux Kernel 6.9.4 for CentOS 7. 


### 1. Prepare the Package
Clone the repository and compress the kernel directories:

```Bash
tar -zcvf kernel-6.9.4.tar.gz boot/ lib/
```


### 2. Extraction
Copy the .tar.gz to your target CentOS 7 server's /tmp and extract:

```Bash
tar -zxvf kernel-6.9.4.tar.gz -C /
```


### 3. Verify Volume Group (VG) Name (Unnecessary)
The system uses the VG name to locate your root partition. Check your local VG name and ensure it matches the configuration in `/boot/grub2/grub.cfg`:

Find your current system's VG name:

```Bash
vgs --noheadings -o vg_name | xargs
# e.g. centos_localhost
```

Find the VG name expected by the GRUB config:

```Bash
grep -oP "rd.lvm.lv=\K[^/]+" /boot/grub2/grub.cfg | head -n 1
# e.g. centos_ue
```
Comparison & Fix: If the names differ (e.g., your system says centos_localhost but the config says centos_ue), run:

```Bash
# Replace 'old_vg' with the name from grep, and 'new_vg' with the name from vgs
# sed -i 's/centos_ue/centos_localhost/g' /boot/grub2/grub.cfg
sed -i 's/old_vg/new_vg/g' /boot/grub2/grub.cfg
```


### 4. Inject Drivers (Critical Step)
Generate a local `initramfs` to ensure disk and LVM drivers are included:

```Bash
dracut -f --add "lvm" --filesystems "xfs" /boot/initramfs-6.9.4.img 6.9.4
```

**Parameter Explanation**:

--add "lvm": Force-includes Logical Volume Manager support. If your system does not use LVM, you can omit this.  
--filesystems "xfs": Ensures the driver for your Root Partition is pre-loaded.

How to choose: Run df -Th / to check your "Type".  
If it shows ext4, change the parameter to --filesystems "ext4".

**Quick Guide for Other Systems**:

If you are unsure which drivers you need, you can run dracut -f without these specific flags, and it will try to auto-detect your hardware. However, manually adding them (as shown above) is the safest way to prevent "Kernel Panic" on cloned systems.


### 5. Refresh GRUB Configuration
Update the boot menu:

```Bash
grub2-mkconfig -o /boot/grub2/grub.cfg
```


### 6. Set Default Boot Entry
Set the new kernel (usually index 0) as the default:

```Bash
grub2-set-default 0
# Verify with: grub2-editenv list，output: saved_entry=0
```

### 7. Reboot

```Bash
reboot
```