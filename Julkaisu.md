# Sivuston julkaisu luokan verkkoon

Kun sivusto on valmis esiteltäväksi, sen voi julkaista näkymään luokan verkossa. VMWare-virtuaalikoneen verkkokortti määritellään `Bridged`-tilaan. Luokassa A251 koneille ei voi antaa suoraan kiinteitä IP-osoitteita luokan osoitesarjasta, vaan koneiden on käytettävä laboratorioverkon DHCP-palvelinta. Se jakaa osoitteita `192.168.251.200` eteenpäin. Tällöin on muistettava, että osoitteet voivat muuttua, kun päivä vaihtuu.

<img alt="image" src="https://github.com/user-attachments/assets/430ecaef-05a8-4829-9175-edc6c9b720ec" />

_Debian-työaseman verkkoasetukset, joissa osoitteet tulevat DHCP-palvelimelta_

Virtuaalikoneen asetuksissa vaihdetaan `NAT`-tila ´Bridged`-tilaan.

<img width="757" height="734" alt="image" src="https://github.com/user-attachments/assets/113c8bcd-6b56-449a-a9ca-6686e90d8dc4" />

_Virtuaalikoneen laitteistoasetukset_
 

