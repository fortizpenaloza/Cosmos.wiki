### **Cómo ver las IPs de los dispositivos conectados en mi LAN**

1) sudo apt-get install arp-scan (no viene por defecto en Ubuntu)

2) Si usamos **Wi-Fi**:         sudo arp-scan -l --interface=wlan0
   
Si usamos **Ethernet**:      sudo arp-scan -l --interface=eth0

_Alternativas_

arp-scan --localnet

Usando nmap ->   nmap -sP 192.168.0.1/24

http://askubuntu.com/questions/82480/how-to-see-all-computers-connected-to-a-network

***

