## Set up SSH keys on your laptop and on Github

1. Generate key via `ssh-keygen`
2. Upload this key to `Github > Settings > SSH Keys > Add new key`

>[!NOTE]
> This allows you to push edits without entering your password every single time

## Clone this repo via SSH

```shell
git clone git@github.com:UoM-Robotics-Society/uom-robosoc.com.git
```

## Create a new branch

```shell
git checkout -b feature/updating-project-page
```

Make your edits, check the website still builds, commit and push!