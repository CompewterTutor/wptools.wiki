# Welcome to the wptools wiki!

wptools is a small collection of shell scripts to manage Wordpress installations - specifically, it helps manage backups and staging/development servers for wordpress development.

If you need help on the commandline, wptools has a fully featured --help function for all commands. It has logging built into it as well as the ability to do a `--dry-run` and see what the commands are that wptools runs in the background. Logs are by default located at /usr/var/log/wptools.log

Future additions:
- Include a command to generate a staging environment directly from a production site either located on the same server or a remote one
- Handle any ssl certs through `certbot`. 
- Syncing both the database and the file structure of the sites across all environments (dev, staging, and production) with a single command with an option to generate a crontab to do this automatically.

# Typical Setups
> You can setup your environment variables ahead of time via the setup command or by copying .env.sample to a new file named .env in either the project root or your user's home folder.

## Single Server
When you are running multiple environments on a single server instance, your setup is less complicated than that of a multiple server setup.

.env setup

## 2 Server
> This is typically when you are running a single server for your live production site and for another for both development and staging.

.env setup

Next you need to make sure that the servers are able to talk to each other via ssh. This requires creating a valid key and copying the public keys to the appropriate places on the target servers (most likely `~/.ssh/authorized_keys)

## 3 Servers
> When you have all three environments on different servers, use this setup

Next you need to make sure that the servers are able to talk to each other via ssh. This requires creating a valid key and copying the public keys to the appropriate places on the target servers (most likely `~/.ssh/authorized_keys)
