#### Make sure that you have git install on your server:
`sudo apt install git`

#### Install Visual Studio Code Insiders

#### Install VSC Extension: 'Remote Development' from MS

#### Generate SSH key-pairs:
`ssh-keygen -t rsa -b 4096 -f %USERPROFILE%/.ssh/rpi_rsa`

#### Copy the public key to the server
`scp %USERPROFILE%/.ssh/rpi_rsa pi@ip_addr:~/key.pub`

#### Copy the public key in the .ssh folder
`cat ~/key.pub >> ~/.ssh/authorized_keys`

#### Change auth key to RO for safety reasons
`chmod 600 ~/.ssh/authorized_keys`

#### Remove the key
`rm ~/key.pub`

#### Now we should be able to looking to the server using generated key
`ssh -i %USERPROFILE%/.ssh/rpi_rsa pi@raspberrypi`

#### Open Pallete in VSC -> Remote-SSH -> \.ssh\config

#### Change host_name, user and place of the IdentityFile

#### Open Pallete in VSC -> Remote-SSH: Connect to Host...


