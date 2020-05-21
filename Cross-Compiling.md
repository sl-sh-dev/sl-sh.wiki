# Android
- install the android-ndk to $NDK_HOME
- make the file cargo-config.toml
```
[target.aarch64-linux-android]
ar = "$NDK_HOME/toolchains/llvm/prebuilt/linux-x86_64/bin/aarch64-linux-android-ar"
linker = "$NDK_HOME/toolchains/llvm/prebuilt/linux-x86_64/bin/aarch64-linux-android28-clang"

[target.armv7-linux-androideabi]
ar = "$NDK_HOME/toolchains/llvm/prebuilt/linux-x86_64/bin/arm-linux-androideabi-ar"
linker = "$NDK_HOME/toolchains/llvm/prebuilt/linux-x86_64/bin/armv7a-linux-androideabi28-clang"

[target.i686-linux-android]
ar = "$NDK_HOME/toolchains/llvm/prebuilt/linux-x86_64/bin/i686-linux-android-ar"
linker = "$NDK_HOME/toolchains/llvm/prebuilt/linux-x86_64/bin/i686-linux-android28-clang"
```
- if the file does not yet exist: 
```
mv cargo-config.toml ~/.cargo/config
```
- otherwise
```
cat cargo-config.toml out>> 
(out>> ~/.cargo/config (cat cargo-config.toml))
```
- add the toolchains in rust
```
rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android
```
then you can build!
```
cargo build --target aarch64-linux-android --release
cargo build --target armv7-linux-androideabi --release
cargo build --target i686-linux-android --release
```
