## PURPOSE
This technical documentation presents the guidelines (e.g server installation instructions, configuration of system elements) allowing preparation, configuration and maintenant in operational state of the Artifical Intelligence server hosting AI agents infrastructure.

The services provided by an AI server are focus on:
- AI agents harness execution environment
- Automated tasks (e.g; software development factory stakeholder) by AI agent instances

# HARDWARE LAYER
Current hardware configuration of the node is based on a DELL Precision Tower 7810:
- CPU: 2 x Intel Xeon ES-2660 2Ghz (14 cores)
- RAM: 128 GB (8x 16 Go DDR4)
- Hard disks:
  - NVMe SSD 512 GB (Operation System & Linux based applications)
  - ATA 3 TB (data)
- 1 NIC 1Gbps
- Graphic card: NVIDIA Quadro M4000 (RAM 8GB)

## BIOS
See [Debian-installation](CYDEL01-debian-installation.md) procedure to prepare a server.

Current prepared server configurations is:
- FQDN: __ai1.cybnity.tech__

# OPERATING SYSTEM LAYER

## System Backup
The automatic backup of essential system files and/or data folder which could need to be restored in case of system failure is managed via [RCLONE](https://rclone.org/).

### Rclone Installation
- Check __rclone__ version installed by default by Debian OS via command `rclone version`
- Update an existing installation via command `rclone selfupdate`
  - When "invalid hashsum signature" error is shown (known issue about incompatible go-crypto lib):
    - remove old rclone version from command: `apt-get remove rclone`
    - install __curl__ tool via command `apt-get install curl`
    - re-install rclone from standard .deb package via command `curl https://rclone.org/install.sh | bash`
    - check latest rclone version from `rclone version`
    
### Rclone Config for remote server access
- Start rclone configuration via command `rclone config` (including recipient protocol, account, private key generation)
- Check recorded remote server via command `rclone listremotes`
- Create a dedicated server account onto remote server (e.g; SFTP server) ensuring the backup files storage where Rclone will push the backup snapshots
- Test rclone connection to a remote server name via command `rclone lsd <remote_name>:`

### Rclone Credential configuration
- Create rclone configuration files folder into __/etc/rclone__ folder via command: `mkdir /etc/rclone/ssh-keys`
- Create an authentication private/public key pair (usable for future Rclone SSH client authentications when executing SFTP connections to remote storage server) on the system allowing to manage authentication without usage of the FTP account interactive password mode via command: `ssh-keygen`
  - Target storage of generated key pair file location shall be defined to __/etc/rclone/ssh-keys/id_rclone__
  - Passphrase entry does not need to be defined regarding generated private key (never shared/transmitted out of the server)
  - __id_rclone__ (file containing the RSA private key when using SSH protocol version 1) and __id_rclone.pub__ (file containing the RSA public key for authentication when you are using the SSH protocol version)
- From root account, add READ ONLY permission to any other account for the credentials file access (originally owned by root) via command `chmod o=r /etc/rclone/ssh-keys/id_rclone` and `chmod o=r /etc/rclone/ssh-keys/id_rclone.pub`
- Create a user certificate file
- Create `rclone.conf` file into `/home/openrig/.config/rclone/` folder for usage since openrig account:
```
  [nas_backup_server]
  type = sftp
  host = nas.agnet
  user = cydel1_ai1
  override.no_check_certificate = true
  key_use_agent = false
  #key_file = /etc/rclone/ssh-keys/id_rclone
  #pubkey_file = /etc/rclone/ssh-keys/id_rclone.pub
```

### Rclone remote backup folder sync
- Create remote repository for backup reception via command `rclone mkdir <remote_name>:path/to/directory`
- List content of a directory via command `rclone ls <remote_name>:path/to/directory`
- Sync each local directory (e.g; /home/local/directory) to a remote directory, deleting any excess files in the directory via command `rclone sync --interactive /home/local/directory <remote_name>:path/to/directory`
  - about OpenRig configuration stored into openrig account (e.g; `/home/openrig`)
  - about data folder (e.g; `/mnt/data/@data` or `/mnt/data/@home`) managed by rig agents and topologies
  
- Mount the remote path `/mnt/ai-data` to the local path `/mnt/data/@data`

## Terminal
- Check that TMUX (terminal multiplexer is installed by default) via command `tmux -V`
- If not installed, install TMUX via command `apt install tmux` (check latest version installation from [Tmux install doc](https://tmux.app/install/ubuntu/))

# INFRASTRUCTURE SERVICES

## Storage

## Monitoring & Logging

## Networking
### External FQDN visibility
Add __a1.cybnity.tech__ into DNS server configuration routing to the server.

## Security

#### SSH configuration from server machine
- Check the client version (via command: `ssh -V`) or packages list (via command: `apt policy openssh-client`)

#### SSH Keys per client machine
A SSH key for access to the AI server through SSH is required by each client machine allowing its log in a key and not a password.

See [SSH key documentation for Debian 13 documentation](https://computingforgeeks.com/using-ssh-and-ssh-keys-on-debian/) and [SSH Keys set up on Debian doc](https://phoenixnap.com/kb/generate-ssh-key-debian-10) for help.

From a client machine (e.g; other openrig node):
1. Generate ssh keys & share between machines
   - Check the client version (via command: `ssh -V`) or packages list (via command: `apt policy openssh-client`)
   - Generate Ed25519 key pair (short, fast to verify right key type for anything that will connect to from Debian) via command:
   ```
     # Generate a key pair dedicated to the client machine to be usable for its authentication/authorization to SSH server machine
     # add comments (-C option) to say which machine the key lives on
     ssh-keygen -t ed25519 -C "openrig@<client machine name1>"
  
     # save key pair into user home sub-folder (e.g; /home/<useraccount name>/.ssh/<client machine name1>_ed25519)
     # don't user a passphrase for protection of the private key (because required at each client restart for restablishment of tailscale ssh flow based on SSH key authentication)
   ```
   - Copy the __generated public key__ to the SSH server machine (for the dedicated server openrig account) via command: `ssh-copy-id -i .ssh/<client machine name1>_ed25519.pub "[openrig client machine dedicated user account]@[server hostname or IP]"`
     - The authorized client key have been copied into the user account file `/home/useraccount/.ssh/authorized_keys` on the SSH server
2. Set server host in client ssh config
   - Add name of the SSH server host into client ssh config file `~/.ssh/config` to turn `ssh -i ~/.ssh/<client machine name1>_ed25519 <useraccount name>@<server hostname or IP>` into `ssh ai1` for every tool using SSH:
   ```
      Host <host label>
          Hostname <server machine ip address or hostname>
          User <user account name>
          IdentityFile ~/.ssh/<client machine name1>_ed25519
          IdentitiesOnly yes
          
      Host *
          AddKeysToAgent yes
          ServerAliveInterval 60
   ```
   - Include the `Host *` block at the end for settting every host shares
   - Make a copy of the file into the default SSH loaded configuration as `/etc/ssh/ssh_config.d/20-ai1-ssh-server.conf`
   - Lock the configuration file via `chmod 600 ~/.ssh/config`
   - Check what ssh will actually use via command: `ssh -G <host label> | grep -E '^(hostname|user|port|identitiesonly|serveraliveinterval|addkeystoagent) '`

3. Test SSH access
   Test push of a file based on SSH key authentication from client to server via:
   ```
     # Push a file from client machine to SSH server
     scp test.txt <host label>:`
      
     # Check received file from SSH server command line
     ls test.txt
   ```
#### Optional disabled password authentication
To prevent brute-force attacks from intruders attempting to log in to the SSH server, and after validated that log via ssh key is enabled, execute on SSH server:
- Edit the `/etc/ssh/sshd_config` file and set the line:
```
  PasswordAuthentication no
  ChallengeResponseAuthentication no
```
- Restart the SSH service to apply changes via command `sudo systemctl restart ssh`

### Routing
- Open 7443 tcp port required by OpenRig on iptables (see [OpenRig doc about machines pairing](https://openrig.dev/guides/multiple-machines)) via command:
```
  # Open TCP/7443 for all
  iptables -A INPUT -p tcp --dport 7443 -j ACCEPT
```

### Firewall
Authorize [OpenRig sub-network](https://www.it-connect.fr/configurer-un-pare-feu-local-sous-debian-11-avec-ufw/#A_Autoriser_une_adresse_IP_ou_un_sous-reseau) to discuss between OpenRig peers via command `ufw allow 7443/tcp`.

Check authorized ports by firewall via command `ufw status numbered`.

# APPLICATION SERVICES
## Automation scripts
Any custom application script shall be stored into `/usr/local/bin`.

## Mail tool installation
### Sendmail
- Install __sendmail__ via command `sudo apt install sendmail sensible-mda sendmail-bin sendmail-cf mailutils libsasl2-modules`
- Edit `/etc/hosts` and add `hostname` on the line:
  ```
    127.0.0.1  ai1.cybnity.tech
    127.0.0.1  localhost
    127.0.0.1  localhost.cydel <server hostname>
  ```
- Configura SMTP
  - Create directory `/etc/mail/authinfo` for SMTP configurations if not yet existing:
  ```
    # SMTP configurations directory creation
    sudo mkdir /etc/mail/authinfo
    
    # Set permissions
    sudo chmod -R 700 /etc/mail/authinfo
  ```
  - Create custom file for SMTP authentication `sudo nano /etc/mail/authinfo/smtp-auth` including:
  ```
    AuthInfo:[smtp-host] "U:<server dedicated email address account>" "I:<server dedicated email address account>" "P:<mail account password>"
  ```
  - As root, generate a hashed database map for the above created authentication credentials via command `makemap hash /etc/mail/authinfo/smtp-auth < /etc/mail/authinfo/smtp-auth`
  - Change permissions via `sudo chmod 600 /etc/mail/authinfo/smtp-auth`
  - Add or verify the lines BEFORE MAILER_DEFINITIONS of file `/etc/mail/sendmail.mc` like:
  ```
    MASQUERADE_AS(`cybnity.tech')dnl
    MASQUERADE_DOMAIN(`cybnity.tech')dnl
    include(`/etc/mail/tls/starttls.m4')dnl
    define(`SMART_HOST',`[smtp-host]:25')dnl
    define(`RELAY_MAILER_ARGS', `TCP $h 25')dnl
    define(`ESMTP_MAILER_ARGS', `TCP $h 25')dnl
    define(`confAUTH_OPTIONS', `A p')dnl
    TRUST_AUTH_MECH(`EXTERNAL DIGEST-MD5 CRAM-MD5 LOGIN PLAIN')dnl
    define(`confAUTH_MECHANISMS', `EXTERNAL GSSAPI DIGEST-MD5 CRAM-MD5 LOGIN PLAIN')dnl # Authentication mechanisms offered
    FEATURE(`authinfo', `hash /etc/mail/authinfo/smtp-auth.db')dnl # Path to the hashed authinfo map
    define(`confCACERT', `/etc/ssl/certs/ca-certificates.crt')dnl # CA bundle used to verify the SMTP server
  ```
    See [Amen configuration example doc](https://www.amen.fr/support/configuration-compte-email-logiciel-client/).
  - As root, regenerate the active configuration file (compile `.mc` file in `.cf`) via command `sudo m4 /etc/mail/sendmail.mc > /etc/mail/sendmail.cf`
  - Restart Sendmail via commands:
  ```
    sudo systemctl restart sendmail
    sudo systemctl status sendmail
  ```
  - Set the automatic start of Sendmail service at server boot via command `sudo systemctl enable sendmail.service`
- Test message send via sendmail commands:
```
  # Test direct simple message via mail (sendmail wrapper)
  echo "Test body" | mail -s "Test subject" <recipient mail address>
  
  # prepare a message header file
  cat <<EOF > header.txt
  X-Priority: 1 (Highest)
  From: AI Server <sender mail address>
  To: <recipient mail address>
  Date: 2026-12-10T14:18:55 +0200
  Subject: subject Test
  Content-Type: text/plain; charset=utf-8
  Content-Disposition: inline
  Content-Transfer-Encoding: 8bit
  MIME-Version: 1.0
  Disposition-Notification-To: <sender mail address>
  EOF
  
  # Create a message body file
  echo "Hello world!" > message2.txt
  
  # in no-interactive mode with sent file attached via sendmail (because msmtp does not support attachment)
  # see sendmail arguments at https://linux.die.net/man/8/sendmail.sendmail
  cat header.txt message2.txt | sendmail <recipient mail address>
  
  # Check logs about sendmail from journal
  sudo journalctl -u sendmail
```

### Msmtp
- Install __msmtp__ tools allowing to send mail from command line (`sudo apt install msmtp -y`)
- Install __msmtp-mta__ tools allowing to replace Sendmail with lightweight SMTP client from command line (`sudo apt install msmtp-mta -y`)
- As root, create (or replace exitsing) symbolic link for link __sendmail__ to __msmtp__ via command: `ln -sfn /usr/bin/msmtp /usr/sbin/sendmail`
- Verify that symbolic link to sendmail have been replaced to msmtp tool via `ls -la /usr/sbin/sendmail`
- Create `/var/log/msmtp` file with msmtp group assigned via:
```
  # create a system group
  sudo addgroup --system msmtp
  
  # add existing user to sendmail mail group (authorized usage from account command line)
  sudo adduser openrig mail
  
  # addd mail and openrig into msmtp group
  sudo usermod -aG msmtp mail
  sudo usermod -aG msmtp openrig
  
  # check assigned user to groups
  sudo getent group msmtp
  sudo getent group mail
  
  sudo touch /var/log/msmtp
  sudo chown -R root:mail /var/log/msmtp
  sudo chmod -R 660 /var/log/msmtp
```
- As __root__, create the global configuration file `/etc/msmtprc` for all system users (else into `~/.msmtprc` for only one user) as:
```
  # default values for any account
  defaults
  auth            on                                    # Enable SMTP authentication
  tls             on                                    # Use TLS for secure connection
  tls_trust_file  /etc/ssl/certs/ca-certificates.crt    # path to trusted certificate authorities
  logfile         /var/log/msmtp                        # path to msmtp logs storage folder
  set_from_header on
  
  # parameters for custom account (e.g; free, Amen, gmail smtp server)
  account amen
  host    smtp-fr.securemail.pro                        # Hostname of SMTP server
  port    25                                            # SMTP server port
  from    [user@domain]                                 # used mail address for mail message header "From"
  user    [user@domain]                                 # used mail address for SMTP authentication
  password [apassword]                                  # SMTP account password
  tls_starttls  on                                      # Enable starttls
  tls_certcheck on                                      # Enable the TLS certificate verification (or tls_nocertcheck)
  
  # Define default account to use
  account default : amen
```

- In case of TLS/SSL handshake failures (e.g; during CACert check for trusted SMTP CA):
```
  sudo apt install --reinstall ca-certificates
```

- Test a message send to an external recipient address via msmtp commands:
```
  # prepare message as a file
  cat <<EOF > message.txt
  From: tools@cybnity.tech
  To: contact@cybnity.org
  Subject: test subject
  
  Hi,
  This is a test body
  By
  EOF
  
  # send message defined by file (via default account)
  cat message.txt | msmtp <recipient mail address>
  
  # send message defined by file (via specific account)
  cat message.txt | msmtp -a amen <recipient mail address>
```

- Test mail send via command `echo "test msg body" | mail -s "test subject" [recipient mail address]`
- Check logs via command `sudo tail -f /var/log/mail.log`

## Tailscale installation
### Tailscale account creation
Create an account on https://login.tailscale.com/ based on GitHub account (e.g; xxxxx@cybnity.tech existing github account of CYFAB tool).

### Tailscale on each client machine
Install Tailscale client on client machine which should connect to AI1 server over SSH (e.g; for openrig rigs collaboration), and connect to Tailscal network via GitHub accounts.

See [Tailscale doc](https://tailscale.com/docs/install) for help.

- Identify the tailscale private address via command: `tailscale ip -4`
- Enable tailscale SSH via command: `tailscale set --ssh`

### Tailscale on AI server
- As root, install Tailscale according to Linux mainstream distributions (see [Mainstream distributions doc](https://tailscale.com/docs/install/linux)) via command `curl -fsSL https://tailscale.com/install.sh | sh`
- Start Tailscale client via command `tailscale up --hostname ai1.cybnity.tech --ssh`
- From any other machine's web browser, open the shown Tailscale link for authorize entry of the server machine into the private network
- Check private ip address via command `tailscale ip -4`
- Enable tailscale SSH via command: `tailscale set --ssh`
- Check visible machine status over SSH via command `tailscale status` (presenting visible machine ip addresses)
- Disable and delete password for existing openrig account via command `passwd -dl openrig` (login becoming only based on a key)
- Modify the attributes of existing openrig account via command `sudo usermod -aG sudo openrig` (add openrig account to the sudo group via -G option, and secondary group via -a option) that define openrig command shall be executed as admin only when it asks
- Copy the ssh key file across to openrig (same key that opened root opens openrig) via:
```
  # Create sudoers permission about no password use
  echo "openrig ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/90-openrig
  
  # Only when not yet existing
  mkdir -p /home/openrig/.ssh
  
  # Only if additional ssh key used by root account shall be accessible by openrig (else use already existing SSH server keys)
  cp /root/.ssh/authorized_keys /home/openrig/.ssh/
  
  chown -R openrig:openrig /home/openrig/.ssh
```
- Allow Tailscale traffic through Tailscale by the firewall via command: `ufw allow in on tailscale0` (on the server and client machines)
- Allow OpenSSH traffic by the firewall via command: `ufw allow OpenSSH`
- Activate firewall on system startup via command: `ufw --force enable`
- Set extra settings to SSH server to disable root login and password authentication through ssh (only key based authentication enabled) via creation of `/etc/ssh/sshd_config.d/99-openrig.conf` file:
```
  PermitRootLogin no
  PasswordAuthentication no
  KbdInteractiveAuthentication no
```
- Test configuration and reload ssh service via commands:
```
  # Check ssh configuration
  sudo sshd -t
  
  # Reload ssh server to read new defined rules
  sudo systemctl reload ssh
```
- If server exposed to Internet, remove the temporary rule about OpenSSH for close any door open to external network than over Tailscale via commands:
```
  # Disable OpenSSH traffic from external
  ufw delete allow OpenSSH

  # Disable default SSH traffic from external
  ufw delete allow ssh

  # Check that only "Anywhere on tailscale0" traffic are allowed from anywhere
  ufw status
```

- Check that only __tailscale0__ network traffic are authorized to the AI server via command: `sudo ufw status`
- From each machine pre-connected onto the Tailscale network, verify that it is able to see the server via command: `ping <other machine name defined in Tailscale network>`

## NVM installation (optional)
Node Version Manager (NVM) tool can be installed for Openrig execution over other Node.js version that can be switched from the openrig user account.

See [Install Node.js with NVM documentation](https://linuxcapable.com/how-to-install-node-js-on-debian-linux/) for install and manage several Node.js versions:
- As root, update Debian required packages via command `apt update`
- As root, install curl to download the NVM installer, along with the CA certificates and the libatomic library:
```
  apt install -y curl ca-certificates libatomic1
```

## NodeJS & NPM installation
OpenRig requiring Node.js 22 or 24 stack, Debian repository does not include up-to-date Node.js version by default.

- Install Node.js 24 from NodeSource repository via:
```
  curl -fsSL https://deb.nodesource.com/setup_24.x -o nodesource_setup.sh

  # From root account, into openrig $HOME folder
  sh nodesource_setup.sh

  apt-get install -y nodejs
```
- Check that installed Node.js version >24 via command: `node -v`
- Check installed version of npm via command: `npm -v`
- Check installed version of npx via command: `npx -v`

### Node apps runtime configuration
Set NPM to put apps in a folder of openrig account (never need of admin rights to install Node apps) via commands:
```
  npm config set prefix ~/.local
  
  echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
  exec bash
```

See [doc](https://computingforgeeks.com/install-nodejs-ubuntu-debian/) for help.

## OpenRig tools installation
Install the openrig platform via command (`-g` means globally as commands it can run from anywhere; `@openai/codex` is for Codex coding agent installation):
```
  npm install -g @openrig/cli @openai/codex
  rig --version
  codex --version
```

## Herdr installation
Herdr shows every agent as its own tile and run on the server.

Install Herdr via commands:
```
  curl -fsSL https://herdr.dev/install.sh | sh
  exec bash
  herdr --version
```

## Claude Code Agent installation
Claude Code have a dedicated own installer. Install it via command:
```
  curl -fsSL https://claude.ai/install.sh | bash
  claude --version
```

### Claude Code Agent configuration
- Create an API key (dedicated to the server) via Claude.ai dashboard and organization account
- As __openrig user__ from `$HOME` directory on server:
  - Set an environment variable including the created API key via commands:
  ```
    echo 'export ANTHROPIC_API_KEY="sk-ant-xxxxxx"' >> ~/.bashrc
    chmod 600 ~/.bashrc
    source ~/.bashrc
  ```
  - Test that API key acceptance via command: `claude -p "Respond only by OK"`
  - Check Claude authentication success status via command: `claude auth status`

## Codex installation
- From https://chatgpt.com/settings/security web console, check or enable the "activate connection by device code for Codex" into the Security & Connection (advanced section)
- As __openrig user__ from `$HOME` server directory, launch the Codex login process via command: `codex login --device-auth`
- Check login status via command: `codex login status`

### Sandboxing configuration
#### AppArmor default configuration
- Check that AppArmor is enabled via command: `sudo aa-status`
- Confirm AppArmor module loading by examinng kernel parameters via command `cat /sys/module/apparmor/parameters/enabled` that shall returns 'Y' when AppArmor is active and functionin correctly

By default on Debian 13, the 'kernel.apparmor_restrict_unprivileged_userns' parameter is not enabled.

For activate it (and auto-creation of systctl stat files), create a default `/etc/systctl.d/10-apparmor.conf` file via commands:
```
  echo 'kernel.apparmor_restrict_unprivileged_userns=1' | sudo tee /etc/sysctl.d/10-apparmor.conf
  sudo sysctl -p /etc/sysctl.d/10-apparmor.conf
```

#### Codex configuration for AppArmor
- Create a codex sandbox configuration file which disable unprivileged user restriction via commands:
```
  echo 'kernel.apparmor_restrict_unprivileged_userns=0' | sudo tee /etc/sysctl.d/60-codex-sandbox.conf
  sudo sysctl -p /etc/sysctl.d/60-codex-sandbox.conf
```
- Check the openrig user details instead of an error (confirming that box works and Codex should stop and ask permissions for everything because executed into sandbox) via command: `codex sandbox id`

## Git client installation
- Install Git via command: `sudo apt install git -y`
- Define location of git repositories to clone into an local space identified into storage structure (shown via `sudo lsblk`)

### Git repositories folder
Create a folder dedicated to OpenRig for management of git repositories (e.g; project clones, branches) and add a symbolic link allowing direct access by AI agents and git CLID:
```
  # From openrig user account, create user private storage folder into /mnt/data (/mnt/data/@data/openrig subvolume)
  sudo mkdir /mnt/data/@data/git-repository
  
  # Create symbolic link to git repo space
  ln -s /mnt/data/@data/git-repository git-repo
  
  # Set a $GIT_REPOS environment variable to same location
  echo 'export GIT_REPOS="/mnt/data/@data/git-repository"' >> ~/.bashrc
  source ~/.bashrc
  
  # Assign private storage folder to openrig user
  sudo chown -R openrig:openrig /mnt/data/@data/git-repository
  
  # Change symbolic link ownership to openrig user
  sudo chown openrig:openrig git-repo
  
  # Check that folder and link are under user and group ownership for openrig
  ls -l /mnt/data/@data/git-repository
  ls -l git-repo
```

### Git account
__git config__ tool allow to manage the configuration of git cli through configuration variables which are stored into:
- `/etc/gitconfig` file: values applied to every user on the system and all their repositories
- `~/.gitconfig` or `~/.config/git/config` file: values specific personnally to a user, and that affects for all repositories

Current defined values can be shown via command `git config --list --show-origin`.

- Set openrig git account (user name and email address) used for every Git commit:
  ```
    git config --global user.name "cybnity-fabric"
    git config --global user.email tools@cybnity.tech
    # Avoid entering username and password every time, use permanent storage
    git config --global credential.helper store
  ```
- Set use of SSH keys for git client authentication (e.g; to GitHub private repositories) eliminate the need to enter a username and password for each operation; see [GitHub docs about ssh key preparation](https://docs.github.com/fr/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
  ```
    # save key pair into user home sub-folder (e.g; /home/<useraccount name>/.ssh/<client machine name1>_ed25519)
    ssh-keygen -t ed25519 -C "tools@cybnity.tech"
    
    # Start ssh-agent in background
    eval "$(ssh-agent -s)"
  ```
  - Create or modify `~/.ssh/config` custom openrig config file to load automatically the keys into __ssh-agent__ and to store eventual secret pass phrase:
  ```
    Host github
      Hostname github.com
      User cybnity-fabric
      AddKeysToAgent yes
      IdentitiesOnly yes
      IdentityFile ~/.ssh/<client machine name1>_git_ed25519
  ```
  - Share the generated __public key only__ with the github account, allowing to declare it to the GitHub AI server dedicated account (see [GitHub SSH key_add doc](https://docs.github.com/fr/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account?platform=linux#about-addition-of-ssh-keys-to-your-account))
  - Define a SSH access configuration file general for any server Git client at `/etc/ssh/ssh_config.d/20-git-ssh.conf`:
    ```
      Host github
         Hostname
         User cybnity-fabric
         PasswordAuthentication no
         IdentityFile ~/.ssh/<client machine name1>_git_ed25519
         IdentitiesOnly yes
         
      Host *
         AddKeysToAgent yes
         ServerAliveInterval 60
    ```
  - Check git authentication over SSH key to existing private repository via command: `git ls-remote git@github.com:cybnity/cyfab.git`

## OpenRig setup
- From __openrig user account__ $HOME folder, check tools and sign-ins needs of OpenRig platform via command: `rig setup`
- Rig start wakes up OpenRig's background service (and the kernel, always-on assistant team) via command: `rig start`
- Check that system looks good as ready via command: `rig doctor`

### OpenRig cross-machine pairing
See [Run across machines documentation](https://openrig.dev/guides/multiple-machines) for help.

### Automated OpenRig apps start & stop
- Create an rigs stop script (including rigs snapshot directive per rig) able to be executed before the server shutdown
- Create an OpenRig rigs start script able to be executed at server boot
- Grant each script execute permissions via command: `chmod +x start-openrigs.sh stop-openrigs.sh`
- Start the rigs and request to Operator agent for find solution to configure automatic rigs start at system bookt without required user login

### Herdr remote control
From workstation, connect to remote server's Herdr instance with cybnity-fabric@github account via command: `herdr --remote openrig@[server name]` (e.g; __ai1-cybnity-tech__ machine name visible into the Tailnet).

Since the workstation Herdr screen, open the remote __kernel rig__ via the command: `rig terminal open saved:kernel --provider herdr` (shown the kernel pods)... and other rigs.


See [OpenRig documentation](https://openrig.dev/docs/getting-started) for more details about stack installation and configuration.

#
[Back To Home](CYDEL01.md)
