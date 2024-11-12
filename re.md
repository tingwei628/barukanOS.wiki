# Steps

- Step1 Installing Linux tool chains on Windows

```sh
docker run --rm dockcross/linux-x64 > ./cross-linux-x64
chmod +x cross-linux-x64
sudo mv cross-linux-x64 /usr/bin
```
[dockcross/linux-x64](https://github.com/dockcross/dockcross)


- Step2 Creating a os.img

```
1.Using bximage.exe (in Bochs directory) to create an empty img (os.img) of 100MB
2.Formatting os.img FAT 16 with FreeDOS in Bochs
```
[Bochs](https://bochs.sourceforge.io/) \
[FreeDOS](https://www.freedos.org/) \
[FAT 16](https://wiki.osdev.org/FAT#FAT_16)


- Step3 Compiling based on Makefiles (following the order)
```sh
make -f Makefile.windows lib
make -f Makefile.windows os-boot
make -f Makefile.windows build-kernel
make -f Makefile.windows os-loader
make -f Makefile.windows fat16-examples
```
> Makefile for Linux users \
> Makefile.windows for Windows users

- Step4 Putting artifacts into the mounted drive 

  - artifacts
  ```
  boot/kernel.bin
  examples/fs/user1.bin
  examples/fs/user2.bin
  examples/fs/ls
  examples/fs/data.bin
  ```
  - Using OSFMount to mount os.img to craete drive

[OSFMount](https://www.osforensics.com/tools/mount-disk-images.html)

- Step5 Starting OS
```sh
make -f Makefile.windows qemu-os
```

