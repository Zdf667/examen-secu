# Examen — Sécurité informatique
**Durée : 2 h — aucun accès Internet, sauf les sites listés en fin d'énoncé.**

## Contexte

NovaTech SPRL est une PME (fictive) de Louvain-la-Neuve spécialisée dans le
suivi de flotte logistique. Vous menez un audit de sécurité en trois temps :

1. Ce qu'un attaquant externe apprend sur NovaTech sans rien toucher (OSINT).
2. Ce que son réseau interne révèle une fois qu'on l'interroge (Nmap et outils réseau).
3. Ce que son application métier NovaTrack laisse passer (injection SQL, mot
   de passe faible).

Chaque partie contient des **flags au format `NOVA{...}`**. Un flag prouve que
vous avez trouvé ; ce qui est noté, c'est **votre explication** (preuve,
mécanisme, condition d'accès, défense) — pas le flag seul.

## Cadre

Toutes les cibles sont locales (conteneurs Docker lancés sur votre VM).
Vous ne touchez à aucune machine réelle, aucun réseau de l'école, aucune IP
publique. Rendez votre copie dans le dossier indiqué par le surveillant,
format libre (Markdown ou texte), avec vos captures d'écran.

## Cibles

| Partie | Cible |
|---|---|
| A — OSINT | `http://172.28.0.10/` |
| B — Réseau | plage `172.30.0.0/24` |
| C, D — NovaTrack | `http://172.30.0.20:5000/` |


## Partie A — OSINT ( /7)

Le site public de NovaTech est accessible à l'adresse `http://172.28.0.10/`.

1. **Flag facile (/2)** : NovaTech publie-t-elle volontairement tout ce qui
   est accessible sur son site ? Un fichier standard vous dira ce qu'un moteur
<<<<<<< HEAD
   de recherche n'est pas censé indexer et donc ce qu'il reste possible de
   visiter à la main. Trouvez le flag.

2. **Flag moyen (/3)** : un document publié sur le site contient plus
   d'informations que ce qu'il affiche à l'écran. Avec l'outil adapté,
   retrouvez l'auteur du document et le flag caché dans ses métadonnées.  

3. **Flag difficile (/2)** : une image du site n'est pas que ce qu'elle
=======
   de recherche n'est pas censé indexer — et donc ce qu'il reste possible de
   visiter à la main.  

2. **Flag moyen (/3)** : un document publié sur le site contient plus
   d'informations que ce qu'il affiche à l'écran. Avec l'outil adapté,
   retrouvez l'auteur du document et le flag caché dans ses métadonnées.
   
4. **Flag difficile (/2)** : une image du site n'est pas que ce qu'elle
>>>>>>> 8f418492fd19ad6a8eaf56f893eefbb7b48870a3
   montre. Un fichier contient un autre fichier. Identifiez le vrai type du
   fichier, extrayez ce qu'il cache, puis décodez ce que vous trouvez pour
   obtenir le flag.  

**À rendre** : les 3 flags.  

## Partie B — Analyse réseau ( /5)

Le réseau `172.30.0.0/24` héberge plusieurs services internes de NovaTech.
Vous disposez des outils vus en cours : `nmap`, `smbclient`, `mysql`,
`snmpwalk` et `tshark`.

1. **Cartographie (/1)** : découvrez les hôtes de la plage, puis scannez leurs
   ports et leurs services. Dressez la carte : IP, port, protocole, service,
   version. Attention : tous les services n'écoutent pas en TCP.

2. **Serveur de fichiers (/1,5)** : un des hôtes propose un partage Windows
   (SMB). Listez ses partages, voyez si un mot de passe est demandé, puis
   récupérez le fichier qui n'aurait pas dû s'y trouver.  

3. **Base de données (/1,5)** : servez-vous de ce que vous venez de trouver
   pour vous connecter à la base de données de l'entreprise. Explorez-la et
   récupérez le flag.

4. **Équipement réseau (/0,5)** : un hôte répond au protocole SNMP.
   Interrogez-le avec `snmpwalk` et relevez le contact, l'emplacement et la
   description qu'il annonce. (Indice : sans OID précis, `snmpwalk` parcourt
   tout l'arbre ; ces informations se trouvent dans les premières lignes.)

5. **Capture (/0,5)** : avec `wireshark`, capturez uniquement le trafic SNMP
   (UDP, port 161) pendant que vous relancez votre `snmpwalk` depuis un autre
   terminal. Affichez le détail des paquets : quelle information
   d'authentification voyez-vous passer en clair ?

**À rendre** : votre carte des hôtes/services et le flag.  

## Partie C — Injection SQL ( /4)

L'application interne **NovaTrack** (`http://172.30.0.20:5000/`) gère la
flotte de véhicules de NovaTech. Sa base de données est **SQLite**.

1. **Connexion administrateur sans mot de passe valide.** Le formulaire de
   connexion (`/login`) construit sa requête SQL à partir de ce que vous
   tapez. Trouvez une valeur du champ *utilisateur* qui vous connecte en
   administrateur sans connaître le mot de passe. Récupérez le flag affiché.  

2. **Lire plus que prévu.** La recherche de véhicules (`/vehicules?q=...`)
   passe aussi votre texte dans une requête SQL. Déduisez le nombre de
   colonnes renvoyées par la requête (une erreur contrôlée vous y aidera),
   puis utilisez un `UNION SELECT` pour faire apparaître dans les résultats
   une donnée qui ne devrait pas être accessible depuis cette page. Récupérez
   le flag. Vous pouvez vous aider de Burp Suite (Repeater).

**À rendre** : la requête (ou l'URL/le champ de formulaire) qui a fonctionné
<<<<<<< HEAD
pour chaque sous-partie et le flag.
=======
pour chaque sous-partie et le flag.  
>>>>>>> 8f418492fd19ad6a8eaf56f893eefbb7b48870a3

## Partie D — Brute force ( /2)

NovaTrack propose aussi un **portail technicien** (`/technicien`), avec un
compte `jbernard` dont le mot de passe est faible. Rien ne limite le nombre
de tentatives.

Automatisez les tentatives de connexion avec `ffuf`, en utilisant la liste de
mots de passe fournie dans le dépôt (`webapp/wordlist-examen.txt`), contre
`/technicien/login` (`username=jbernard&password=FUZZ`, en filtrant la
réponse qui contient « Identifiants invalides »). Récupérez le mot de passe
et le flag.

**À rendre** : la commande utilisée, le mot de passe trouvé, le flag.  

## théorie ( /4)

1. Encoder un contenu en base64, est-ce la même chose que le chiffrer ?
   Justifiez en une phrase.
2. Qu'est-ce qui distingue l'authentification de l'autorisation ?
3. Pourquoi une politique de mot de passe seule ne suffit-elle pas à empêcher
   le brute force vu en partie D ?  
4. Quelle est la différence entre un scan de ports TCP (nmap -sT) et un scan UDP (nmap -sU)?  

## Sites autorisés pendant l'examen

Tout le reste est bloqué par le pare-feu de la salle.

- `nmap.org` — documentation Nmap
- `exiftool.org` — documentation exiftool
- `www.base64decode.org` — décodage base64
