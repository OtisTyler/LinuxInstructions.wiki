Create a new user <br>
`# adduser demo`

`Enter new UNIX password:`

Give that user root permissions <br>
`# usermod -a -G sudo demo`

Add ssh keys to new user <br>
`$ mkdir .ssh` <br>
`$ chmod 700 .ssh/` <br>
`# cp .ssh/authorized_keys /home/demo/.ssh/authorized_keys` <br>
`# chown demo:demo authorized_keys` <br>
`$ chmod 600 authorized_keys`

Change root user password from default <br>
`passwd`