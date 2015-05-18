1. visudo command is not found in path. <br>
`$ vi ~/.profile` <br>
`export PATH=$PATH:/usr/sbin`
2. Update text editor to vi <br>
`# update-alternatives --config editor`
3. Edit custom sudoers file to keep changes together. <br>
`# visudo -f /etc/sudoers.d/foo`
4. Add something like <br>
`%wheel   ALL=(ALL:ALL) NOPASSWD:ALL`

### References 
***
* https://www.digitalocean.com/community/tutorials/how-to-edit-the-sudoers-file-on-ubuntu-and-centos