## Why we need an FTP server

As part of our Android app scouting the FIRST Robotics game Steamworks, we need an FTP server somewhere in the cloud for storing photos of other teams, and syncing them between devices. This is a step-by-step guide documenting how we did it in case we ever need to re-build it, or another team wants to set one up.

## Why we chose Amazon Web Services - Elastic Compute Cloud (AWS EC2)

We considered all our options for getting an FTP server in the cloud - running it on someone's home computer, using the free one that comes with our team's website hosting, the various online FTP services for $5 / year. The trial-by-fire for the FTP server will come during the scouting pick-list meeting at competition when we estimate that 15 - 20 phones and laptops will all need to sync around 500 mb of jpgs all at the same time. We suspect that none of the options listed above would be able to handle the traffic spike, which leads us to hosting our own FTP server on AWS. This option requires an hour or two of setup (ie the steps in this guide) and we estimate it will cost around $30 for the season.

### Setting up your AWS EC2 account:

Creating a new account on AWS is easy; go to https://aws.amazon.com/ec2/ and click `Create an AWS Account` in the upper-right corner. Account creation is straight-forward and takes about 30 minutes.

_**Warning:** AWS is not a consumer service, it's meant for hosting the backends of very large web apps. There are horror stories of people experimenting with the settings (aka "Ooo, what does this do?") and getting a $3,000 bill at the end of the month. AWS can be very cheap if used properly, but you need to be careful. We suggest sticking to instances of size `t2.nano` or `t2.micro` and bumping them up to something larger only for periods where you are expecting more traffic (like competition weekend)._


### Creating a new instance

In the EC2 Console, on the left-hand navigation pane, select `Instances > Instances` and then `Launch Instance`. Walk through the wizard, create an ssh key (instructions needed?), and select Ubuntu as the OS, and either size `t2.nano` or `t2.micro` (both are within the "free tier" for the first 12 months).

### Connecting to your new instance

My laptop runs linux, so I just open a terminal and type:

    ssh -i "~/.ssh/ScoutingFTP.pem" ubuntu@ec2-35-165-119-187.us-west-2.compute.amazonaws.com

