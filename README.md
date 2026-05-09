# Osiris OS Manifest

## Build Instructions

```bash
repo init -u https://android.googlesource.com/platform/manifest -b android16-qpr* --depth=1
mkdir -p .repo/local_manifests
cp osiris.xml .repo/local_manifests/
repo sync -c -j$(nproc)
. build/envsetup.sh
lunch osiris_device-userdebug
m otapackage
```

**Rise from the Duat.**