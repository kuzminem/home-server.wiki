CLI: `http://192.168.1.1/a`

PXE-сервер: `ip dhcp pool _WEBADMIN next-server 192.168.1.23`

`ip dhcp pool _WEBADMIN option 66 ascii tftp://192.168.0.5/6.0.36/wtware.pxe`
