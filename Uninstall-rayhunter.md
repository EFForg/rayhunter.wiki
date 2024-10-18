To uninstall rayhunter and reset the Orbic device to factory settings run the following commands from the rootshell on the device. 

```
echo 3 > /usrdata/mode.cfg
rm -rf /data/rayhunter /etc/init.d/rayhunter-daemon /bin/rootshell.sh
reboot
```
your device is now unrooted and rayhunter free! 