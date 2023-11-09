# Create template with cloud image:

## RHEL

1. create vm without disk
2. download image to Proxmox: wget "https://access.cdn.redhat.com/content/origin/files/sha256/5f/5f9cd94d9a9a44ac448b434f3e28d24465deef089bbd452392b3f10e96cb8eaa/rhel-8.8-x86_64-kvm.qcow2" --http-user=devsubbojke --http-password=<PASSWORD>
3. Import image to vm: qm disk import 900 rhel-8.8-x86_64-kvm.qcow2 local-lvm
4. remove cd drive
5. Add cloud init drive
6. Set cloud init settings

# ProxMox Setup for PCIe Passthrough

SOURCE: https://youtu.be/_hOBAGKLQkI?si=Uvv9PX-Ukc_MgzB_

## -Legacy Systems; Add IOMMU Support-

nano /etc/default/grub
GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=on"
	- OR -
GRUB_CMDLINE_LINUX_DEFAULT="quiet amd_iommu=on"

Save file and close

update-grub

## -EFI Boot Systems; Add IOMMU Support-

nano /etc/kernel/cmdline
%> intel_iommu=on
    - OR -
%> amd_iommu=on

Save file and close

proxmox-boot-tool refresh

-Load VFIO modules at boot-

nano /etc/modules

vfio
vfio_iommu_type1
vfio_pci
vfio_virqfd

Save file and close


-Blacklist graphic drivers (optional)-

echo "options vfio_iommu_type1 allow_unsafe_interrupts=1" > /etc/modprobe.d/iommu_unsafe_interrupts.conf
echo "options kvm ignore_msrs=1" > /etc/modprobe.d/kvm.conf

echo "blacklist nouveau" >> /etc/modprobe.d/blacklist.conf
echo "blacklist nvidia" >> /etc/modprobe.d/blacklist.conf

-Configure GPU for PCIe Passthrough-

	- Find your GPU
lspci

	- Enter the PCI identifier
lspci -n -s 82:00 -v

	- Copy the HEX values from your GPU here:
echo "options vfio-pci ids=####.####,####.#### disable_vga=1"> /etc/modprobe.d/vfio.conf

-Apply all changes-

update-initramfs -u -k all

--REBOOT--