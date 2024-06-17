Welcome to the stellars-jupyterlab-ds wiki!

**2024-06-15** - changes to the volumes structure

- Major change to the volumes layout in the project, changed `home` volume to mount under `/home` instead of the previous `/home/lab`
- Major change to the workspace layout in the project, changed `workspace` volume mount point to `/home/lab/workspace` from `/mnt/workspace`

Migration instructions for new volumes structure
1. create new volume in the `docker-compose.yml` with the name `new-home`
1. create temporary directory `/mnt/home` and mount `new-home` volume
1. start the platform 
1. remove symlink `/home/lab/workspace`, it will be replace with a mountpoint
1. copy contents of the `/home` to `/mnt/home`
1. shut down platform
1. delete `home` volume
1. clone `new-home` to `home` volume
1. delete `new-home` volume and remove from `docker-compose.yml`
1. start the platform

