sep-firmware-27.0.1.img4
=======================

iOS 27.0.1 (24A446) RestoreSEP used for the SEP handoff when booting the
26.6.2 SSH ramdisk against a 27.x Data volume.

sha256: 5fd5986e1165658cde4190b883f92146c657ac5e194a42cfda8ef29a81ace4c7
size:   6973702 bytes

Matches bootchain/n104ap-27.0.1-24A446-ramdisk/sep-firmware.img4 in the
ICH_A12_plus_Ramdisk checkout. pwnrd only uses this file; it never
downloads a SEP on its own if the asset is present.
