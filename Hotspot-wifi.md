## 1. Configure Hostapd
To create an access point we need hostapd :  
`sudo apt-get install hostapd`  

![](https://github.com/msim0n/Pi-HoneyHotspot/blob/master/img/1%20-%20Hotspot%20wifi/1%20-%20Config%20Hostapd/hostapd_install.JPG)

Create file of configuration for hostapd :  
`sudo nano /etc/hostapd/hostapd.conf`  

We define the settings for our access point here :
```
interface=wlan0
driver=nl80211
ssid=FreeWifi
channel=1
```  

![](https://github.com/msim0n/Pi-HoneyHotspot/blob/master/img/1%20-%20Hotspot%20wifi/1%20-%20Config%20Hostapd/hostapd_conf.JPG)

Now we'll modify the configuration file location to tell hostapd where is the new file :  
`sudo nano /etc/init.d/hostapd`  
For the line with “DAMEON_CONF=”, add the path of your file :  
`DAMEON_CONF=/etc/hostapd/hostapd.conf`  

![](https://github.com/msim0n/Pi-HoneyHotspot/blob/master/img/1%20-%20Hotspot%20wifi/1%20-%20Config%20Hostapd/hostapd_deamon_conf.JPG)

## 2. Configure DNSMasq
Now we install DNSMasq for our accesspoint :  
`sudo apt-get install dnsmasq`  

![](https://github.com/msim0n/Pi-HoneyHotspot/blob/master/img/1%20-%20Hotspot%20wifi/2%20-%20Config%20DNSMasq/DNSMasq_install.JPG)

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

![](https://github.com/msim0n/Pi-HoneyHotspot/blob/master/img/1%20-%20Hotspot%20wifi/2%20-%20Config%20DNSMasq/DNSMasq_config.JPG)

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

![](https://github.com/msim0n/Pi-HoneyHotspot/blob/master/img/1%20-%20Hotspot%20wifi/3%20-%20edit%20interfaces/interfaces_config.JPG)

## 4. Install a web server
We ll use apache2 :  
`sudo apt-get install apache2`  

![](https://github.com/msim0n/Pi-HoneyHotspot/blob/master/img/1%20-%20Hotspot%20wifi/4%20-%20install%20web%20server/apache2_install.JPG)

then test with a simple file in www :  
`sudo nano /var/www/html/nano index.html`  

![](https://github.com/msim0n/Pi-HoneyHotspot/blob/master/img/1%20-%20Hotspot%20wifi/4%20-%20install%20web%20server/apache2_pagetest.JPG)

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

![](https://github.com/msim0n/Pi-HoneyHotspot/blob/master/img/1%20-%20Hotspot%20wifi/5%20-%20rules/rules_iptables.JPG)

## 6. set up services
we want to start all these services on startup  
```
sudo update-rc.d apache2 defaults
sudo update-rc.d hostapd defaults
sudo update-rc.d dnsmasq defaults
```

![](https://github.com/msim0n/Pi-HoneyHotspot/blob/master/img/1%20-%20Hotspot%20wifi/6%20-%20set%20up%20services/set_up_services.JPG)

We can verify with a reboot :  
`sudo reboot`

## 7. Testing
Now we can test with a pc or a smartphone if the wifi is ok.  

![](https://github.com/msim0n/Pi-HoneyHotspot/blob/master/img/1%20-%20Hotspot%20wifi/7%20-%20test/test_access_point.PNG)

## NB:
If the wifi doasn't appear, verify if the interface wlan0 is up, if not :  
`sudo ifconfig wlan0 up`  
if this doasn't work, try :  
`sudo rfkill list`  
To check if the Wireless is blocked, so unblock it :  

![](https://github.com/msim0n/Pi-HoneyHotspot/blob/master/img/1%20-%20Hotspot%20wifi/NB/ifup_wifi.JPG)

Then try again to up the interface :  
`sudo ifconfig wlan0 up`  