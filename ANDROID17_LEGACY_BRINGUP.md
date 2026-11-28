# Android 17 legacy bring-up

Experimental Linux 4.4.302 path; preserve lineage-24.0 baseline and independent 5.10 port.

## Reference review
Casper device master rootdir/fstab.mt8168 lacks fileencryption on /data; Samsung ramdisk/etc/fstab.samsungexynos8895 uses fileencryption=aes-256-xts for ext4 and f2fs. Do not copy partition mappings or remove encryption. Casper device.mk sets persist.sys.fuse.bpf.override=false and persist.sys.phh.bpf=false. AOSP MediaProvider FuseDaemon.cpp and vold Utils.cpp consume the former for FUSE BPF only; PHH property consumer and exact Android 17 manifest remain unverified. Existing Samsung vendor.prop ro.bpf.kver_override=5.4.300 is not proof of BPF capability.

## Next validation
Identify exact Android 17 source manifest and BPF loader checks. Compare BPF UAPI, verifier, helpers, maps and attach types against loaded objects; collect pstore/dmesg, init and bpfloader logs on test device. Preserve FBE and SELinux. No build, boot or compatibility claim.
