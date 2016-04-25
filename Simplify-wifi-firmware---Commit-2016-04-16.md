Diffstat
-rwxr-xr-x	build-image.sh	7	
-rw-r--r--	firmware/brcmfmac43430-sdio.bin (renamed from lib/firmware/brcm/brcmfmac43430-sdio.bin)	bin	368957 -> 368957 bytes
-rw-r--r--	firmware/brcmfmac43430-sdio.txt (renamed from lib/firmware/brcm/brcmfmac43430-sdio.txt)	0	
3 files changed, 3 insertions, 4 deletions
diff --git a/build-image.sh b/build-image.sh
index e5cb6a0..3105061 100755
--- a/build-image.sh
+++ b/build-image.sh
@@ -311,10 +311,9 @@ function configure_hardware() {
     libraspberrypi-doc libraspberrypi0 raspberrypi-bootloader rpi-update
     chroot $R apt-get -y install bluez-firmware linux-firmware linux-firmware-nonfree pi-bluetooth
 
-    # Package this?
-    chroot $R mkdir -p /lib/firmware/brcm
-    cp lib/firmware/brcm/brcmfmac43430-sdio.* $R/lib/firmware/brcm/
-    chown root:root $R/lib/firmware/brcm/brcmfmac43430-sdio.*
+    # Raspberry Pi 3 WiFi firmware. Package this?
+    cp firmware/* $R/lib/firmware/brcm/
+    chown root:root $R/lib/firmware/brcm/*
 
     if [ "${FLAVOUR}" != "ubuntu-minimal" ] && [ "${FLAVOUR}" != "ubuntu-standard" ]; then
         # Install fbturbo drivers on non composited desktop OS
diff --git a/lib/firmware/brcm/brcmfmac43430-sdio.bin b/firmware/brcmfmac43430-sdio.bin
index 84ab5b0..84ab5b0 100644
--- a/lib/firmware/brcm/brcmfmac43430-sdio.bin
+++ b/firmware/brcmfmac43430-sdio.bin
Binary files differ
diff --git a/lib/firmware/brcm/brcmfmac43430-sdio.txt b/firmware/brcmfmac43430-sdio.txt
index ea4f648..ea4f648 100644
`--- a/lib/firmware/brcm/brcmfmac43430-sdio.txt`
`+++ b/firmware/brcmfmac43430-sdio.txt`