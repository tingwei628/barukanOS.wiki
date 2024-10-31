# FAT 16


## prerequisite

- [Bochs](https://bochs.sourceforge.io/)
- [FreeDOS](https://www.freedos.org/)
- [OSFMount](https://www.osforensics.com/tools/mount-disk-images.html)
- [Hxd](https://mh-nexus.de/en/hxd/)


## os.img

- step1: create an empty img of 100MB \
use bximage (in bochs directory)
- step2: format to FAT16 with FreeDOS in bochs \
[Partition and format your image file](https://bochs.sourceforge.io/doc/docbook/user/diskimagehowto.html)


## Partition

According to this \
![image](https://github.com/user-attachments/assets/30cee7b8-4db0-4534-b452-d7dab590338e)


![image](https://github.com/user-attachments/assets/eef8b140-61e1-49fe-b7ba-47aa60d91bb2)

0x3F = initial address of partition in LBA \
Start address of partition1 = 0x3F * 512 (per sector) = 0x7e00 


## reference
- [Dissecting FAT 16 File System](https://havefunwhileulearn.blogspot.com/2010/05/dissecting-fat-16-file-system.html)
- [FAT](http://flash-extractor.com/manual/fat/)
- [Reading files from FAT16](http://39k.ca/reading-files-from-fat16/)
- [The FAT File System](http://www.c-jump.com/CIS24/Slides/FAT/lecture.html)

## Bios Parameter Block
![image](https://github.com/user-attachments/assets/b2b0eebc-8cd8-4078-aff3-e02c25c157a0)


