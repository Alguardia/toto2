Commande pour verif : 



show ip



show run



show ip int br



show ip ospf neighbor



show ip route





Commande :



PC 1 : 



192.168.10.1

192.168.10.254



PC 2 : 



192.168.20.1

192.168.20.254



PC 3 : 



192.168.30.1

192.168.30.254





Switch 1 :



en

conf t

vlan 10

name Paris

exit



interface fa0/1

switchport mode access

switchport access vlan 10

no shut

exit



interface fa0/2

switchport mode trunk

switchport trunk allowed vlan 10

no shut

exit







Switch 2 :



en

conf t

vlan 20

name Lyon

exit



interface fa0/1

switchport mode access

switchport access vlan 20

no shut

exit



interface fa0/2

switchport mode trunk

switchport trunk allowed vlan 20

no shut

exit





Switch 3 :



en

conf t

vlan 30

name Bordeaux

exit



interface fa0/1

switchport mode access

switchport access vlan 30

no shut

exit



interface fa0/2

switchport mode trunk

switchport trunk allowed vlan 30

no shut

exit





Routeur 1 :



en

conf t

interface gig0/0

no shut

exit



interface Gig0/0.10

encapsulation dot1q 10

ip address 192.168.10.254 255.255.255.0

no shut

exit







Routeur 2 :



en

conf t

interface gig0/0

no shut

exit



interface Gig0/0.20

encapsulation dot1q 20

ip address 192.168.20.254 255.255.255.0

no shut

exit







Routeur 3 :



en

conf t



interface gig0/0

no shut

exit



interface Gig0/0.30

encapsulation dot1q 30

ip address 192.168.30.254 255.255.255.0

no shut

exit







OSPF : 





Lien			Réseau /30	IP côté 1		IP côté 2

Paris ↔ Bordeaux	10.0.1.0/30	Paris = 10.0.1.1	Bordeaux = 10.0.1.2

Paris ↔ Lyon		10.0.2.0/30	Paris = 10.0.2.1	Lyon = 10.0.2.2

Bordeaux ↔ Lyon		10.0.3.0/30	Bordeaux = 10.0.3.1	Lyon = 10.0.3.2









Routeur 1 :





enable

configure terminal



interface gig0/1

description Vers LYON

ip address 10.0.2.1 255.255.255.252

no shutdown

interface gig0/2

description Vers BORDEAUX

ip address 10.0.1.1 255.255.255.252

no shutdown

end







Routeur 2 :





enable

configure terminal



interface gig0/1

description Vers Paris

ip address 10.0.2.2 255.255.255.252

no shutdown

interface gig0/2

description Vers BORDEAUX

ip address 10.0.3.2 255.255.255.252

no shutdown

end





Routeur 3 :





enable

configure terminal



interface gig0/1

description Vers Paris

ip address 10.0.1.2 255.255.255.252

no shutdown

interface gig0/2

description Vers BORDEAUX

ip address 10.0.3.1 255.255.255.252

no shutdown

end







OSPF : 



Routeur 1 : 



configure terminal 

router ospf 1

router-id 1.1.1.1

network 10.0.1.0 0.0.0.3 area 0

network 10.0.2.0 0.0.0.3 area 0

network 192.168.10.0 0.0.0.255 area 0

end







Routeur 1 : 



configure terminal 

router ospf 2

router-id 2.2.2.2

network 10.0.2.0 0.0.0.3 area 0

network 10.0.3.0 0.0.0.3 area 0

network 192.168.20.0 0.0.0.255 area 0

end







configure terminal 

router ospf 3

router-id 3.3.3.3

network 10.0.1.0 0.0.0.3 area 0

network 10.0.3.0 0.0.0.3 area 0

network 192.168.30.0 0.0.0.255 area 0

end











