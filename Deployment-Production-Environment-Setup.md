Deployment/Production Environment Setup

Prerequisites:
1. Oracle VirtualBox
2. An image of CentOS 7 as a .iso file
3. Git Bash
4. A working internet connection


VirtualBox 

Creating the VM
1. Create a new VM with 2GB Ram and 20GB storage
2. Choose the Linux (64-bit) option as the Operating System option for your Virtual VM. (Note that this option is just a description that will help VirtualBox. But it won't set a particular OS)
3. Use the .iso file as the image for the real OS of your VM (See doc online)

Networking set up
1. Inside Virtual Box, Go to File->Preferences->Network
2. Add a new NAT Network and configure it as shown below
![PF](https://user-images.githubusercontent.com/11409681/35549603-53f89aa8-0554-11e8-8002-18dbad7b5ace.JPG)
3. Go back to the home view of VirtualBox, Right click on your VM, Select Settings, and click on Network.
4. Select the NAT Network you just created as shown below
5. ![Nat2VM](https://user-images.githubusercontent.com/11409681/35549776-36cd1dfe-0555-11e8-8a8a-cb8048509b4b.JPG)

