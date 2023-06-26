CLI: `http://192.168.1.1/a`

```
ip dhcp pool _WEBADMIN option 60 ascii PXEClient: UEFI x64 (07)
ip dhcp pool _WEBADMIN option 66 ascii 192.168.1.23
ip dhcp pool _WEBADMIN option 67 ascii file.name

ip dhcp pool _WEBADMIN next-server 192.168.1.23
```
