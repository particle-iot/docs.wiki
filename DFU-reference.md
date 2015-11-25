###Core DFU commands:

***

**User firmware**

`dfu-util -d 1d50:607f -a 0 -s 0x08005000 -D user-firmware.bin`

**Factory reset firmware**

`dfu-util -d 1d50:607f -a 1 -s 0x00020000 -D factory-firmware.bin`

**Particle cloud public key**

`dfu-util -d 1d50:607f -a 1 -s 0x00001000 -D cloud_public.der`

**Device private key**

`dfu-util -d 1d50:607f -a 1 -s 0x00002000 -D device-private.der`

###Photon DFU commands:

***

**System Part 1**

`dfu-util -d 2b04:d006 -a 0 -s 0x8020000 -D system-part1.bin`

**System Part-2**

`dfu-util -d 2b04:d006 -a 0 -s 0x8060000 -D system-part2.bin`

**User firmware**

`dfu-util -d 2b04:d006 -a 0 -s 0x80A0000 -D user-firmware.bin`

**Factory reset firmware**

`dfu-util -d 2b04:d006 -a 0 -s 0x80E0000 -D factory-firmware.bin`

**Particle cloud public key**

`dfu-util -d 2b04:d006 -a 1 -s 2082 -D cloud_public.der`

**Device private key**

`dfu-util -d 2b04:d006 -a 1 -s 34 -D device-private.der`


###P1 DFU commands:

***

**System Part 1**

`dfu-util -d 2b04:d008 -a 0 -s 0x8020000 -D system-part1.bin`

**System Part-2**

`dfu-util -d 2b04:d008 -a 0 -s 0x8060000:leave -D system-part2.bin`

**User firmware**

`dfu-util -d 2b04:d008 -a 0 -s 0x80A0000 -D user-firmware.bin`

**Factory reset firmware**

`dfu-util -d 2b04:d008 -a 0 -s 0x80E0000 -D factory-firmware.bin`

**Particle cloud public key**

`dfu-util -d 2b04:d008 -a 1 -s 2082 -D cloud_public.der`

**Device private key**

`dfu-util -d 2b04:d008 -a 1 -s 34 -D device-private.der`


###Electron DFU commands:

***

**System Part 1**

`dfu-util -d 2b04:d00a -a 0 -s 0x8020000 -D system-part1.bin`

**System Part-2**

`dfu-util -d 2b04:d00a -a 0 -s 0x8040000:leave -D system-part2.bin`

**System Part-3**

`dfu-util -d 2b04:d00a -a 0 -s 0x8060000:leave -D system-part3.bin`

**User firmware**

`dfu-util -d 2b04:d00a -a 0 -s 0x80A0000 -D user-firmware.bin`

**Factory reset firmware**

`dfu-util -d 2b04:d00a -a 0 -s 0x80E0000 -D factory-firmware.bin`

**Particle cloud public key**

`dfu-util -d 2b04:d00a -a 1 -s 2082 -D cloud_public.der`

**Device private key**

`dfu-util -d 2b04:d00a -a 1 -s 34 -D device-private.der`