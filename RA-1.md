Contingut del RA 1

# RA1 - Implanta arquitectures web analitzant i aplicant criteris de funcionalitat.

## Pràctica 3 - Instal·lar l'entorn pel servidor Web

S'ha de realitzar la instal·lació d'un Ubuntu Server 26.04 amb Docker a dins.

### Passos realitzats

1. <u>Instal·lació de VMWARE + ISO d'Ubuntu Server 26.04 LTS</u>


2. <u>Configuració de la màquina virtual d'Ubuntu Server + instal·lació</u>        

Afegir nom servidor, usuari, contrasenya... + acabar d'instalar la màquina virtual

3. <u>Instal·lació de Docker</u>                  

Per fer-ho més fàcil i no copiar manualment totes les línies necessàries per descàrregar Docker, he fet una connexió SSH amb el powershell del meu PC amb la máquina virtual i copiar/pegar les instruccions ràpidament.

Per comprovar que Docker esta funcionant correctament s'utilitza la comanda _"sudo systemctl status docker"_


## Pràctica 4 - Instal·lar servidor web Nginx

S'ha d'instalar el servidor web Nginx i ser capaç de pujar fitxers a la web

### Passos realitzats

1. <u>Creació de directoris i arxius</u>  

Es prepara l'entorn per utilitzar nginx, al servidor crearem el directori _"mkdir -p /opt/nginx-server"_  

Entrem al directori _"cd /opt/nginx-server"_ i crearem el directori _"mkdir -p html"_  

Dins de la carpeta nginx-server, crearem el arxiu **docker-compose.yml** amb _"sudo nano docker-compose.yml"_ i que ens permetrà executar el contenidor nginx més tard.

<img width="351" height="219" alt="image" src="https://github.com/user-attachments/assets/eb085d31-d694-477c-b071-c458956a5cf4" />  

També, una vegada tinguem els directoris creats, donem permís al directori nou creat amb _"sudo chown -R nomUsuari:nomUsuari /ruta/al/directori/html"_  

Per exemple, _"sudo chown -R amine:amine /opt/nginx-server/html"_  


2. <u>Comandes amb Docker</u>

Per a iniciar el contenidor, amb la comanda _"docker compose up -d"_ tindrem el servidor nginx actiu.   

Podem verificar que s'ha creat correctament amb la comanda _"sudo docker image ls"_ per veure les imatges que tenim descarregades.   


3. <u>Pujada d'arxius mitjançant FileZilla</u>  

Una vegada ho tenim descarregat, ens interessa saber com podem accedir desde el ordinador local al servidor i com pujar/compartir arxius entre ells dos. 

Per esbrinar quina ip té el nostre servidor, utilitzem la comanda _"ip a"_ i l'apuntem. Si volguéssim accedir desde el nostre ordinador, si fiquem la ip al navegador ens surtirà el 403 Forbidden del nginx (es bona senyal 🤣)  

Amb el FileZilla descarregat, volem connectar-nos al servidor mitjançant la IP del servidor + usuari + contrasenya + port 22 (el port 22 és el que utilitza el servei SFTP)  

A partir d'aqui es només seleccionar les carpetes del servidor on volem adjuntar arxius (en aquest cas /opt/nginx-server/html) i seleccionar els arxius de la nostra màquina per passar-li al servidor (en aquest cas, he creat un index.html amb Visual Studio Code bastant simple).  

Per comprovar que funciona, obrim amb un navegador amb la IP del servidor, hauria de sortir una pàgina web diferent a la que hem vist abans si tot ha sortit bé (la que hem pujat amb el FileZilla)

## Pràctica 5 - Instal·lar Portainer

Portainer es una interfaç gràfica web on podem veure i gestionar els nostres contenidors del nostre Linux Server. El procès d'instal·lació ha sigut el següent:

1. <u>Creació directoris + arxiu docker-compose.yml</u>

Primer, crearem el directori portainer a dins de opt ==> mkdir /opt/portainer/

Després ens ficarem a dins d'aquest directori i crearem l'arxiu docker-compose.yml

