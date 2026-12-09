# ubuntu-server-journey
**How I Installed Ubuntu Server on an Old Laptop (and Everything That Went Wrong)**
I'm a beginner, not an expert. This is my story, my mistakes, and what finally worked, in case it helps someone else starting out.
<img width="1200" height="636" alt="image" src="https://github.com/user-attachments/assets/5c78c4b0-dbb4-4143-b3f1-8da6d8ba6645" />

**Why I did this**
I'm learning IT and want to move into helpdesk and sysadmin work. I watched a lot of videos where they say, "Build a home lab, it shows you can do real things." I had an old HP EliteBook 8470p, so I decided to turn it into a Linux server.
Spoiler: it took much longer than I expected. But I learned more from the errors than I ever would have if it had worked the first time.
**Step 1: The laptop's hard drive had crashed**
The laptop's original drive (Windows 10) died, so I put in an old hard drive with Windows 7 from my old Dell PC. It booted, but nothing worked. There was no internet, and Device Manager was full of yellow warning icons.
<img width="952" height="1269" alt="image" src="https://github.com/user-attachments/assets/d470881b-94c0-4477-8aa6-759d593fb315" />

I knew what the yellow icons meant, it meant that windows had no drivers for the hardware, and the Dell drive's Windows 7 was set up for dell Hardware, not HP, in the process I also learned how to read a Hardware ID (like VEN_14E4&DEV_4359) to find out exactly which chip I needed a driver for.
Mistake I made: I downloaded the driver on another PC and my laptop said "failed to extract cab." My flash drive was also acting strange.
**Step 2: Trying Ubuntu from a flash drive**
I decided to skip the driver fight and install Linux instead. I made a bootable USB with Rufus. Then came a long list of errors:
a. "BIOS/Legacy boot of UEFI-only media": the USB was made for the wrong boot mode. 
b. "file '/casper/vmlinuz' not found"
c. "invalid magic number" and "you need to load the kernel first"
d. A GRUB menu that loaded but then failed. I even thought it was a success at first. 
e. A striped orange screen that froze. 
f. The laptop couldn't see the flash drive at all.

I tried a new ISO, DD mode, different USB ports, and different BIOS boot modes (Legacy, UEFI Hybrid, UEFI Native). Nothing worked. I eventually decided my 32 GB flash drive was probably faulty, because it failed on both Desktop and Server images. I had no other flash drive.
<img width="300" height="400" alt="image" src="https://github.com/user-attachments/assets/e5ee09c5-50c9-446f-9a6e-2f847af70be9" />

**Step 3: Ethernet finally worked, and a new idea**
After all that, Windows 7 finally connected to the internet over the Ethernet cable. That changed my plan. If the laptop could download things, I didn't need a flash drive at all.
I used a tool called UNetbootin to start the Ubuntu Server installer from the hard drive itself.
<img width="340" height="249" alt="image" src="https://github.com/user-attachments/assets/00e80647-200b-426c-92b0-e5c1872bca0a" />

**Step 4: The storage screen from hell**
The installer said I needed to "mount a filesystem at /". The big partition was "in use" because the installer files were sitting on it.
What I did, with Claude walking me through:
a. Shrank the Windows drive in Disk Management to make free space.
b. The installer created its own locked partition, so I couldn't edit it.
c. I opened the installer shell and ran a command to remove that partition. First I typed unmount instead of umount. Yes, really. 
d. Still no luck, so I created a new partition in Windows, went back to the installer, and finally Edit worked. I set it to ext4 and mounted it at /. 
<img width="1200" height="900" alt="image" src="https://github.com/user-attachments/assets/e556ead9-da5a-4f55-928b-ff6ded9b3e77" />

**Step 5: Installing with low battery and no light**
Power cuts are normal where I live. The install had already started when I realized the battery was low. I pressed Fn + F2 to dim the screen, and the installer's shell popped up instead. I panicked, typed exit, and thankfully the install kept running.
Lesson: plug in the charger before you start, and don't press random keys mid-install.
**Step 6:** I forgot my username and password
I didn't write them down. It's an easy mistake. Also, Linux shows nothing when you type a password. No dots, no stars. I thought my keyboard was broken, but it was working fine. Then I got in.
**Step 7:** Deleting Windows for good
Once the server worked, I wanted the whole disk. Before deleting anything, I checked:
a. The laptop boots in BIOS mode (not UEFI)
b. The partition table was msdos
c. /etc/fstab only used my Linux partition
d. I moved the boot flag from the Windows partition to the Linux one and rebooted to test

Then I deleted the Windows partitions, made a new ext4 partition, and mounted it at /data. I made two small mistakes here: I typed etc/fstab without the first /, and I made a typo in the UUID. Both were fixed after reading the error carefully.
<img width="1200" height="900" alt="image" src="https://github.com/user-attachments/assets/d8ca5765-a2b1-4926-8a31-558fc6afdb48" />

**Step 8: SSH and the final touches**
I connected from my main laptop with SSH, dimmed the server's screen, and blocked sleep mode so it keeps running.

<img width="721" height="121" alt="image" src="https://github.com/user-attachments/assets/cdb56f27-39bd-4c9c-9182-8c52c61ede71" />

**What I learned**
Read the error message. Almost every error told me what was wrong.
Hardware can be the real problem. I wasted a lot of time on a bad flash drive.
Take photos of errors. It helped me get exact help.
Be careful with partition commands. They can erase things permanently.
Write down your username and password. Seriously.
Use AI as a teacher, not a shortcut. I used Claude to understand what some meant, and I still had to type, test and fix everything myself.

My advice if you're starting out
Use a good flash drive and check it first.
Plug in your charger before installing anything.
Back up your files before touching partitions.
Don't be afraid of errors. Search them, ask for help, and keep trying.

What's next: securing the server (firewall and SSH keys), a Samba file share, and a web server, I'll write about them as I go.
If you're also learning, feel free to comment with your own mistakes. I'd love to hear them.

(https://github.com/tubonemi-morris/ubuntu-server-journey/blob/e6f1772f67a417d215c0100bb2e7d80f0ca38e16/part-2-securing-the-server.md)
