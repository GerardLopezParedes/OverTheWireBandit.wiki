# Implantació de sistemes operatius

Created: September 17, 2024 6:04 PM
Tags: 2n quatri

Contrasenya encriptació S.O. : 12345678

Contra nou ubuntu: 

![image.png](image.png)

Constasenya usuari ubuntu

![image.png](image%201.png)

Contrasenya Ubuntu dins de Windows

![image.png](image%202.png)

[Estudiar per l’exàmen](https://app.notion.com/p/Estudiar-per-l-ex-men-170133f1141980c59b15db3b6e636bf7?pvs=21)

## Comandos utils

[Change directory] cd /el/lloc/que/sigui

- ls             [list contents]
    
    Et llista els continguts de la carpeta en la que et trobes, es pot filtrar ficant coses davant
    
- cat “…”   [obrir fitxer]
    
    Obre el fitxer “…” que està en la mateixa carpeta en la qual estic jo, o en una de les subcarpetes afegint el seu directori absolut o relatiu
    
    - Per a obrir un fitxer que començi amb “-” es fa servir el seu directori o el “comodí”    ./
    - Per tancar el fitxer (el seu “modo lectura/edición”) faig ctrl + d
- grep       [busca patrons en fitxers]
    
    busca patrons en fitxers
    
    ![image.png](image%203.png)
    
- find         [troba string en un directori]
    
    Troba una string dins d’un directori especificat segons els seus paràmetres
    
    find / —→ el / serveix com a “troba qualsevol cosa” que compleixi els següents paràmetres.
    
- sort         [ordena el fitxer, és crucial per a combinar amb uniq i altres]
    
    Ordena de manera “alfabètica” (tenint en compte tots els caràcters del UTF-8 o el que sigui).
    
    A l’acabar, te l’imprimeix per pantalla.
    
    sort “fitxer.txt”
    
    És crucial per a diferents comandos que tot i suposadament dir una altra cosa, comparan amb les línies següents. P.E. “uniq” conta per a cuantes línies es repeteix una string, només si aquestes venen després. Exemple:
    
    cotxe
    
    cotxe
    
    moto
    
    =2 cops
    
    cotxe
    
    moto
    
    cotxe
    
    =1 cop (saltaria a partir de llegir “moto” i veure que no fica “cotxe”)
    
- uniq        [Elimina línies repetides i guarda els cops que s’han repetit]
    
    Troba les línies repedites que estan adjuntes, és a dir, si una string es repeteix en la següent linea, borra la segona quedant-se només la primera (afegint -c et dona les vegades):
    
    Abans: 
    
    cotxe
    
    pallasso
    
    pallasso
    
    cotxe
    
    Després:
    
    1 cotxe
    
    2 pallasso
    
    1 cotxe
    

Username és sempre somegamex on x és el nivell

Per a provar a ficar la contrasenya trobada sempre has de ficar:

ssh -p 2220 bandit0@**bandit.labs.overthewire.org**

i de seguit la constrasenya

Va per nivells, cada nivell té una contrasenya que has d’aconseguir

![image.png](image%204.png)

# LEVEL 0

The goal of this level is for you to log into the game using SSH. The host to which you need to connect is **bandit.labs.overthewire.org**, on port 2220. The username is **bandit0** and the password is **bandit0**. Once logged in, go to the [Level 1](https://overthewire.org/wargames/bandit/bandit1.html) page to find out how to beat Level 1.

ssh -p port_number username@hostname

username bandit0

host **bandit.labs.overthewire.org**

port 2220
password bandit0

ssh -p 2220 bandit0@**bandit.labs.overthewire.org**

bandit0

FET

ssh -p 2220 bandit0@**bandit.labs.overthewire.org**

bandit0

## LEVEL 1

![image.png](image%205.png)

![image.png](image%206.png)

ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If

ssh -p 2220 [bandit1@bandit.labs.overthewire.org](mailto:bandit1@bandit.labs.overthewire.org)

username somegame1

host **bandit.labs.overthewire.org**

port 2220
password ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If

ssh -p 2220 [bandit1@bandit.labs.overthewire.org](mailto:bandit1@bandit.labs.overthewire.org)

ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If

## LEVEL 2

![image.png](image%207.png)

Em trobo un fitxer que es diu “-”, que al voler-lo obrir es pensa que vull afegir una lletra com a paràmetre

Per a que prengui el guió com a nom del fitxer que vull obrir que és, afegeixo el directori en el que està (en aquest cas només fico ./ per a que agafi el que ja estic com a un)

Per tant, faig:       cat ./ -

![image.png](image%208.png)

ssh -p 2220 bandit2@bandit.labs.overthewire.org

263JGJPfgU6LtdEvgfWU1XP5yac29mFx

## LEVEL 3

![image.png](image%209.png)

Si fiques un espai a l’hora d’escriure qualsevol cosa espera un nou paràmetre, pots escriure un caràcter especial on tocaria cada espai perquè ho entengui o pots ficar-ho entre “cometes” per a que ho entengui com a una string.

![image.png](image%2010.png)

ssh -p 2220 bandit3@bandit.labs.overthewire.org

MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx

## LEVEL 4

![image.png](image%2011.png)

Busco i només trobo una carpeta buida, pesa 8 bytes, que ho he mirat abans amb el comanado du inhere

![image.png](image%2012.png)

Fico el comando “find” sense cap paràmetre per a que em trobi qualsevol cosa i em troba els diferents fitxers “amagats”,  a part del “…Hiding-From-You” que és el que m’interesa

Entro al directori i l’obro:

![image.png](image%2013.png)

ssh -p 2220 bandit4@bandit.labs.overthewire.org

2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ

## LEVEL 5

Em trobo una carpeta amb 10 fitxers que començen tots per un guió (al voler-los obrir es pensarà que estic intentant passar un comando).

![image.png](image%2014.png)

Com vull obrir-los tots seguits per a estalviar-me temps faría “cat *” però al tenir aquesta peculiaritat al nom faig cat ./* (afegint ./ per a que sapiga que lo següent d’allò és una string)

![image.png](image%2015.png)

De la penúltima linea intueixo dels anteriors exercicis que aquella és la contrasenya

ssh -p 2220 bandit5@bandit.labs.overthewire.org

4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw

## LEVEL 6

La mateixa baina que abans però ara són carpetes.

![image.png](image%2016.png)

Per a que no em peti la consola primer els llistaré amb quan pesen.

![image.png](image%2017.png)

Raonable, potser no tant, per a assegurar-me li dic que em llisti tots els que son “human-readable” i em diu que tot xd

![image.png](image%2018.png)

Cada carpeta (intueixo per una que he obert) té fitxers de text, la mida (entenc perque cuadra amb la quantitat de fitxers pintats en groc representen els “marcats” aquests)

![image.png](image%2019.png)

Intento passar-los per finestra tots de seguit però són gegants, vaig a mirar quan pesen com abans

les he obert totes amb ls -R  i tenen el mateix format

![image.png](image%2020.png)

Demano aleshores que em doni totes les carpetes i fitxers amb el seu pes i autor

![image.png](image%2021.png)

![image.png](image%2022.png)

He obert el spaces file2 del maybehere15 perquè em semblava sospitós i m’he trobat amb això:

![image.png](image%2023.png)

El provo a ficar com a la contrasenya que buscava però no em funciona, vaig a mirar a alguna guía que el problema sigui jo i no l’ordinador per a no matar-me a buscar.

He mirat i m’he adonat de que no he llegit l’enunciat, al fer-ho em diu que el que busco ha de complir certes directrius, les següents:

![image.png](image%2024.png)

M’he cansat i ho he mirat a les solucions i era tan fàcil com això:

![image.png](image%2025.png)

ssh -p 2220 bandit6@bandit.labs.overthewire.org

HWasnPhtq9AVKe0dmk45nxy20cvUa6EG

## LEVEL 7

![image.png](image%2026.png)

Amb un ls normal no es veu res, faig que m’ho ensenyi tot:

![image.png](image%2027.png)

M’ha costat més del que m’agradaría admetre però bueno xdd:

![image.png](image%2028.png)

És una mica lo de sempre, fer el find amb els requisits que em donen, ara a força bruta?

![image.png](image%2029.png)

He tardat un rato en veure-ho i m’he limitat a trastejar, però literalment hi ha una carpeta que es diu “bandit 5” amb el fitxer “inhere”, de fet una altre a bandit 3 que es diu “…Hiding From You”

![image.png](image%2030.png)

Quan intento llegir-lo em denega el permís, llegeixo quins permisos té i em diu que -rw-r———

que significa que l’usuari té permisos de lectura (R) i escriptura (W), només lectura per l’usuari (R), i res per a la resta (——)

Canviar l’usuari? Canviar el fitxer on fica quins drets té quí?

Indagant més i demanant que em doni tot amb “ls -a -l -R”, que és com l’antic “ls” però afegint el -R per a que em doni tot en forma d’abre em trobo un parell de coses:

M’acabo d’adonar que he vist tot l’arbre de la resta de nivells xdd full spoiler jajaj, he trobat això d’aquest nivell en concret.

![image.png](image%2031.png)

Un altre cop, era una tonteria i m’he rallat jo sol, hauria de llegir l’enunciat abans de res i tenir-lo tota l’estona al cap. Fas servir el comando “find /” per a que trobi el que sigui amb els paràmetres indicats, el 2>/dev/null és només per a que no ensenyi el missatge d’error o el que sigui.

![image.png](image%2032.png)

Entres en el directori i llegeixes el fitxer:

![image.png](image%2033.png)

ssh -p 2220 bandit7@bandit.labs.overthewire.org

morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj

## LEVEL 8

![image.png](image%2034.png)

Un fitxer que quan l’obres veus un munt d’entrades de “string” “string” com si fossin dues columnes

Fas servir el comando grep i molt ràpid:

![image.png](image%2035.png)

ssh -p 2220 bandit8@bandit.labs.overthewire.org

dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc

## LEVEL 9

![image.png](image%2036.png)

![image.png](image%2037.png)

Miro la documentació que em dona la prompt command del comando grep que és el que he utilitzat l’últim nivell, em trobo amb lo següent:

![image.png](image%2038.png)

Es veu que és millor utilitzar sort i uniq, que estàn recomanades a l’enunciat:

Uniq el que fa és llegir linea per linea i els conjunts de linies seguides que es repeteixen les agrupa i les imprimeix per pantalla amb un index que representa les vegades que es repeteixen seguidament.

Si ho combinem amb el sort que imprimeix per pantalla de manera ordenada les strings, farem que primer s’ordeni el fitxer i que al passar per cada linea uniq pugui comprovar si és o no la única, imprimint així totes amb l’index indicant-nos les vegades que es repeteix.

![image.png](image%2039.png)

Una altra manera de fer-ho per a que ens entregui exactament el resultat que volem sería fer això:

![image.png](image%2040.png)

ssh -p 2220 bandit9@bandit.labs.overthewire.org

4CKMh1JI91bUIZZPXDqGanal4xvAg0JM

## LEVEL 10

![image.png](image%2041.png)

Trastejo amb el comando grep i arribo a aquí:

![image.png](image%2042.png)

El que diu és que em trobi totes les instàncies on es trobi dos o més vegades “=” seguits (per aixì el “=.*=” que és com un o més d’un). Em dona aquest error perquè hi han caràcters que no són UTF-8. Ho forço amb el -a:

![image.png](image%2043.png)

ssh -p 2220 bandit10@bandit.labs.overthewire.org

FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey

## LEVEL 11

![image.png](image%2044.png)

Et trobes amb un fitxer que conté lo següent:

![image.png](image%2045.png)

La qüestió és que està en base 64 i l’has de tornar, per a tornar-lo fas echo (que és com return) i  ho combines amb el comando base64 -d que ho tradueix de base 64 a normal:

![image.png](image%2046.png)

ssh -p 2220 bandit11@bandit.labs.overthewire.org

dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr

## LEVEL 12

![image.png](image%2047.png)

De totes les comandes que em donen, aquesta és la més congruent:

![image.png](image%2048.png)

Ho he provat jugant amb els espais i no sembla que sigui això, de fet no ha fet res més que donar-me els packs de 4 numeros/lletres.

Al fina he trobat que el que volia utilitzar era el típic cat però amb el paràmetre -tr:

![image.png](image%2049.png)

ssh -p 2220 bandit12@bandit.labs.overthewire.org

7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4

## LEVEL 13

![image.png](image%2050.png)

Per a aquest nivell haig de crear un directori dins de “tmp” per a poder anar fent les traduccions:

![image.png](image%2051.png)

Després torno a un estava el data.txt, el copio i l’enganxo a la nova carpeta, el llegeixo:

![image.png](image%2052.png)

Ara, segons l’enunciat, haig de convertir el “hex-dump” a binari. Després de fer-ho el llegeixo:

![image.png](image%2053.png)

Ara em surt el dilema de si hauría de descomprimir-lo utilizant gzip o bzip2, per a treure’m de dilemes utilizo la comanda info per a veure que em diu:

![image.png](image%2054.png)

Aleshores descomprimeixo per gzip:

La consola no entén el paràmetre així que l’ignora però ho fa igual:

![image.png](image%2055.png)

Repetiré el loop aquest de fer copies del fitxer i traduir-lo, a veure si en unes cuantes vegades acabo treient algo, (el loop aquest de fer una copia del fitxer que acabo de traduïr i tornar-lo a descomprimir):

---

M’he rallat perquè he perdut registre de quin estava processat com, repetir el procés tenint en compte que només he deixat guardada la carpeta.

He tornat el dia següent, com és un hexdump d’un fitxer que s’ha comprimit repetides vegades, per a desfer-ho primer va desfer el hexdump i amb el resultat anar descomprimint i revisant:

1. Per a desfer un hexdump volem tornar el contingut de hexadecimal a binari.

![image.png](image%2056.png)

1. Repeteixo el descomprimir i revisar ( cops amb gzip que ja havia comprovat):

El primer cop res, però em cambia en gzip:

![image.png](image%2057.png)

Al repetir-ho un parell de cops em dona l’error de que estic intentant descomprimir un fitxer sense contingut, després de la primera descompressió el fitxer queda en blanc al tornar a intentar descomprimir.

He tornat el dia següent, he fet la comprovació després de la primera descompressió i trobo això

![image.png](image%2058.png)

Aleshores descomprimeixo per aquest mètode:

![image.png](image%2059.png)

Em dona això així que torno a fer el file i a veure com haig de descomprimir ara:

![image.png](image%2060.png)

Arribo a trobar-me això, que es veu que lo del TAR és un empaquetat de fitxers, que aquests poden o no estar comprimits. Utilitzo el següent comando on -x: per a extreure el fitxer, -v ensenya els fitxer que estic extraient i -f especifica el fitxer que estic desempaquetant:

![image.png](image%2061.png)

![image.png](image%2062.png)

Extrec el fitxer aquest que es diu data5.bin que és un altre fitxer com l’anterior, aixi que a repetir:

![image.png](image%2063.png)

torno a fer file i em diu que ara és bzip:

![image.png](image%2064.png)

Descomprimeixo, torno a fer file i ara és POSIX tar:

![image.png](image%2065.png)

Sembla que m’apropo, cada vegada el fitxer és més petit:

![image.png](image%2066.png)

Ja per últim cop faig file i veig que es descomprimeix per gunzip i em trobo amb la contrasenya:

![image.png](image%2067.png)

ssh -p 2220 bandit13@bandit.labs.overthewire.org

FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn

## LEVEL 14

![image.png](image%2068.png)

M’hi fico en la carpeta que em diu i faig un ls -a -r per a que em llisti tots els continguts junt amb els seus permisos, només hi ha amb lectura (la llista és més llarga però tots tenen els mateixos)

![image.png](image%2069.png)

M’he liat amb un ls massa complicat, fent un ls tal cual em trobo amb això (el que em fa falta per a fer la connexió amb el comando ssh)

- Explicació ssh:
    
    SSH és un mètode per a conectar-se a una màquina privada de manera remota que utlitza dues claus, una pública (a métode de contrasenya tradicional) i una privada que ha de tenir el “host” (la màquina a la que et vols conectar). En aquest càs ens trobem la privada en un docu que és el sshkey.private 
    

![image.png](image%2070.png)

- Ho llegeixo (em dona una string llarguíssima):
    - La sshhey.private com a string:
        
        MIIEpAIBAAKCAQEAxkkOE83W2cOT7IWhFc9aPaaQmQDdgzuXCv+ppZHa++buSkN+
        gg0tcr7Fw8NLGa5+Uzec2rEg0WmeevB13AIoYp0MZyETq46t+jk9puNwZwIt9XgB
        ZufGtZEwWbFWw/vVLNwOXBe4UWStGRWzgPpEeSv5Tb1VjLZIBdGphTIK22Amz6Zb
        ThMsiMnyJafEwJ/T8PQO3myS91vUHEuoOMAzoUID4kN0MEZ3+XahyK0HJVq68KsV
        ObefXG1vvA3GAJ29kxJaqvRfgYnqZryWN7w3CHjNU4c/2Jkp+n8L0SnxaNA+WYA7
        jiPyTF0is8uzMlYQ4l1Lzh/8/MpvhCQF8r22dwIDAQABAoIBAQC6dWBjhyEOzjeA
        J3j/RWmap9M5zfJ/wb2bfidNpwbB8rsJ4sZIDZQ7XuIh4LfygoAQSS+bBw3RXvzE
        pvJt3SmU8hIDuLsCjL1VnBY5pY7Bju8g8aR/3FyjyNAqx/TLfzlLYfOu7i9Jet67
        xAh0tONG/u8FB5I3LAI2Vp6OviwvdWeC4nOxCthldpuPKNLA8rmMMVRTKQ+7T2VS
        nXmwYckKUcUgzoVSpiNZaS0zUDypdpy2+tRH3MQa5kqN1YKjvF8RC47woOYCktsD
        o3FFpGNFec9Taa3Msy+DfQQhHKZFKIL3bJDONtmrVvtYK40/yeU4aZ/HA2DQzwhe
        ol1AfiEhAoGBAOnVjosBkm7sblK+n4IEwPxs8sOmhPnTDUy5WGrpSCrXOmsVIBUf
        laL3ZGLx3xCIwtCnEucB9DvN2HZkupc/h6hTKUYLqXuyLD8njTrbRhLgbC9QrKrS
        M1F2fSTxVqPtZDlDMwjNR04xHA/fKh8bXXyTMqOHNJTHHNhbh3McdURjAoGBANkU
        1hqfnw7+aXncJ9bjysr1ZWbqOE5Nd8AFgfwaKuGTTVX2NsUQnCMWdOp+wFak40JH
        PKWkJNdBG+ex0H9JNQsTK3X5PBMAS8AfX0GrKeuwKWA6erytVTqjOfLYcdp5+z9s
        8DtVCxDuVsM+i4X8UqIGOlvGbtKEVokHPFXP1q/dAoGAcHg5YX7WEehCgCYTzpO+
        xysX8ScM2qS6xuZ3MqUWAxUWkh7NGZvhe0sGy9iOdANzwKw7mUUFViaCMR/t54W1
        GC83sOs3D7n5Mj8x3NdO8xFit7dT9a245TvaoYQ7KgmqpSg/ScKCw4c3eiLava+J
        3btnJeSIU+8ZXq9XjPRpKwUCgYA7z6LiOQKxNeXH3qHXcnHok855maUj5fJNpPbY
        iDkyZ8ySF8GlcFsky8Yw6fWCqfG3zDrohJ5l9JmEsBh7SadkwsZhvecQcS9t4vby
        9/8X4jS0P8ibfcKS4nBP+dT81kkkg5Z5MohXBORA7VWx+ACohcDEkprsQ+w32xeD
        qT1EvQKBgQDKm8ws2ByvSUVs9GjTilCajFqLJ0eVYzRPaY6f++Gv/UVfAPV4c+S0
        kAWpXbv5tbkkzbS0eaLPTKgLzavXtQoTtKwrjpolHKIHUz6Wu+n4abfAIRFubOdN
        /+aLoRQ0yBDRbdXMsZN/jvY44eM+xRLdRVyMmdPtP8belRi2E2aEzA==
        
    
    ![image.png](image%2071.png)
    

I aleshores vaig a fer la connexió ssh:

![image.png](image%2072.png)

ssh és el comando, -i sshkey.private és la flag que especifica quin és l’arxiu que conté la clau privada

Sincerament, estic tirant molt de chatgpt, vaig a passar el comando que em recomana per a fer la conexió ssh perquè el primer com no ha anat com volía:

ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no -i sshkey.private bandit14@localhost

- Explicació dels paràmetres de la conexió ssh:
    
    -o UserKnownHostsFile=/dev/null: Com no tinc persmisos per a esciure, un error que em dona és al intentar guardar el login per a les següents vegades, sobrepasso aquest error dient-li que em guardi les dades a la carpeta “/dev/null” que és una amb la particularitat de que tot el que es guardi a allà es borra automàticament.
    
    -o StrictHostKeyChecking=no: No és necessaria, només li diu que confii automàticament en la connexió perquè sempre la primera vegada que es fa una connexió diferent amb ssh pregunta si confies en la connexió.
    
    -i sshkey.private: Especifica quín és el fitxer que utilitzem con a clau privada per a la conexió (al ser tant llarga per a evitar problemes de seguretat, directament és un fitxer en comptes d’una string).
    
    bandit14@[localhost](http://localhost): Especifica l’usuari i el host de la conexió (com abans), localhost és per a dir aquesta màquina.
    

Em surt el següent error: 

![image.png](image%2073.png)

El error que em dona és que estic utilitzant el port 22 (per defecte), i l’haig d’especificar com feia amb la resta de logins:

ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no -i sshkey.private -p 2220 bandit14@localhost

I funciona!

-

Ho he remirat després de bastant de temps al solucionari. Com abans has d’anar a la carpeta del nivell, dins d0ella la bandit_pass i dins ell fitxer bandit14:

![image.png](image%2074.png)

Al trobar-la enviem la contrasenya al servidor intentant fer una conexió:

nc localhost 30000

![image.png](image%2075.png)

Nota: Per a poder accedir al nivell has de fer login, després buscar la contrasenya

Login:

ssh -i sshkey.private [bandit14@bandit.labs.overthewire.org](mailto:bandit14@bandit.labs.overthewire.org) -p 2220

Solució:

nc localhost 30000

MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS

(retorna la contrasenya del login següent: 8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo)

## LEVEL 15

![image.png](image%2076.png)

El tema aquí és semblant a l’anterior, la diferencia está en el canvi de port i del fitxer per a autenticar-me. A l'intentar fer-ho em dona l’error de que l’equip amb IP 127.0.0.1 en el port 30000 m’está tancant la conexiò només intentar conectar-me jo

![image.png](image%2077.png)

ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no -i bandit15 -p 30000 bandit15@localhost

Mirant als links que em donen arribo a la pagina de la wikipedia per IP address, aquesta em diu que la IP 127.0.0.1 és la determinada per fer loopback (sincerament no ho recordava)

El cas sembla ser que no tinc permisos, perqué he intentat fer un sudo i res, em diu que nosequin lloc fica que el tinc bloquejat, aleshores miraré a veure un altre cop alló de veure els permisos.

![image.png](image%2078.png)

Buscant i fent recerca als links que dona la web de bandit m’he adonat que necessitava una comanda diferent perqué ni amb sudo feia la conexió que necessitava, una de les que em recomanava era la següent que he utilitzat, és com una “eina més tocha” per a fer conexions, llegir, escoltar i escriure/enviar coses.

![image.png](image%2079.png)

Soposo que em demana el text directament i no puc senzillament fer referencia a un fitxer.

![image.png](image%2080.png)

/etc/bandit_pass$ echo MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS | nc localhost 30000

→

Correct!
8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo

(recomenat no fer login des del nivell 14, no funciona)

Login

ssh [bandit15@bandit.labs.overthewire.org](mailto:bandit15@bandit.labs.overthewire.org) -p 2220

8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo

telnet [localhost](http://localhost) 30000

Nota: Per a poder accedir al nivell 16, has d’entrar al 15 mitjançant el 14 y mitjançant la contrasenya del 13, perqué el 14 fa referencia a una contrasenya guardada en aquest nivell

## LEVEL 16

M’he fet un lío amb els nivells i els seus noms. Estava ficant la contrasenya incorrecta, un altre cop lío amb els noms dels nivells

![image.png](image%2081.png)

echo 8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo | openssl s_client -ign_eof -connect localhost:30001

![image.png](image%2082.png)

Login

ssh [bandit15@bandit.labs.overthewire.org](mailto:bandit15@bandit.labs.overthewire.org) -p 2220

BfMYroe26WYalil77FoDi9qh59eK5xNr

## LEVEL 17

![image.png](image%2083.png)

(fica bandit 15 perque es pot fer des d’aquest nivell però en veritat és bandit 16→17)

Aquí el tema és trobar el port del servidor que et dona la contrasenya, el que es vol fer és un escaneig en aquest rang (Nmap).

nmap -p 31000-32000 localhost

![image.png](image%2084.png)

Em dona la llista de ports oberts, ara és comprovar per força bruta que responen:

![image.png](image%2085.png)

No em posaré a fer tots, el port 31518 és l’únic que no em retorna “test”, per tant ha de ser.

Mirant més endavant he vist que havia d’utilitzar -sV per a veure les versions i tal, el problema que al ser tant exhaustiu fer en tot el rang era una locura, he mirat de fer només els que m’ha dit abans que estaven a l’abast:

![image.png](image%2086.png)

No estava mirant el que hauria: 

![image.png](image%2087.png)

![image.png](image%2088.png)

![image.png](image%2089.png)

Ha tardat un bon rato (i el missatge és súperllarg), però estava buscant un port que parla ssl/tsl, em trobo tres amb echo, un amb ssl/echo i un altre amb ssl/unknown, té pinta que el echo perqué així em pot retornar els pings.

![image.png](image%2090.png)

![image.png](image%2091.png)

kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx

Es veu que no perqué només em retorna el que ja li he donat (equival a sense resposta quan envío echo i em tornen el mateix que he enviat). Provo amb l’altre:

echo kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx | openssl s_client -ign_eof -connect localhost:31790

![image.png](image%2092.png)

![image.png](image%2093.png)

M’ha costat trobar-ho però estava al mig de la resposta de la meva comanda. Significa que aquest és el port. Per a seguir hem de crear un fitxer temporal on ficar la clau com a text que utilitzarem per a connectar-nos al següent nivell. Com no tenim permís per a guardar-lo en cap carpeta, crearem una carpeta temporal amb permisos per a poder ficar el fitxer i utilitzar-lo de manera temporal. (encara no ho he fet, avui ja no em dona la vida)

![image.png](image%2094.png)

Si no deixa escriure: 

![image.png](image%2095.png)

![image.png](image%2096.png)

Li canvio els permisos per a poder utilitza-la després de clau sense problema:

![image.png](image%2097.png)

![image.png](image%2098.png)

He ajustat el document de text, ficat nom i canviat el accés. Ara l’utilitzo com a clau privada per al ssh:

![image.png](image%2099.png)

![image.png](image%20100.png)

Ara haig de canviar els permisos del fitxer:

![image.png](image%20101.png)

Et voilá:

![image.png](image%20102.png)

Login

ssh [bandit16@bandit.labs.overthewire.org](mailto:bandit15@bandit.labs.overthewire.org) -p 2220

kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx

Resposta llarga, provar si amb només això funciona:

ssh -i private.key [bandit17@bandit.labs.overthewire.org](mailto:bandit17@bandit.labs.overthewire.org) -p 2220

## LEVEL 18

![image.png](image%20103.png)

![image.png](image%20104.png)

ktfgBvpMzWKR5ENj26IbLGSblgUG9CzB

ssh [bandit18@bandit.labs.overthewire.org](mailto:bandit18@bandit.labs.overthewire.org) -p 2220