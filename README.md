#### Codi de l'script Biel_Estruch.sh.

![alt text](/IMG/image-1.png)

#### Executat com a usuari normal: surt l'error i el codi 1.

![alt text](/IMG/image-3.png)

#### Executat com a root: surt l'usuari i el directori, i el codi 0.

![alt text](/IMG/image-2.png)

#### Codi de l'script Biel_Estruch_1.2.sh.

![alt text](/IMG/image-4.png)

#### Sense indicar directori: surt l'error i el codi 1.

![alt text](/IMG/image-5.png)

#### Directori que no existeix: surt l'error i el codi 2.

![alt text](/IMG/image-6.png)

Directori correcte: mostra l'espai ocupat i el codi 0.

![alt text](/IMG/image-7.png)

#### Codi de l'script Biel_Estruch_2.1.sh.

![alt text](/IMG/image-8.png)

#### Sense ser root: surt l'error i el codi 1.

![alt text](/IMG/image-9.png)

#### Falta un argument: mostra com s'utilitza i el codi 2.

![alt text](/IMG/image-11.png)

#### L'usuari prova1 es crea correctament, codi 0.

![alt text](/IMG/image-10.png)

#### Comprovació que l'usuari prova1 existeix i té la seva carpeta a /home.

![alt text](/IMG/image-12.png)

#### Fitxer d'entrada amb el format usuari:contrasenya.

![alt text](/IMG/image-13.png)

#### Codi de l'script amb la funció processar_usuari i el bucle while read.

![alt text](/IMG/image-14.png)

#### Si el fitxer no existeix, surt un error

![alt text](/IMG/image-15.png)

Crea alumne1 i alumne2, detecta que prova1 ja existeix i mostra el resum de 3 línies.

![alt text](/IMG/image-16.png)

Comprovació que els usuaris nous apareixen a /etc/passwd.

![alt text](/IMG/image-17.png)

#### He creat l'script per fer còpies de seguretat. El nom de l'arxiu es genera amb la comanda date, així cada còpia porta la data i l'hora.

![alt text](/IMG/image-18.png)

#### He executat l'script sense arguments. Em diu com s'ha d'utilitzar i retorna el codi 1.

![alt text](/IMG/image-19.png)

#### He posat un directori origen que no existeix. L'script ho detecta i retorna el codi 2.

![alt text](/IMG/image-20.png)

#### He fet la còpia de /etc. Com que la carpeta /var/backups/biel no existia, l'script l'ha creada amb mkdir -p i després ha fet la còpia comprimida.

![alt text](/IMG/image-21.png)

#### Comprovo que dins la carpeta hi ha l'arxiu backup amb la data i l'hora d'avui.

![alt text](/IMG/image-22.png)

#### He creat l'script de manteniment. Tot el que fa ho afegeix al fitxer de log amb >>, i cada línia comença amb la data i l'hora. Al final hi he posat com a comentari la línia del crontab.

![alt text](/IMG/image-23.png)

#### He executat l'script amb sudo i després he mirat el log. S'hi veu que ha netejat /tmp i el percentatge d'ús del disc, tot amb data i hora.

![alt text](/IMG/image-24.png)

#### Amb df -h / comprovo que el percentatge d'ús del disc coincideix amb el que ha escrit l'script al log.

![alt text](/IMG/image-25.png)

#### Per provar l'alerta he baixat el límit a l'1% temporalment. Ara al log apareix la línia [ALERTA] amb el percentatge d'ús.

![alt text](/IMG/image-26.png)

#### He afegit la tasca al crontab de root perquè l'script s'executi sol cada diumenge a les 02:00. Els números volen dir: minut 0, hora 2, qualsevol dia del mes, qualsevol mes, i el 0 del final és diumenge.

![alt text](/IMG/image-27.png)