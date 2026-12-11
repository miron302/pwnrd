SEP assets
==========

sep-firmware-<iOS version>.img4 is the RestoreSEP of that iOS version,
wrapped with this iPhone 11's IM4M. pwnrd uses the SEP that matches the
iOS version installed on the phone, while the ramdisk stays on 26.6.2
(or 26.0 for phones older than 26.6.2).

pwnrd detects the installed version over USB (ideviceinfo), remembers it
in ../.device_ios.json, and can also read it from the mounted System
volume. If no asset for that version exists yet, pwnrd downloads only the
BuildManifest + RestoreSEP from the matching IPSW (Apple's CDN, via the
repo's pzb tool) and wraps it with resources/IM4M_0x8030. It does not
download the whole IPSW.

You can also create one by hand:

  cd ~/ICH_A12_plus_Ramdisk
  ./build.sh --version <iOS version>     # full chain, then copy its
                                         # sep-firmware.img4 here

Current files:

  sep-firmware-27.0.1.img4
    iOS 27.0.1 (24A446)
    sha256: 5fd5986e1165658cde4190b883f92146c657ac5e194a42cfda8ef29a81ace4c7
    size:   6973702 bytes

  sep-firmware-27.2.1.img4
    iOS 27.2.1 (24B156)
    sha256: 5656024a6932d805f291775176cc3c429b97b19e2428bc508ba923009abcbba7
    size:   6957318 bytes
