SPLASH-UI - ANIMATED SSH LOGIN SCREEN
====================================

Repository:
https://github.com/FriendlyGriffin/bash-Scripts

OVERVIEW
--------
SPLASH-UI is a Bash-based terminal animation that displays an embedded,
40-frame splash screen. It is configured to start automatically when the
selected sudo-enabled Linux account connects through an interactive SSH
session.

The script is installed at:
/Services/SPLASH-UI.sh

The animation runs as the account that logs in. The account may have sudo
privileges, but the animation itself must NOT be launched with sudo.

FEATURES
--------
- Continuously loops the embedded terminal animation.
- Automatically scales the animation to fit the terminal window.
- Supports playback speed, ANSI color, loop count, and scaling options.
- Monitors system-wide CPU and RAM usage.
- Pauses when CPU usage OR RAM usage reaches 90 percent or higher.
- Waits until both CPU and RAM usage fall below 90 percent.
- Restarts the animation from Frame 1 after resource usage recovers.
- Restores the terminal display and cursor when stopped with Ctrl+C.

REQUIREMENTS
------------
- Linux with Bash.
- Python 3.
- An interactive terminal, such as an SSH terminal.
- Permission to traverse /Services and read the script.

CPU and RAM monitoring uses Linux /proc/stat and /proc/meminfo.

RUN THE SCRIPT MANUALLY
-----------------------
The script can be run by the target user with:

    /bin/bash /Services/SPLASH-UI.sh --loops 0

Or make it executable and run it directly:

    sudo chmod 755 /Services/SPLASH-UI.sh
    /Services/SPLASH-UI.sh --loops 0

The animation loops continuously. Press Ctrl+C to stop it and return to the
shell prompt.

COMMAND-LINE OPTIONS
--------------------
-f, --fps <num>       Playback speed in frames per second (default: 15)
-l, --loops <num>     Number of loops; 0 means infinite (default: 0)
-c, --color <ansi>    ANSI color code, for example "1;36"
-n, --no-scale        Disable automatic terminal-size scaling
-h, --help            Display the script help

Examples:

    /Services/SPLASH-UI.sh --fps 20 --loops 0
    /Services/SPLASH-UI.sh --color "1;36" --loops 0
    /Services/SPLASH-UI.sh --loops 3
    /Services/SPLASH-UI.sh --help

CPU AND RAM PROTECTION
----------------------
The script checks system resource usage approximately every two seconds.
Its current settings are:

    CPU_LIMIT = 90.0
    RAM_LIMIT = 90.0
    RESOURCE_CHECK_INTERVAL = 2.0

If CPU usage or RAM usage reaches 90 percent or higher, playback pauses and
a waiting message is displayed. The script does not launch another copy of
itself. Once BOTH CPU and RAM usage are below their thresholds, the animation
starts again from Frame 1.

To change the thresholds or check interval, edit these settings in the
embedded Python section of /Services/SPLASH-UI.sh.

SSH-ONLY AUTOMATIC STARTUP FOR THE SUDO-ENABLED USER
----------------------------------------------------
This setup is intended for one selected sudo-enabled account. It starts the
animation for an interactive SSH login by that account. It is not intended
to start the animation for local terminal logins, su sessions, or other
users' SSH sessions.

The animation does not need root privileges. Root or sudo is only needed to
edit the SSH server configuration and set shared-file permissions.

1. Configure the SSH server environment marker

Edit the SSH server configuration:

    sudo nano /etc/ssh/sshd_config

Add the following at the end of the file. Replace YOUR_SUDO_USER with the
actual Linux username that should receive the animation:

    Match User YOUR_SUDO_USER
        SetEnv SPLASH_SSH_LOGIN=1

Validate the SSH configuration before reloading the service:

    sudo sshd -t

If validation succeeds, reload SSH. Use the service name for your Linux
distribution:

    sudo systemctl reload ssh

If your system uses sshd as the service name instead:

    sudo systemctl reload sshd

Keep your current administrative session open while testing a new SSH
connection, so you can correct the configuration if needed.

2. Add the launcher to the selected user's .bashrc

Log in as the selected account and edit its Bash configuration:

    nano ~/.bashrc

Add this block, replacing YOUR_SUDO_USER with the exact account name:

    # Start SPLASH-UI only for this account's interactive SSH login.
    if [[ $- == *i* && -t 1 \
          && "${SPLASH_SSH_LOGIN:-}" == "1" \
          && "$(id -un 2>/dev/null)" == "YOUR_SUDO_USER" \
          && -z "${_SPLASH_UI_LOGIN_STARTED:-}" ]]; then
        export _SPLASH_UI_LOGIN_STARTED=1
        /bin/bash /Services/SPLASH-UI.sh --loops 0
    fi

Make sure the account's login startup file loads .bashrc. Bash uses the
first available file among ~/.bash_profile, ~/.bash_login, and ~/.profile.
A typical profile contains:

    if [ -n "${BASH_VERSION:-}" ] && [ -f "$HOME/.bashrc" ]; then
        . "$HOME/.bashrc"
    fi

Do not add a duplicate source line if the login file already loads .bashrc.

3. Set and verify script permissions

The selected account needs permission to traverse /Services and read the
script. A typical read-and-execute permission setup is:

    sudo chmod 755 /Services
    sudo chmod 755 /Services/SPLASH-UI.sh

Mode 755 allows users to read and execute the script while only the owner
can modify it. Avoid mode 777 because it allows other local users to change
the script.

Check the permissions and directory path:

    ls -ld /Services /Services/SPLASH-UI.sh
    namei -l /Services/SPLASH-UI.sh

4. Test the setup

Open a new SSH connection directly as the configured user:

    ssh YOUR_SUDO_USER@SERVER_ADDRESS

The animation should start automatically and loop continuously. Press
Ctrl+C to stop the animation and return to the command prompt.

To confirm the SSH marker is present in that session, run:

    printf '%s\n' "$SPLASH_SSH_LOGIN"

The expected value is:

    1

LOGIN TYPES
-----------
Direct interactive SSH login as the configured account: starts the animation.
Local terminal login: does not start the animation.
su or su -: does not start the animation as a direct SSH login.
SSH login as another account: does not start the animation.
SFTP, SCP, and non-interactive SSH commands: no animation; these do not
provide the interactive terminal required by the splash screen.

TROUBLESHOOTING
---------------
Check that Python 3 is installed:

    python3 --version

Check access to the script:

    test -x /Services && echo "Services directory: OK"
    test -r /Services/SPLASH-UI.sh && echo "Script readable: OK"

Run the animation manually as the selected user:

    /bin/bash /Services/SPLASH-UI.sh --loops 0

Validate the SSH configuration:

    sudo sshd -t

Check the SSH marker from a direct SSH session as the configured account:

    printf '%s\n' "$SPLASH_SSH_LOGIN"

If manual playback works but automatic playback does not, verify the Match
User block, reload the SSH service after configuration changes, confirm the
username in .bashrc is correct, and make sure the account's login profile
loads .bashrc.

IMPORTANT NOTES
---------------
- Run the animation as the logging-in user, not with sudo.
- Sudo/root access is required only for administrative changes such as
  editing /etc/ssh/sshd_config and changing shared-file permissions.
- The automatic-start example is for interactive Bash sessions using
  OpenSSH's SetEnv directive to set SPLASH_SSH_LOGIN for the selected user.
- This README documents the UI script at /Services/SPLASH-UI.sh. If the
  filename or location changes, update the launcher and permission commands
  to match the new path.
