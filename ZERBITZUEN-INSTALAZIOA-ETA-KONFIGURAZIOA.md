# 1. ZERBITZUAK
## 1.1 SSH Konfigurazioa

Makina birtualaren barruan, behin instalatuta eta abiarazita, terminalera joango gara eta konfiguratuko den lehenengo gauza SSH zerbitzua izango da. Horretarako, makinan instalatuko dugu `sudo apt install openssh-server` komandoarekin, eta behin instalatuta SSHren konfigurazio-fitxategira joango gara: `sudo nano /etc/ssh/sshd_config.`

Honako ezarpen hauek konfiguratu ditugu:

* Bezerotik SSH konexioa egitean, ezin da pasahitza erabili; Gako Publikoa/Pribatua erabili beharko da (autentifikazio asimetrikoa):

`PubkeyAuthentication yes`

`PasswordAuthentication no`

* `Root` erabiltzailea ezingo da SSH bidez sartu:
 
`PermitRootLogin no`

* Gehienez 2 saio egongo dira aldi berean konektatuta: 

`MaxSessions 2`

* 5 minutu baino gehiagoko inaktibitatea badago (300 segundo), erabiltzailea zerbitzaritik deskonektatuko da: 

`ClientAliveInterval 300`

`ClientAliveCountMax 1`

* SSH bidez sartu ezin diren erabiltzaileak:

`DenyUsers frontuser`

## 2.1 SSH Gakoen Konfigurazioa
### Gakoa sortu:
Bezero-ordenagailuan, honako komando hau sartzen da:
`sudo ssh-keygen -t ed25519 -C "gako t3"`

### Gakoa pasatu
Eta gako publikoa bezero-ordenagailutik SSH zerbitzarira bidaltzen da: `ssh-copy-id talde3@192.168.207.33`
* Garrantzitsua -> Beharrezkoa da `PasswordAuthentication yes` egotea; bestela, arazoak emango ditu gakoa pasatzeko eta saioa hasteko orduan.

### Saioa hasi 
Behin gakoa pasatuta, honako komando honekin konektatzen gara:

`ssh talde3@192.168.207.33`

## 1.3 FTP Konfigurazioa (vsftpd)
Zerbitzu hori instalatzeko honako komando hau erabiltzen da: 

`sudo apt install vsftpd.`

Orain, bere konfigurazio-fitxategi nagusian sartzeko honako bide hau erabiliko dugu: 

`sudo nano /etc/vsftpd.conf`. 

Honako konfigurazio hau egingo dugu:
* Portuaren entzuketa beti gaituko da (`listen=YES`), lehenetsita ezezkoan dator. GARRANTZITSUA da `listen_ipv6=NO` jartzea IPv6 bidez ez entzuteko eta gatazkak saihesteko: 

* Erabiltzaile anonimoak egotea nahi dugunez, aukera hau gaituko dugu:

`anonymous_enable=YES`

* Erabiltzaileek fitxategiak editatu/idatzi ahal izatea gaitzen da: 

`write_enable=YES`

* Erabiltzaile lokalak gaitzen dira eta beren chroot direktorioan idatzi ahal izatea gaitzen da:

`local_enable=YES`

`allow_writeable_chroot=YES`

* Erabiltzaile anonimoen baimenak eta direktorio erroa konfiguratzen dira: fitxategiak igotzea (`anon_upload_enable=YES`) eta direktorio berriak sortzea (`anon_mkdir_write_enable=YES`) baimentzen da, pasahitzik eskatu gabe (`no_anon_password=YES`), `/srv/ftp` erro-direktorioa ezarriz (`anon_root=/svr/ftp`), baina bestelako idazketa/ezabaketa baimenak ukatuz (`anon_other_write_enable=NO`): 


* SSL/TLS zifraketa gaitzen da konexio seguruak bermatzeko: `RSA` ziurtagiriaren eta gako pribatuaren bideak zehazten dira, konexio anonimo zein lokaletarako SSL behartzen da, eta `TLSv1` gaitzen da (`SSLv2` eta `SSLv3` desgaituz): 

