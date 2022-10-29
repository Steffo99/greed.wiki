This installation procedure assumes you are on a Linux system, using `bash` and have `python3` installed. 

## Requirements

* [Git](https://git-scm.com/)
* [Python 3.8 (or higher)](https://www.python.org/)
* An Internet connection
* A Telegram bot token (obtainable at [@Botfather](https://t.me/Botfather))
* A payment provider token (obtainable by [connecting a provider with your bot](https://t.me/Botfather))

Consider renting a virtual private server (VPS) to host the bot on; a cheap one should do, as greed is pretty lightweight! :)

## Steps

1. Download the project files by running:
   ```console
   $ git clone https://github.com/Steffo99/greed.git
   ```
   
1. Enter the newly created folder:
   ```console
   $ cd greed
   ```

1. Create a new venv:
   ```console
   $ python3 -m venv venv
   ```

1. Activate the venv:
   ```console
   $ source venv/bin/activate
   ```

1. Install the project requirements:
   ```console
   $ pip install -r requirements.txt
   ```
   
1. _Optional:_ For colored console output, install [coloredlogs](https://pypi.org/project/coloredlogs/):
   ```console
   $ pip install coloredlogs
   ```

1. Generate the configuration file:
   ```console
   $ python -OO core.py
   ```

1. Edit the configuration file `config.toml`, adding your bot and payment tokens to it:
   ```console
   $ nano config/config.toml
   ```
   (Press **Ctrl+X** and then two times **Enter** to save and quit `nano`.)

   > Beware to not enter your configuration in the `template_config.toml` file, as it will be ignored and may cause trouble when updating.

1. _Optional:_ customize the files in the `strings` folder for custom messages.

1. Start the bot:
   ```console
   $ python -OO core.py
   ```

1. Open Telegram, and send a `/start` command to your bot to be automatically promoted to 💼 Manager.

1. Stop the bot by pressing **Ctrl+C**.

## Running the bot

After the installation, to run the bot, you'll need to:

1. Activate the venv (if it has not already been activated in the current console session):
   ```console
   $ source venv/bin/activate
   ```

1. Start the bot:
   ```bash
   $ python -OO core.py
   ```

## Keep the bot running

If you want to keep the bot open even after you closed your terminal window, you'll need to use an external program, such as:

- `screen` (easier, but doesn't restart automatically)
- `systemd` (recommended, but more complex)

### `screen`

1. Open a `screen` that will be running the bot with the following command:
    ```console
    $ screen venv/bin/python -OO core.py
    ```
    To safely detach the screen, press Ctrl+A and then Ctrl+D.

### `systemd`

Assuming you downloaded `greed` in `/srv/greed`:

1. Create a new user named `greed`:
   ```console
   $ useradd greed --system
   ```
   
1. Give ownership of the greed folder you downloaded earlier to the `greed` user:
   ```console
   $ chown -R greed: /srv/greed
   ```

1. Create a new file in `/etc/systemd/system` named `bot-greed.service` with the following contents:
   ```ini
   [Unit]
   Name=bot-greed
   Description=Greed Bot
   Wants=network-online.target
   After=network-online.target nss-lookup.target
   
   [Service]
   Type=exec
   User=greed
   WorkingDirectory=/srv/greed
   ExecStart=/srv/greed/venv/bin/python -OO /srv/greed/core.py
   Environment=PYTHONUNBUFFERED=1
   
   [Install]
   WantedBy=multi-user.target
   ```

1. Start the `bot-greed` service:
   ```console
   $ systemctl start bot-greed
   ```
   
1. If everything goes well, enable the bot-greed service, so it will automatically start on a reboot:
   ```console
   $ systemctl enable bot-greed   
   ```

## Updating

To update the bot, run the following commands:

```console
$ git stash
$ git pull
$ git stash pop
```

> If you're using an older version of greed, you may need to recreate the configuration, as greed doesn't use `config.ini` anymore and but uses `config.toml` instead.