2. <u>Instal·lació Portainer</u>

Com hi ha un token de per mig llarguísim i fa bastanta mandra copiar i pegar manualment, fem una connexió ssh (nom_usuari@ip_servidor) desde el powershell.

Quan tinguem el arxiu docker-compose.yml omplenat amb les dades necessàries, fem un docker compose up -d

Després, per rebre el token necessàri per poder crear l'usuari admin de Portainer hem de executar la comanda docker logs portainer | grep setup_token

3. <u>Configuració usuari</u>

Una vegada el tenim copiat, entrem desde el navegador de la nostra màquina a https://ip-servidor:9000 

Ens sortirà una pàgina web on ens diu que hem de crear un perfil d'usuari d'administrador on haurem de introduïr una contrasenya i confirmar-la, i després haurem de pegar el token que hem copiat prèviament

Si ens ha sortit tot el procès correctament, haurem de veure la interfaç gràfica de Portainer amb els dos contenidors actuals que tenim fets (el nginx-server + el del portainer)

## Pràctica 6 - Instal·lació de MySQL + phpMyAdmin

Crearem els directoris a dins del opt (mysql + phpmyadmin) 

`sudo mkdir mysql` 


`sudo mkdir phpmyadmin` 

A dins de cada directori crearem els docker-compose.yml de cadascun, tenint en compte que s'han de gestionar les networks per tal de que estiguin connectats els contenidors de nginx amb mysql.

Al docker compose del phpmyadmin s'ha de canviar el nom del PMA-HOST: (nom-contenidor-sql), bàsicament perque tenia un altre nom i quan l'he carregat hem donava error per aquesta diferència.

He optat per utilitzar dues xarxes, una privada i una pública per tal de securitzar els contenidors (s'entén que hi ha la part pública que es la pàgina web que hi poden accedir pero no la xarxa privada com es la base de dades mysql)

A la xarxa privada aniràn els contenidors ==> mysql + phpmyadmin
A la xarxa pública aniràn els contenidors ==> nginx-server + phpmyadmin

phpmyadmin fa de pont entre els dos contenidors per tal de que puguin parlar entre elles 

Una vegada estiguin creades, fem un docker compose up -d

`sudo docker compose up -d`

Si tot ha sortit amb èxit, ens hauria de sortir al http://ip-servidor:8080/ el inici de sessió del phpmyadmin 


## Pràctica 7 - Instal·lar PHP

Aquesta última pràctica consisteix en instalar PHP, i amb tot aquest ecosistema de contenidors, ja tenim el portainer per a gestionar els contenidors, el nginx com a servidor web, el phpmyadmin com a pont entre les xarxes publiques i privades, i com a interfície gràfica per a gestionar bases de dades, el mysql com a motor per a la base de dades del phpmyadmin i el php-fpm on anirà tot el codi backend per a processar tota la lògica de la aplicació.


Crearem el directori php on s'emmagatzemarà tot el codi per fer funcional la aplicació de login. Una vegada creat el directori afegirem els arxius docker-compose.yml, Dockerfile i l'arxiu ocult .env (parar compte si t'equivoques en la configuració d'aquest arxiu, s'ha d'anar al Portainer i modificar el contenidor i amb les opcions que et surten modificar el .env).


Seguidament, crearem la carpeta src on anirà el codi PHP de la aplicació, a dins de src hi haurà la carpeta includes amb el bootstrap.php. Aquesta sería la estructura de la carpeta php. Si hem introduït totes les dades correctament, haurem de anar al phpMyAdmin per afegir un usuari més que tindrà el nostre nom, copiem la contrasenya que té l'usuari per defecte i la afegim al nostre nou registre. Si fins aquí tot ha funcionat correctament, introduïm el nostre nom d'usuari més la contrasenya i ens surtirà el missatge de benvinguda


<img width="505" height="301" alt="image" src="https://github.com/user-attachments/assets/c94917e3-c16a-4e6b-8cce-c8b0a028699b" />













