### Create template with cloud image:

RHEL

1. create vm without disk
2. download image to Proxmox: wget "https://access.cdn.redhat.com/content/origin/files/sha256/5f/5f9cd94d9a9a44ac448b434f3e28d24465deef089bbd452392b3f10e96cb8eaa/rhel-8.8-x86_64-kvm.qcow2" --http-user=devsubbojke --http-password=<PASSWORD>
3. Import image to vm: qm disk import 900 rhel-8.8-x86_64-kvm.qcow2 local-lvm
4. remove cd drive
5. Add cloud init drive
6. Set cloud init settings

