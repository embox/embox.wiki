# NFS

### Install the NFS server components

In this tutorial we will install server on Ubuntu 16.04:

         sudo apt-get install nfs-kernel-server

### Configuring the NFS Exports on the Host Server

1. We can share any folder, but for example, we will create a new one and grand all permissions:

         mkdir /var/nfs_test
         chmod 0777 /var/nfs_test
 
         
2. Open the NFS config file:

         sudo nano /etc/exports
         
3. The file has comments showing the general structure of each configuration line. The syntax is :

         directory_to_share    client(share_option1,...,share_optionN)
         
   We’ll need to create a line for each of the directories that we plan to share, our line:  

         /var/nfs_test *(rw,fsid=1,subtree_check,anonuid=99,anongid=99,insecure)
         
    * rw: This option gives the client computer both read and write access to the volume.
    * fsid=num|root|uuid: UUID is commonly used for fsid. However, Linux kernels below 2.6.20 do not understand UUID, so it is necessary
                           to set this parameter.
    * subtree_check: This option of subtree checking, which is a process where the host must check whether the file is actually still 
                       available in the exported tree for every request.
    * anonuid=num and anongid=num: set uid and gid for anonymous user.
    * insecure: by default, ports up to 1024 are used, this option disables the restriction
    
4. Update the NFS export table:

         sudo exportfs -a
         
### connecting to the NFS server from embox

1. For the quick overview you can use one of qemu templates that exist for most architectures, that is, x86/qemu for x86:

         make confload-x86/qemu
         make
         sudo ./scripts/qemu/auto_qemu

2. We can share any folder, but for example we will create a new one:

         mkdir -v test/
         
3. To connect to the server you only need to use the mount command, syntax is:

         mount -t "file_system" "server_address":"folder on the NFS server" "folder on the client"
         
   Example for our tutorial:
   
         mount -t nfs 10.0.2.10:/var/nfs_test test/
         
4. To disable need to use umount:

         umount test/
         
