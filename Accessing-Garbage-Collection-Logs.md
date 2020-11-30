## Garbage Collection Logs

When troubleshooting with RedHat it is important you give them the GC logs. These are automatically written to the filesystem at 
`/opt/eap/standalone/log/gc.log`.

Run `oc rsync podname:/opt/eap/standalone/log/gc.log ./` to bring the logs to your workstation. Tar them up `tar -zcfv gc.log.tar.gz <path>/gc.log` and send them away. 