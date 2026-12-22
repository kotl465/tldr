# machinectl copy-from

> Copy files or directories from a running container into the host system.
> See also: `machinectl copy-to`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/machinectl.html>.

- Copy a file or directory from a container onto the host at the same path:

`sudo machinectl copy-from {{machine_name}} {{path/to/source}}`

- Copy a file or directory from a container onto the host at a specific destination path:

`sudo machinectl copy-from {{machine_name}} {{path/to/source}} {{path/to/destination}}`

- Overwrite the target file on the host:

`sudo machinectl copy-from --force {{machine_name}} {{path/to/source}} {{path/to/destination}}`

- Display help:

`machinectl copy-from {{[-h|--help]}}`
