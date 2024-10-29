# FAT 16


## prerequisite

- [Bochs](https://bochs.sourceforge.io/)
- [FreeDOS](https://www.freedos.org/)
- [Hxd](https://mh-nexus.de/en/hxd/)


## os.img

- step1: create an empty img of 100MB 
```sh
 dd if=/dev/zero of=boot/os.img bs=512 count=204800
```
- step2: format to FAT16 with FreeDOS in bochs \
[Partition and format your image file](https://bochs.sourceforge.io/doc/docbook/user/diskimagehowto.html)

## reference
- [Dissecting FAT 16 File System](https://havefunwhileulearn.blogspot.com/2010/05/dissecting-fat-16-file-system.html)
- [FAT](http://flash-extractor.com/manual/fat/)
- [Reading files from FAT16](http://39k.ca/reading-files-from-fat16/)
- [The FAT File System](http://www.c-jump.com/CIS24/Slides/FAT/lecture.html)