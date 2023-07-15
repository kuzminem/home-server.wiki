Debian 12.

http://192.168.1.23/images/ubuntu-22.04.2-desktop-amd64.iso

```Shell
[sudo] grub-mknetdir \
  --net-directory=/srv/tftp/ubuntu \
  --directory=/usr/lib/grub/x86_64-efi \
  --locales ru
```

```Shell
[sudo] grub-mkimage \
  --format=x86_64-efi \
  --prefix='(tftp,192.168.1.23)/ubuntu/boot/grub' \
  --output=/srv/tftp/ubuntu.efi \
  acpi                  adler32               affs                  afs                   \
  afsplitter            ahci                  all_video             aout                  \
  appleldr              archelp               ata                   at_keyboard           \
  backtrace             bfs                   bitmap                bitmap_scale          \
  blocklist             boot                  bsd                   bswap_test            \
  btrfs                 bufio                 cat                   cbfs                  \
  cbls                  cbmemc                cbtable               cbtime                \
  chain                 cmdline_cat_test      cmp                   cmp_test              \
  configfile            cpio_be               cpio                  cpuid                 \
  crc64                 cryptodisk            crypto                cs5536                \
  ctz_test              datehook              date                  datetime              \
  diskfilter            disk                  div                   div_test              \
  dm_nv                 echo                  efifwsetup            efi_gop               \
  efinet                efi_uga               ehci                  elf                   \
  eval                  exfat                 exfctest              ext2                  \
  extcmd                f2fs                  fat                   file                  \
  fixvideo              font                  fshelp                functional_test       \
  gcry_arcfour          gcry_blowfish         gcry_camellia         gcry_cast5            \
  gcry_crc              gcry_des              gcry_dsa              gcry_idea             \
  gcry_md4              gcry_md5              gcry_rfc2268          gcry_rijndael         \
  gcry_rmd160           gcry_rsa              gcry_seed             gcry_serpent          \
  gcry_sha1             gcry_sha256           gcry_sha512           gcry_tiger            \
  gcry_twofish          gcry_whirlpool        geli                  gettext               \
  gfxmenu               gfxterm_background    gfxterm_menu          gfxterm               \
  gptsync               gzio                  halt                  hashsum               \
  hdparm                hello                 help                  hexdump               \
  hfs                   hfspluscomp           hfsplus               http                  \
  iorw                  iso9660               jfs                   jpeg                  \
  json                  keylayouts            keystatus             ldm                   \
  legacycfg             legacy_password_test  linux16               linuxefi              \
  linux                 loadbios              loadenv               loopback              \
  lsacpi                lsefimmap             lsefi                 lsefisystab           \
  lsmmap                ls                    lspci                 lssal                 \
  luks2                 luks                  lvm                   lzopio                \
  macbless              macho                 mdraid09_be           mdraid09              \
  mdraid1x              memdisk               memrw                 minicmd               \
  minix2_be             minix2                minix3_be             minix3                \
  minix_be              minix                 mmap                  morse                 \
  mpi                   msdospart             mul_test              multiboot2            \
  multiboot             nativedisk            net                   newc                  \
  nilfs2                normal                ntfscomp              ntfs                  \
  odc                   offsetio              ohci                  part_acorn            \
  part_amiga            part_apple            part_bsd              part_dfly             \
  part_dvh              part_gpt              part_msdos            part_plan             \
  part_sun              part_sunpc            parttool              password              \
  password_pbkdf2       pata                  pbkdf2                pbkdf2_test           \
  pcidump               pgp                   play                  png                   \
  priority_queue        probe                 procfs                progress              \
  raid5rec              raid6rec              random                rdmsr                 \
  read                  reboot                regexp                reiserfs              \
  relocator             romfs                 scsi                  search_fs_file        \
  search_fs_uuid        search_label          search                serial                \
  setjmp                setjmp_test           setpci                sfs                   \
  shift_test            signature_test        sleep                 sleep_test            \
  smbios                spkmodem              squash4               strtoull_test         \
  syslinuxcfg           tar                   terminal              terminfo              \
  test_blockarg         testload              test                  testspeed             \
  tftp                  tga                   time                  tpm                   \
  trig                  tr                    true                  udf                   \
  ufs1_be               ufs1                  ufs2                  uhci                  \
  usb_keyboard          usb                   usbms                 usbserial_common      \
  usbserial_ftdi        usbserial_pl2303      usbserial_usbdebug    usbtest               \
  video_bochs           video_cirrus          video_colors          video_fb              \
  videoinfo             video                 videotest_checksum    videotest             \
  wrmsr                 xfs                   xnu                   xnu_uuid              \
  xnu_uuid_test         xzio                  zfscrypt              zfsinfo               \
  zfs                   zstd
```

```Shell
menuentry "Ubuntu" {
  set isofile=/images/ubuntu-22.04.2-desktop-amd64.iso
  loopback loop (tftp,192.168.1.23)$isofile
  linux (loop)/casper/vmlinuz boot=casper iso-scan/filename=$isofile noeject noprompt --
  initrd (loop)/casper/initrd.lz
}
```

```Shell
ip dhcp pool _WEBADMIN next-server 192.168.1.23
ip dhcp pool _WEBADMIN bootfile ubuntu.efi
```
