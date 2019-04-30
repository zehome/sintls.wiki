---
marp: true
title: SinTLS presentation
theme: uncover
paginate: true
footer: SinTLS - Laurent COUSTET - CLARISYS Informatique
backgroundImage: 'url(images/background.png)'
backgroundSize: 20%
backgroundPosition: bottom right
style: |
  section {
    text-align: left;
    font-size: 1.9em;
  }

---

# SinTLS - Simple INternal TLS

Du https partout, même sur un réseau local interne
avec Letsencrypt.org.

---
# TLS ! (https)

SSL: protocole vintage:
  - Obsolète: SSLv3, remplacé par TLS V1.0 (1999)
  - Non sécurisé: [PODDLE] (attaque man in the middle)
  - Non supporté par les navigateurs depuis 2015
 
[PODDLE]: https://fr.wikipedia.org/wiki/POODLE

---

# TLS v1.2+
  
Supporte le [PFS] (Perfect Forward Secrecy)
  - évite les attaques Man in the Middle
  - TLS v1 non sécurisé: attaque [BEAST]
  - ...

[PFS]: https://en.wikipedia.org/wiki/Forward_secrecy
[BEAST]: https://en.wikipedia.org/wiki/Transport_Layer_Security#BEAST_attack

---

# TLS: en bref

  - Toujours utiliser la dernière version du protocole (TLS 1.3).
  - Utiliser une autorité de certification reconnue.
  - Automatiser les processus de renouvellement des certificats.

---

# Gestion des certificats: c'est simple non ?
```
openssl req -new -sha256 -key srv.key -out srv.csr
vim /etc/nginx/server.conf
systemctl nginx reload
```

---
# ![](images/certificatexpire.png)
---

# Certificat non valide

## Plusieurs problèmes:
  - L'autorité de certification doit être reconnue de confiance par le navigateur
  - Le certificat doit être renouvellé régulièrement

---

# Let's encrypt: automatisation

Let's encrypt défini un protocole de communication (ACME) permettant l'obtention et la validation de certificats de manière automatisée et gratuite.

L'automatisation est la clé permettant de conserver un système sécurisé et fonctionnel.

Pour que l'autorité puisse émettre un certificat sur une entrée "CNAME", il faut pouvoir prouver que l'on maitrise le système cible (le serveur web).

---

# Let's encrypt: methode 1

## Validation ACME HTTP-01

**Objectif**: valider que l'on est maitre du serveur ou l'on souhaite mettre en place un certificat.

On dépose un fichier sur le serveur web, avec un système "challenge / response", et les serveurs let's encrypt vérifient.

Petit problème: nos systèmes ne sont pas accessibles depuis l'internet. (réseau privé RFC 1918)

## Cette solution n'est pas possible

---

# Let's encrypt: methode 2

## Validation ACME DNS-01

**Objectif**: valider que l'on est maitre du système de nommage (DNS)

Le nom de domaine doit pouvoir être controlé par une interface de programmation (API)

**Problème**: La plupart des fournisseurs DNS donnent beaucoup trop de pouvoir via leur système d'autorisation: un seul serveur pourra modifier toute la zone DNS.

**Problème (bis)**: Les systèmes implémentant ACME DNS-01 ne proposent généralement pas de moyen d'ajouter/modifier les enregistrements A, CNAME ou AAAA.

---
# SinTLS: ACME DNS-01 via HTTPS

SinTLS résoud le problème de segmentation des droits par l'ajout d'une couche supplémentaire: le serveur SinTLS.

Exemple: mca.chuville.c.clarilab.fr -> 10.31.254.20
#### Par CLARISYS (https://auth.clarilab.fr)
```
-> % go run server.go cli.go -dbname sintls adduser
? Username: chuville
? Subdomain: chuville.c.clarilab.fr
? Password: ***
? Admin user? No
```
---
# SinTLS: ACME DNS-01 via HTTPS

Exemple: mca.chuville.c.clarilab.fr -> 10.31.254.20

#### Sur le serveur destination (mca)
```
-> % sintls --email laurent.coustet@clarisys.fr \
-d mca.chuville.c.clarilab.fr \
--target-a 10.31.254.20 run

[mca.chuville.c.clarilab.fr] acme: Obtaining bundled SAN certificate
[clarilab.izo.c.clarilab.fr] acme: use dns-01 solver
[...]
[clarilab.izo.c.clarilab.fr] acme: Validations succeeded; requesting certificates]

-> % dig A mca.chuville.c.clarilab.fr
mca.chuville.c.clarilab.fr. 299	IN	A	10.31.254.20
```

---
# Questions / Réponses
- L'accès à https://auth.clarilab.fr:443/ est obligatoire.
- La zone DNS utilisable doit **OBLIGATOIREMENT** être sous le contrôle de CLARISYS Informatique. (On ne peut pas gérer mca.chu-ville.fr par exemple)
- SinTLS ne gère pas les autorités de certifications autre que Let's encrypt.
