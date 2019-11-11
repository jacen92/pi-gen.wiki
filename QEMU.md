This version of pi-gen allows you to use an image set for Qemu:

All you need is:
* Functionnal qemu installation.
* The kernel from [here](https://github.com/dhruvvyas90/qemu-rpi-kernel) (download the [Buster kernel](https://github.com/dhruvvyas90/qemu-rpi-kernel/raw/master/kernel-qemu-4.19.50-buster), tested with kernel-qemu-4.19.50-buster).
* Since we use Buster we need an other file [versatile-pb.dtb](https://github.com/dhruvvyas90/qemu-rpi-kernel/raw/master/versatile-pb.dtb).

Set USE_QEMU to "true" or "1" in the config file and build your image, at the end the generated image ends with -qemu.img.  
Copy the dtb and the kernel files in deploy/ and cd inside it.  
Then you can use this to run an image:

`
export QEMU_IMG=image-lite-qemu.img
qemu-system-arm -kernel kernel-qemu-4.19.50-buster -cpu arm1176 -m 256 -M versatilepb
                    -dtb versatile-pb.dtb
                    -no-reboot -serial stdio
                    -net nic -net user,hostfwd=tcp::2222-:22,hostfwd=tcp::2223-:80
                    -append "root=/dev/sda2 panic=1 rootfstype=ext4 rw"
                    -hda $QEMU_IMG
`

