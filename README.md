# Osiris OS

Heavily customized AOSP-based ROM with Egyptian mythology theme.

**Tagline**: Rise from the Duat.

## Build Instructions
1. repo init -u https://android.googlesource.com/platform/manifest -b android16-qpr2-release
2. Copy osiris.xml to .repo/local_manifests/
3. repo sync
4. . build/envsetup.sh && lunch osiris_device-userdebug
5. m otapackage