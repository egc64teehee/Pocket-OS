It is reccomended to read this file to start using PocketOS

Linux>

# Install dependencies (Ubuntu/Debian)
sudo apt-get install nasm qemu-system-x86

# Build
cd /tmp/PocketOS
nasm -f bin os.asm -o os.bin

# Run
qemu-system-i386 -fda os.bin

this is how i ran it on Linux Mint

WINDOWS
coming soon
