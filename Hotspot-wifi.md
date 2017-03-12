## 1. Configure Hostapd
To create an access point we need hostapd :  
`sudo apt-get install hostapd`  

Create file of configuration for hostapd :  
`sudo nano /etc/hostapd/hostapd.conf`  

We define the settings for our access point here :
```
interface=wlan0
driver=nl80211
ssid=FreeWifi
channel=1
```  



Now we'll modify the configuration file location to tell hostapd where is the new file :  
`sudo nano /etc/init.d/hostapd`  
For the line with “DAMEON_CONF=”, add the path of your file :  
`DAMEON_CONF=/etc/hostapd/hostapd.conf`

## 2. Configure DNSMasq
Now we install DNSMasq for our accesspoint :  
`sudo apt-get install dnsmasq`  

Edit the configuration file dnqmasq.conf :  
`sudo nano /etc/dnsmasq.conf`  
we add these lines at the end of the file :
```
log-facility=/var/log/dnsmasq.log
address=/#/10.0.0.1
interface=wlan0
dhcp-range=10.0.0.10,10.0.0.250,12h
no-resolv
log-queries
```  

## 3. Edit network interface
we need to edit our network interfaces file.  
`sudo nano /etc/network/interfaces`  

delete everything in the file and add this :  
```
iface wlan0 inet static
address 10.0.0.1
netmask 255.255.255.0
broadcast 255.0.0.0
pre-up iptables-restore < /etc/iptables.rules
```

## 4. Install a web server
We ll use apache2 :  
`sudo apt-get install apache2`  

then test with a simple file in www :  
`sudo nano /var/www/html/nano index.html`  

## 5. rules iptables
We want to lock down our pi  
```
sudo iptables -F
sudo iptables -i wlan0 -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -i wlan0 -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -i wlan0 -A INPUT -p udp --dport 53 -j ACCEPT
sudo iptables -i wlan0 -A INPUT -p udp --dport 67:68 -j ACCEPT
sudo iptables -i wlan0 -A INPUT -j DROP

sudo sh -c "iptables-save > /etc/iptables.rules"
```

## 6. set up services
we want to start all these services on startup  
```
sudo update-rc.d apache2 defaults
sudo update-rc.d hostapd defaults
sudo update-rc.d dnsmasq defaults
```

We can verify with a reboot :  
`sudo reboot`

## 7. Testing
Now we can test with a pc or a smartphone if the wifi is ok.  


## NB:
If the wifi doasn't appear, verify if the interface wlan0 is up, if not :  
`sudo ifconfig wlan0 up`  
if this doasn't work, try :  
`sudo rfkill list`  
To check if the Wireless is blocked, so unblock it :  
image
Then try again to up the interface :  
`sudo ifconfig wlan0 up`  