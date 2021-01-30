From @geepie:

Please find the systemd files I use.
pg_listen executable is in `/usr/bin/pg_listen`
Multiple configs are in `/etc/pg_listen/xxx.conf`
Config file contains the cmd args `postgres://db-uri channel [/path/to/program] [args]`

I test the following commands:
```
systemctl enable pg_listen
systemctl disable pg_listen
systemctl stop pg_listen
systemctl start pg_listen
systemctl enable pg_listen@xxx
systemctl disable pg_listen@xxx
systemctl stop pg_listen@xxx
systemctl start pg_listen@xxx
postgres@db# NOTIFY foo, E'hi\n';
```

/etc/systemd/system/pg_listen.service
```
[Unit]
Description=PG Listen
After=postgresql.service

[Service]
Type=oneshot
ExecStart=/bin/true
ExecReload=/bin/true
RemainAfterExit=on

[Install]
WantedBy=multi-user.target
```

/etc/systemd/system/pg_listen@.service
```
[Unit]
Description=PG Listen %i
AssertPathExists=/etc/pg_listen/%i.conf
PartOf=pg_listen.service
ReloadPropagatedFrom=pg_listen.service
Before=pg_listen.service

[Service]
ExecStart=/bin/sh -c "/usr/bin/pg_listen $(cat /etc/pg_listen/%i.conf)"
Restart=on-failure

[Install]
WantedBy=pg_listen.service
```