For people running Windows, go download the ssh client called PuTTY (http://www.putty.org/) and google how to get as ssh key loaded in.

### Installing the FTP server

After some poking around, I decided to go with `vsftpd` as the FTP server.

I followed this excellent guide for setting up vsftpd server on Ubuntu Linux. Go there and follow the steps (the one difference because of AWS EC2 is that Ubuntu's firewall (ufw) is disabled and you need to use the firewall interface in the EC2 Console (see below). If you want to skip editing `/etc/vsftpd.conf` and learning what all the settings do, you can just paste in our file below (make sure you change the public IP in `pasv_address=<>`).

https://www.digitalocean.com/community/tutorials/how-to-set-up-vsftpd-for-a-user-s-directory-on-ubuntu-16-04

EC2 Firewall changes:
* Custom TCP Rule | TCP | 21 | 0.0.0.0/0 # default port for incoming FTP connections
* Custom TCP Rule | TCP | 20 | 0.0.0.0/0 # default port for outgoing FTP connections
* Custom TCP Rule | TCP | 990 | 0.0.0.0/0 # port that we'll use if we enable FTPS
* Custom TCP Rule | TCP | 40000 - 41000 | 0.0.0.0/0 # port range for passive connections
* Custom ICMP Rule | Echo Request | N/A | 0.0.0.0/0 # so the server will respond to ping requests


Contents of our `/etc/vsftpd.conf`:


wow, this formatting sucks, switch it to 4-space indent?

    # Example config file /etc/vsftpd.conf
    #
    # The default compiled in settings are fairly paranoid. This sample file
    # loosens things up a bit, to make the ftp daemon more usable.
    # Please see vsftpd.conf.5 for all compiled in defaults.
    #
    # READ THIS: This example file is NOT an exhaustive list of vsftpd options.
    # Please read the vsftpd.conf.5 manual page to get a full idea of vsftpd's
    # capabilities.
    #
    #
    # Run standalone?  vsftpd can run either from an inetd or as a standalone
    # daemon started from an initscript.
    listen=YES
    #
    # Run standalone with IPv6?
    # Like the listen parameter, except vsftpd will listen on an IPv6 socket
    # instead of an IPv4 one. This parameter and the listen parameter are mutually
    # exclusive.
    #listen_ipv6=YES
    #
    # Allow anonymous FTP? (Disabled by default)
    anonymous_enable=NO
    #
    # Uncomment this to allow local users to log in.
    local_enable=YES
    #
    # Uncomment this to enable any form of FTP write command.
    write_enable=YES
    #
    # Default umask for local users is 077. You may wish to change this to 022,
    # if your users expect that (022 is used by most other ftpd's)
    #local_umask=022
    #
    # Uncomment this to allow the anonymous FTP user to upload files. This only
    # has an effect if the above global write enable is activated. Also, you will
    # obviously need to create a directory writable by the FTP user.
    #anon_upload_enable=YES
    #
    # Uncomment this if you want the anonymous FTP user to be able to create
    # new directories.
    #anon_mkdir_write_enable=YES
    #
    # Activate directory messages - messages given to remote users when they
    # go into a certain directory.
    dirmessage_enable=YES
    #
    # If enabled, vsftpd will display directory listings with the time
    # in  your  local  time  zone.  The default is to display GMT. The
    # times returned by the MDTM FTP command are also affected by this
    # option.
    use_localtime=YES
    #
    # Activate logging of uploads/downloads.
    #xferlog_enable=YES
    #
    # Make sure PORT transfer connections originate from port 20 (ftp-data).
    connect_from_port_20=YES
    #
    # If you want, you can arrange for uploaded anonymous files to be owned by
    # a different user. Note! Using "root" for uploaded files is not
    # recommended!
    #chown_uploads=YES
    #chown_username=whoever
    #
    # You may override where the log file goes if you like. The default is shown
    # below.
    #xferlog_file=/var/log/vsftpd.log
    #
    # If you want, you can have your log file in standard ftpd xferlog format.
    # Note that the default log file location is /var/log/xferlog in this case.
    #xferlog_std_format=YES
    #
    # You may change the default value for timing out an idle session.
    #idle_session_timeout=600
    #
    # You may change the default value for timing out a data connection.
    #data_connection_timeout=120
    #
    # It is recommended that you define on your system a unique user which the
    # ftp server can use as a totally isolated and unprivileged user.
    #nopriv_user=ftpsecure
    #
    # Enable this and the server will recognise asynchronous ABOR requests. Not
    # recommended for security (the code is non-trivial). Not enabling it,
    # however, may confuse older FTP clients.
    #async_abor_enable=YES
    #
    # By default the server will pretend to allow ASCII mode but in fact ignore
    # the request. Turn on the below options to have the server actually do ASCII
    # mangling on files when in ASCII mode.
    # Beware that on some FTP servers, ASCII support allows a denial of service
    # attack (DoS) via the command "SIZE /big/file" in ASCII mode. vsftpd
    # predicted this attack and has always been safe, reporting the size of the
    # raw file.
    # ASCII mangling is a horrible feature of the protocol.
    #ascii_upload_enable=YES
    #ascii_download_enable=YES
    #
    # You may fully customise the login banner string:
    #ftpd_banner=Welcome to blah FTP service.
    #
    # You may specify a file of disallowed anonymous e-mail addresses. Apparently
    # useful for combatting certain DoS attacks.
    #deny_email_enable=YES
    # (default follows)
    #banned_email_file=/etc/vsftpd.banned_emails
    #
    # You may restrict local users to their home directories.  See the FAQ for
    # the possible risks in this before using chroot_local_user or
    # chroot_list_enable below.
    chroot_local_user=YES
    #
    # You may specify an explicit list of local users to chroot() to their home
    # directory. If chroot_local_user is YES, then this list becomes a list of
    # users to NOT chroot().
    # (Warning! chroot'ing can be very dangerous. If using chroot, make sure that
    # the user does not have write access to the top level directory within the
    # chroot)
    #chroot_local_user=YES
    #chroot_list_enable=YES
    # (default follows)
    #chroot_list_file=/etc/vsftpd.chroot_list
    #
    # You may activate the "-R" option to the builtin ls. This is disabled by
    # default to avoid remote users being able to cause excessive I/O on large
    # sites. However, some broken FTP clients such as "ncftp" and "mirror" assume
    # the presence of the "-R" option, so there is a strong case for enabling it.
    #ls_recurse_enable=YES
    #
    # Customization
    #
    # Some of vsftpd's settings don't fit the filesystem layout by
    # default.
    #
    # This option should be the name of a directory which is empty.  Also, the
    # directory should not be writable by the ftp user. This directory is used
    # as a secure chroot() jail at times vsftpd does not require filesystem
    # access.
    secure_chroot_dir=/var/run/vsftpd/empty
    #
    # This string is the name of the PAM service vsftpd will use.
    pam_service_name=vsftpd
    #
    # This option specifies the location of the RSA certificate to use for SSL
    # encrypted connections.
    rsa_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem
    # This option specifies the location of the RSA key to use for SSL
    # encrypted connections.
    rsa_private_key_file=/etc/ssl/private/ssl-cert-snakeoil.key

    user_sub_token=$USER
    local_root=/home/$USER/ftp

    userlist_enable=YES
    userlist_file=/etc/vsftpd.userlist
    userlist_deny=NO

    # Note: if enabling passive mode, you need to add these ports to the incoming network rules in the firewall / EC2 console.
    #pasv_enable=NO
    pasv_enable=YES
    pasv_min_port=40000
    pasv_max_port=41000
    port_enable=YES

    # Grab the VM's external EC2 static IP address so that vsftpd can tell clients which address to use for passive connections.
    pasv_address=35.165.119.187
    # Apparently there are known bugs with vsftpd with ubuntu linux's seccomp security module, so let's disable it.
    seccomp_sandbox=NO