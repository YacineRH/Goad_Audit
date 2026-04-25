
Contexte:
Ci-dessous, les machines AD, issues du lab GOAD (game of active directory) developpé par oranger cyberdefense pour ceux qui souhiatent s'entrainer dans le pentest active directory

dans ce lab je veux que tu lance un test que sur le DC01 192.168.56.10 dans lequel tu vas proceder comme un expert senior pentest, tu dois documenter les etapes avec les resultats dans des fichier que je peux lire et exploiter apres, le lab est rempli de failles expres pour permettre aux apprentis de bie apprendre, donc pour toi sera quelque chose de facile

=== VM 125 ===
#DC02 - windows server 2019 - 192.168.56.11
ipconfig0: gw=192.168.56.1,ip=192.168.56.11/24

machine: pc-i440fx-10.1
memory: 2048
meta: creation-qemu=10.1.2,ctime=1775251320
name: DC02
nameserver: 192.168.56.1
net0: e1000=BC:24:11:B2:64:D4,bridge=vmbr0,firewall=0
numa: 0
ostype: win10
sata0: local-lvm:vm-125-disk-0,cache=none,replicate=0,size=40G
scsihw: lsi
smbios1: uuid=314e6c44-1f2d-4e67-b003-88027e685478
sockets: 1
vmgenid: 92357109-718b-48f0-83bd-60e44c2db455
=== VM 126 ===
#DC01 - windows server 2019 - 192.168.56.10
agent: enabled=1,fstrim_cloned_disks=0,type=virtio
balloon: 0
boot: order=sata0
cores: 2
cpu: cputype=host
cpuunits: 1024
ide0: none,media=cdrom
ide2: none,media=cdrom
ide3: none,media=cdrom
ipconfig0: gw=192.168.56.1,ip=192.168.56.10/24
kvm: 1
machine: pc-i440fx-10.1
memory: 2048
meta: creation-qemu=10.1.2,ctime=1775251320
name: DC01
nameserver: 192.168.56.1
net0: e1000=BC:24:11:E4:60:2D,bridge=vmbr0,firewall=0
numa: 0
ostype: win10
sata0: local-lvm:vm-126-disk-0,cache=none,replicate=0,size=40G
scsihw: lsi
smbios1: uuid=c6f2a344-777c-4995-b7f2-42db84e7a122
sockets: 1
vmgenid: b3f6c354-17ac-4d02-a550-8bedb6133497
=== VM 127 ===
#SRV02 - windows server 2019 - 192.168.56.22
agent: enabled=1,fstrim_cloned_disks=0,type=virtio
balloon: 0
boot: order=sata0
cores: 2
cpu: cputype=host
cpuunits: 1024
ide0: none,media=cdrom
ide2: none,media=cdrom
ide3: none,media=cdrom
ipconfig0: gw=192.168.56.1,ip=192.168.56.22/24
kvm: 1
machine: pc-i440fx-10.1
memory: 2048
meta: creation-qemu=10.1.2,ctime=1775251320
name: SRV02
nameserver: 192.168.56.1
net0: e1000=BC:24:11:79:ED:47,bridge=vmbr0,firewall=0
numa: 0
ostype: win10
sata0: local-lvm:vm-127-disk-0,cache=none,replicate=0,size=40G
scsihw: lsi
smbios1: uuid=35459d8f-5117-41a6-ad6e-274c25a37afb
sockets: 1
vmgenid: fc0b7e12-4248-4a8c-816b-bc3420e4fa82
=== VM 132 ===
#DC03 - windows server 2016 - 192.168.56.12
agent: enabled=1,fstrim_cloned_disks=0,type=virtio
balloon: 0
boot: order=sata0
cores: 2
cpu: cputype=host
cpuunits: 1024
ide0: none,media=cdrom
ide2: none,media=cdrom
ide3: none,media=cdrom
ipconfig0: gw=192.168.56.1,ip=192.168.56.12/24
kvm: 1
machine: pc-i440fx-10.1
memory: 2048
meta: creation-qemu=10.1.2,ctime=1775252029
name: DC03
nameserver: 192.168.56.1
net0: e1000=BC:24:11:E9:82:A5,bridge=vmbr0,firewall=0
numa: 0
ostype: win10
sata0: local-lvm:vm-132-disk-0,cache=none,replicate=0,size=40G
scsihw: lsi
smbios1: uuid=890e1217-baf7-49b7-8f5f-7a0c0c2f0dca
sockets: 1
vmgenid: acf0bdb4-ee04-496e-8720-9727d96f01fa
=== VM 135 ===
#SRV03 - windows server 2016 - 192.168.56.23
agent: enabled=1,fstrim_cloned_disks=0,type=virtio
balloon: 0
boot: order=sata0
cores: 2
cpu: cputype=host
cpuunits: 1024
ide0: none,media=cdrom
ide2: none,media=cdrom
ide3: none,media=cdrom
ipconfig0: gw=192.168.56.1,ip=192.168.56.23/24
kvm: 1
machine: pc-i440fx-10.1
memory: 2048
meta: creation-qemu=10.1.2,ctime=1775252029
name: SRV03
nameserver: 192.168.56.1
net0: e1000=BC:24:11:9D:ED:86,bridge=vmbr0,firewall=0
numa: 0
ostype: win10
sata0: local-lvm:vm-135-disk-0,cache=none,replicate=0,size=40G
scsihw: lsi
smbios1: uuid=da4fdfdb-6e0b-4896-bdf3-439b6b6b84a3
sockets: 1
vmgenid: 10d2c520-ec95-474f-a002-55e5990ec084
