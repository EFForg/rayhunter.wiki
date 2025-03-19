The tool 'serial-macos-latest' in the release.tar is a binary compiled for 'apple silicon' / arm.
To compile it yourself for your x86/amd64 macbook :

* install rust following https://www.rust-lang.org/tools/install
* install git

Clone the project

```
git clone https://github.com/EFForg/rayhunter
```

Add the following to ~/.cargo/config to fix the linking issues:

```
[target.x86_64-apple-darwin]
rustflags = [
   "-C", "link-arg=-undefined",
   "-C", "link-arg=dynamic_lookup",
]
[target.aarch64-apple-darwin]
rustflags = [
   "-C", "link-arg=-undefined",
   "-C", "link-arg=dynamic_lookup",
]
```
Build the Intel-compatible serial tool:
```
cd rayhunter-0.2.5/serial
cargo build --release --bin='serial'
```
Copy the compiled binary to replace the ARM version:

`cp target/release/serial /path/to/release/serial-macos-latest/serial`

If you see "adb: more than one device/emulator", set the specific device:

`export ANDROID_SERIAL=<your_device_id>  # Get ID from ``adb devices`` `

Run the installation script:

`./install-mac.sh`

Just as expected, the web interface is available at http://localhost:8080 after installation.

Credit to @hoopgeek for the Cargo config fix and @wisxxx for the initial compilation steps and  @rbomze for the orgiinal instructions. 