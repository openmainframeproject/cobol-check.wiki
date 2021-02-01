[[Home]] -> [[User Guide]] -> [[Unix and Linux User Guide]] -> [[Install GnuCOBOL (Unix and Linux)]] ->

This information is for Ubuntu Linux and similar variants using apt-get. 

This is up to date as of January 2021 for installing GnuCOBOL 3+. GnuCOBOL is now included in the Ubuntu universe. The _focal_ distro (20.04) includes GnuCOBOL 2.2-5. Eventually the current version of GnuCOBOL will be installable via apt. See [https://packages.ubuntu.com/focal/devel/gnucobol](https://packages.ubuntu.com/focal/devel/gnucobol) for package info.

## 1. Install prerequisite packages

```shell
sudo apt-get -y -f install \
    build-essential \
    linux-headers-$(uname -r) \
    dkms \
    aptitude \
    libgmp3-dev \
    libtool \
    libdb-dev \
    ncurses-dev \
    libncurses-dev
```

## 2. Install Berkeley DB

Berkeley DB is not strictly necessary for Cobol Check. If you want it, follow the instructions at http://www.linuxfromscratch.org/blfs/view/svn/server/db.html.

## 3. Install GNU Cobol

Check SourceForge for the latest version of GnuCOBOL and substitute the filenames accordingly.

```shell
mkdir -p "$HOME/.cobol"
pushd "$HOME/.cobol"
wget -O gnu-cobol.tar.gz http://sourceforge.net/projects/open-cobol/files/latest/download/gnu-cobol/1.1/gnu-cobol-1.1.tar.gz
tar xvfz gnu-cobol.tar.gz
cd gnu-cobol-1.1
./configure --with-db
make
make check > make-check-output
sudo make install
# workaround for known problem - make puts libcob.so.1 in the wrong directory
sudo ln -s /usr/local/lib/libcob.so.1 /usr/lib/libcob.so.1
popd
echo 'alias cobc="$HOME/.cobol/gnu-cobol-1.1/cobc/cobc $@"' >> "$HOME/.bash_aliases"
```

