Lab 2: USB Image Acquisition and Hash Verification

Goal: make a forensic image of a USB flash drive, prove with hashes that the image is identical to the source, and show that the expected evidence file is inside the image.

Environment: Kali Linux in Oracle VirtualBox, USB passed through to the VM. Tool: dd (GNU coreutils 9.7). Evidence: a personal test USB drive (Generic Flash Disk, 7.4 GB, FAT32). No third-party or production device was used.

Method
Prepared the USB with a folder CIP-B102-Lab4-Evidence containing a known text file, then unmounted it.
Identified the source device (lsblk, fdisk, blockdev, udevadm) and recorded its details before imaging.
Set the source read-only (blockdev --setro) and hashed it with MD5 and SHA-256.
Acquired the whole device to a raw .dd image saved on the computer, not on the source.
Hashed the image and compared it with the source.
Attached the image with a read-only loop device, mounted it read-only and located the evidence file.
Results
Item	Size (bytes)	MD5	Match
Source USB (/dev/sdb)	7,903,117,312	ca714d57565697d0472ac63135604e75	Reference
Image, attempt 1 (bs=4M, padded)	7,906,263,040	178eb0d42d8fd708575cf2b85ea9b2a5	No
Image, attempt 2 (bs=1M, final)	7,903,117,312	ca714d57565697d0472ac63135604e75	Yes

SHA-256 of the source and of the final image (identical): 36cde05999249d90c625a1593d02af844249812f46e56498982c5f5530f4e4af

The evidence file was found inside the final image with the expected contents (159 bytes).

Key finding: hash mismatch on the first attempt

The first acquisition used bs=4M with conv=noerror,sync. The USB is 7,903,117,312 bytes, which is 1884.25 blocks of 4 MiB, so the last block was short and conv=sync padded it with 3 MiB of zeros. The image was larger than the device and both hashes differed. Hashing only the first 7,903,117,312 bytes of that image (head -c) matched the source exactly, which proved the cause. The acquisition was repeated with bs=1M, which divides the device size exactly (7,537 blocks), and the hashes then matched. The failed attempt was kept and documented as evidence.

Commands (final acquisition and verification)
bash
sudo blockdev --setro /dev/sdb
sudo md5sum /dev/sdb    | tee hashes/source_md5.txt
sudo sha256sum /dev/sdb | tee hashes/source_sha256.txt

sudo dd if=/dev/sdb of=image/CIPB102_Lab4_Lelah_Naomie_USB.dd \
     bs=1M status=progress conv=noerror,sync

md5sum image/CIPB102_Lab4_Lelah_Naomie_USB.dd    | tee hashes/image_md5.txt
sha256sum image/CIPB102_Lab4_Lelah_Naomie_USB.dd | tee hashes/image_sha256.txt

sudo losetup -fP --show -r image/CIPB102_Lab4_Lelah_Naomie_USB.dd
sudo mount -o ro /dev/loop0p1 /mnt/img
ls -la /mnt/img/CIP-B102-Lab4-Evidence

Replace /dev/sdb with the device found on your own system. Never copy a device name blindly, because a wrong device with dd can destroy data.

Repository structure
.
├── README.md
└── lab2/
    ├── report/        Final lab report (PDF)
    ├── hashes/        Source and image MD5 and SHA-256 values
    ├── notes/         USB details recorded before acquisition
    └── screenshots/   Step-by-step evidence screenshots

The forensic image itself (.dd, about 7.4 GB) is not stored here. It is far above GitHub's file size limits and it also contains personal files from my own USB drive. Its integrity can be checked against the hashes above.

Tools and skills demonstrated
Forensic imaging with dd and device identification with lsblk, fdisk, blockdev and udevadm
Source protection with a software read-only flag
Integrity verification with md5sum and sha256sum
Troubleshooting a hash mismatch and proving its cause
Read-only validation of an image with losetup and mount -o ro
Evidence documentation and professional report writing
Notes
Folder and file names such as CIP-B102-Lab4-Evidence follow the lab brief exactly.
Times in the lab records are the Kali VM clock, not local time.
All work was done on a personal test device for training purposes only.
