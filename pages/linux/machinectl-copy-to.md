# machinectl copy-to

> Copy files or directories from the host system into a running container.
> See also: `machinectl copy-from`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/machinectl.html>.

- Copy a file or directory from the host into a container at the same path:

`sudo machinectl copy-to {{machine_name}} {{path/to/source}}`

- Copy a file or directory from the host into a container at a specific destination path:

`sudo machinectl copy-to {{machine_name}} {{path/to/source}} {{path/to/destination}}`

- Overwrite the target file in the container:

`sudo machinectl copy-to --force {{machine_name}} {{path/to/source}} {{path/to/destination}}`

- Display help:

`machinectl copy-to {{[-h|--help]}}`
