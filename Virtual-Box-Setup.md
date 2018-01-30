# Deployment/Production Environment Setup

## Prerequisites:
1. Oracle VirtualBox
2. An image of CentOS 7 as a .iso file
3. Git Bash
4. A working internet connection


## VirtualBox 

### Creating the VM
1. Create a new VM with 2GB Ram and 20GB storage
2. Choose the Linux (64-bit) option as the Operating System option for your Virtual VM. (Note that this option is just a description that will help VirtualBox. But it won't set a particular OS)
3. Use the .iso file as the image for the real OS of your VM (See doc online)
4. Start your VM and the installation of CentOS 7 should begin
5. During the installation, you should be prompt to give the root user password. Make sure to note down this password. You will use for connecting via ssh.
6. Once the installation is done, you should have access to the command line. Simply run this command:
**dhclient**
This will enable the VM to have access to internet and to your machine, so that you can download package and SSH into your VM.
**Note, if your turn off your VM, you will to have to run **dhclient** again.
If that does not work either, you have to shutdown the VM and the host computer, then run dhclient when botting the VM back up.

7. Run this command that will allow NGINX to serve static and media files later on:
**setenforce Permissive**

### Networking set up
1. Inside Virtual Box, Go to File->Preferences->Network
2. Add a new NAT Network and configure it as shown below
![PF](https://user-images.githubusercontent.com/11409681/35549603-53f89aa8-0554-11e8-8002-18dbad7b5ace.JPG)
3. Go back to the home view of VirtualBox, Right click on your VM, Select Settings, and click on Network.
4. Select the NAT Network you just created as shown below
![Nat2VM](https://user-images.githubusercontent.com/11409681/35549776-36cd1dfe-0555-11e8-8a8a-cb8048509b4b.JPG)

### Connecting via SSH
1. Make sure your VM is up and that dhclient was run.
2. Open Git Bash
3. Connect to your VM via SSH with the following command specifying the port:
**ssh root@127.0.0.1 -p 2022**
4. You should prompt to enter a password: DO IT!
5. You should now be inside your VM




