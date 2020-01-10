# Cisco IOS

## Read/write files in flash

### Read
``more bootflash:<filename>``
### Write
```#tclsh
(tcl)#puts [open bootflash:<filename.txt> w+] {
+>!
+>This is a test comment
+>!
+>}
(tcl)#tclquit```