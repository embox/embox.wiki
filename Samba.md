# Samba

### Install the Samba server components

In this tutorial we will install server on Ubuntu 16.04:

         sudo apt-get install samba

### Configuring the Samba config on the Host Server

1. We can share any folder, but for example we will create a new one:

         mkdir /var/cifs_test
         
2. Open the samba config file:

         sudo nano /etc/samba/smb.conf
         
3. For the quick overview you can use our config file(https://github.com/embox/emdocker-test/blob/master/smb.conf)  
   just copy it into your config, there are comments written to each parameter, but I will explain a couple of 
   important points:

         [global] section : server settings
         
         server string = %h server (Samba, Ubuntu) : name of your server, %h is the Internet hostname that Samba is running on
         
         log file = /var/log/samba/log.%m : the path to the log file where the server logs will be written, %m the NetBIOS name 
         of the client machine
         
         log level = 5 : log level, the higher the more information will be in the log file
         
         delete syslog = 0 parameter, this is an old parameter that remained from past versions of Samba, is not used now
         
         ["share name"] section : here we create share and describe its parameters
         
         [Public] : name of the share
         
         comment = Public Stuff : this is a text box that appears next to the share when the client makes requests to the server
        
         path = /var/cifs_test/ : path to the share on the server
         
         read only = no : the client can make changes on the server(default read only yes) 
         
         browseable = yes : this setting determines whether the share will appear in the list of available shares in the network 
                  environment and in the view list.
         
         available = yes : this option allows you to "turn off" the service, if available = no, all attempts to connect to the 
                  service will fail
         
         guest ok = yes : if this option is set to yes on the share, no password is required to connect to the share
         
    
4. Check smb.conf, Samba contains the testparm command for this:

         testparm -s
         
5. Restart Samba server:
         
         sudo systemctl restart smbd.service nmbd.service
         
### connecting to the Samba server from embox

1. For the quick overview we will use qemu test/fs template that exist for most architectures, that is, x86/test/fs for x86:

         make confload-x86/test/fs
         make
         sudo ./scripts/qemu/auto_qemu

2. We can share any folder, but for example we will we will use an existing one(mnt/fs_test:
         
3. To connect to the server you only need to use the mount command, syntax is: 

         mount -t "file_system" "server_address":"name of the share on the Samba server" "folder on the client"
         
   Example for our tutorial:
   
         mount -t cifs 10.0.2.10:/Public mnt/fs_test
         
4. To disable need to use umount:

         umount test/
         
