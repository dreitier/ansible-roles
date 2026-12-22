# journald

Drop-in `/etc/systemd/journald.conf.d/size.conf`: upper bound of the persistent journal
(`journald_system_max_use`) and, optionally, the storage mode (`journald_storage: volatile` keeps the journal in
RAM, limited by `journald_runtime_max_use` – e.g. hosts running from an SD card). journald restarts when the
drop-in changes; with `journald_storage: persistent` the journal is then flushed to `/var/log/journal` right away,
without a reboot.

All variables: [`defaults/main.yml`](defaults/main.yml).
