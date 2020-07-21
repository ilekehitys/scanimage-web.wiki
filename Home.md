Welcome to the scanimage-web wiki!  

Here are some guidelines how to use the scanimage web frontend program. The basic idea of the piece of code is to turn an USB scanner to web based scanner using a raspberry pi or similar networked device.  

```
web browser ---- raspberry pi ---- usb scanner
```
First install sane to raspberry pi. It is available by apt package management.  

```
apt-get install sane sane-utils
``` 
Test that scanner works:   
```
scanimage -L
scanimage --format=png --output-file test.png --progress
```
When done, next step is to compile the program and copy the resulting binary to raspberry pi. You need go language environment for that. Download the saneserv.go file and do the following:   
```
env GOARCH=arm GOOS=linux go build saneserv.go && scp saneserv pi
```
The program is tested with raspberry pi version one. Environment variables may vary depending on the computer hardware and software. In any case, the OS must be a Linux variant.  

Log in to pi and start program:  

```
./saneserv
Starting listening saneserv at port 8080
```
Point your browser to http://pi:8080 and test if scanning works. If it does, you can put the program to systemd control by editing a saneserv.service file (or something similar):   

```
vi /etc/systemd/system/saneserv.service
[Unit]
Description=Custom SANE web frontend
After=network.target

[Service]
ExecStart=/home/pi/saneserv
WorkingDirectory=/home/pi
StandardOutput=inherit
StandardError=inherit
Restart=always
User=pi

[Install]
WantedBy=multi-user.target
```
Install service:  
```
systemctl start saneserv
systemctl enable saneserv
```
