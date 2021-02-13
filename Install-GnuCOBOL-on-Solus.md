[[Home]] -> [[User Guide]] -> [[Unix and Linux User Guide]] -> [[Install GnuCOBOL (Unix and Linux)]] ->

This document was last updated on February 13, 2021.

This information is for Solus Linux.

Check SourceForge for the latest version of GnuCOBOL and substitute the filenames accordingly.

**Important:** The downloaded archive for GnuCOBOL 3.1 is named *.tar.gz but is in 7zip format. Solus is not distributed with p7zip installed, but it is in their catalog. 

You also need gcc and make.

```shell
sudo eopkg install p7zip gcc make
``` 

That installs the package into /usr/lib64/p7zip, which is not on the PATH. You can set it up on the PATH however you choose. 

Now download and install GnuCOBOL. 

```shell
mkdir -p "$HOME/.cobol"
pushd "$HOME/.cobol"
wget -O gnu-cobol.tar.gz http://sourceforge.net/projects/open-cobol/files/latest/download/gnu-cobol/1.1/gnu-cobol-3.1.tar.gz
/usr/lib64/p7zip/7z x gnu-cobol.tar.gz
cd gnu-cobol-3.1.2_win
./configure --with-db
make
make check > make-check-output
sudo make install
# workaround for known problem - make puts libcob.so.1 in the wrong directory
sudo ln -s /usr/local/lib/libcob.so.1 /usr/lib/libcob.so.1
popd
echo 'alias cobc="$HOME/.cobol/gnu-cobol-1.1/cobc/cobc $@"' >> "$HOME/.bash_aliases"
```

