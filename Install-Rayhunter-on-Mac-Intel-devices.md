The tool 'serial-macos-latest' in the release.tar is a binary compiled for 'apple silicon' / arm.
To compile it yourself for your x86/amd64 macbook :

    install rust following https://www.rust-lang.org/tools/install
    install git
    in shell do something similar to this:

> git clone https://github.com/EFForg/rayhunter
> cd rayhunter/serial
> cargo build --release
> cp ../target/release/serial /location/of/your/releasebinaries/serial-macos-latest/serial

Effectively replacing the 'wrong' binary.
Of course you could compile the whole rayhunter project yourself, but this requires gcc installed and other dependencies.


h/t @rbomze for the orgiinal instructions. 