`rsa_cert_file=/etc/ssl/certs/vsftpd.crt`

`rsa_private_key_file=/etc/ssl/private/vsftpd.key`

`ssl_enable=YES`

`allow_anon_ssl=YES`

`force_anon_logins_ssl=YES`

`force_anon_data_ssl=YES`

`ssl_tlsv1=YES`

`ssl_sslv2=NO`

`ssl_sslv3=NO`

`require_ssl_reuse=NO`

`ssl_ciphers=HIGH`

* Konexioaren denbora-mugak (_timeout_) ezartzen dira: 300 segundo saio inaktiboetarako (`idle_session_timeout=300`), 120 segundo datu-konexioetarako (`data_connection_timeout=120`), eta 60 segundo konexioa onartzeko zein ezartzeko (`accept_timeout=60`, `connect_timeout=60`):

* ezero-kopuruaren eta banda-zabaleraren mugak ezartzen dira: gehienez 50 bezero aldi berean (`max_clients=50`), gehienez 5 konexio IP bakoitzeko (`max_per_ip=5`), erabiltzaile anonimoentzako gehieneko abiadura 100 KB/s-ra mugatuta (`anon_max_rate=102400`), eta erabiltzaile lokalentzat mugarik gabe (`local_max_rate=0`): 

* Erabiltzaileen sarbidea ukatzeko zerrenda (`userlist`) gaitzen da, zerrendan dauden erabiltzaileei FTP sarbidea ukatzeko (`userlist_enable=YES` eta `userlist_deny=YES`): 

### Direktorioak eta baimenak sortzea
FTP zerbitzarirako `/srv/ftp/public` direktorioa sortzen dugu eta dagozkion jabeak eta baimenak esleitzen dizkiogu (`root:root` erro-direktorioarentzat eta `ftp:ftp` karpeta publikoarentzat, `755` baimenekin):


### Sinatutako ziurtagiria
SSL konexioetarako 365 eguneko ziurtagiri autofirmatua sortzen dugu:

`openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/vsftpd.key -out /etc/ssl/certs/vsftpd.crt`

## 1.4 Apache Konfigurazioa
Zerbitzua instalatzeko sudo `apt install apache2` komandoa erabili da. 

`/var/www` barruan sartzen gara eta eduki nahi ditugun web-orriak jartzen ditugu (_backend_, _frontend_, _html_).

Eta bi orriak konfiguratu ahal izateko eta HTTPS bidez entzun dezaten, `/etc/apache2/sites-available` bidera joango gara eta beren konfigurazio-fitxategiak eta dagozkien VirtualHost-ak sortuko ditugu:

`backend.conf`

`frontend.conf`

### backend.conf:
HTTP-tik HTTPS-ra birbideratua (**server.talde3.edu**), SSL ziurtagiriekin (**talde3.crt** / **talde3.key**) eta IP bidez mugatuta (`Require ip 192.168.207.0/24`). 

### frontend.conf
HTTP-tik HTTPS-ra birbideratua (_talde3.edu_ / _www.talde3.edu_), eremu publikoa (`/var/www/frontend` -> `Require all granted)` eta eremu babestua (`/var/www/frontend/admin` -> `AuthType Basic`, `AuthExternal pwauth`, `Require user administratzailea`). 

## 1.5 Linux barruan erabiltzaileak sortzea
**frontuser** eta **backuser** erabiltzaileak sortzen dira: 

Dagokion VirtualHost-aren baimenak esleitzen zaizkio:

FTPko ukatutako erabiltzaileen zerrendan (`/etc/vsftpd.user_list`) FTP erabiltzea nahi ez dugun erabiltzailea jartzen dugu, **backuser** gure kasuan

# 2. ZERBITZUEN EGIAZTAPENA
## 2.1 SSH

## 2.2 FTP

## 2.3 Apache2