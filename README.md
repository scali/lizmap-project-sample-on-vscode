# Lizmap project sample (for VSCode)

## Requirements

On Windows machines, use [WSL / Ubuntu](https://learn.microsoft.com/en-us/windows/wsl/) for easy dependencies management

### Dependencies

VSCode tasks use `lftp` to connecting and synchronising files via FTP. 

Install it on `WSL` :

```sh
sudo apt-get install lftp
```

### Variables and environment

In the file `.vscode/settings.json`, replace the tag `<lizmap-ftp-host>`, `<lizmap-ftp-user>` and `<lizmap-web-root-url>` by the values of the Lizmap instance

Create a `.env` file (but don't commit it !) with this content :

```sh
PASSWORD=****
```

## Publish a map in Lizmap server with a VSCode task

Tasks are defined in the file `.vscode/tasks.json`

> [!NOTE]
> For this sample project, the task `Publish to Lizmap` will be launch with the command defined in the field `command` of the JSON file

1. Open a new terminal on VSCode

2. Hit `Ctrl+Shift+B` to launch the project tasks

3. See the task box in the terminal ribbon :

![alt text](image.png)

4. Check the logs & replay the task :-)
