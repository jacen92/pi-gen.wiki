This version of pi-gen allow you to use an image set for Qemu:

All you need is:
* Functionnal qemu installation
* last jessie kernel [available here](https://github.com/dhruvvyas90/qemu-rpi-kernel) (tested with kernel-qemu-4.4.34-jessie)

set USE_QEMU to true in the config file et build your image, at the end the generated image ends with -qemu.img.
I use this script to run an image (run_rpi.sh)
`
#!/bin/bash

KERNEL=kernel-qemu-4.4.34-jessie
QEMU=qemu-system-arm

if [ $# -eq 0 ]; then
	echo "usage: run_rpi.sh path_to_iso"
	exit
fi

$QEMU \
    -kernel $KERNEL \
    -cpu arm1176 \
    -m 256 \
    -M versatilepb \
    -no-reboot \
    -serial stdio \
    -append "root=/dev/sda2 panic=1 rootfstype=ext4 rw" \
    -net nic -net user,hostfwd=tcp::2222-:22,hostfwd=tcp::2223-:80,hostfwd=tcp::2224-:4000 \
    -hda $1
`
and:
`./run_rpi.sh image-qemu.img`
