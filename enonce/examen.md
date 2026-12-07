# Examen — Sécurité informatique
**Durée : 2 h — aucun accès Internet, sauf les sites listés en fin d'énoncé.**

## Contexte

NovaTech SPRL est une PME (fictive) de Louvain-la-Neuve spécialisée dans le
suivi de flotte logistique. Vous menez un audit de sécurité en trois temps :

1. Ce qu'un attaquant externe apprend sur NovaTech sans rien toucher (OSINT).
2. Ce que son réseau interne révèle une fois qu'on l'interroge (Nmap).
3. Ce que son application métier NovaTrack laisse passer (injection SQL, mot
   de passe faible).

Chaque partie contient des **flags au format `NOVA{...}`**. Un flag prouve que
vous avez trouvé ; ce qui est noté, c'est **votre explication** (preuve,
mécanisme, condition d'accès, défense) — pas le flag seul.

## Cadre

Toutes les cibles sont locales (conteneurs Docker lancés par l'examinateur).
Vous ne touchez à aucune machine réelle, aucun réseau de l'école, aucune IP
publique. Rendez votre copie dans le dossier indiqué par le surveillant,
format libre (Markdown ou texte), avec vos captures d'écran.

---

## Partie A — OSINT (35 min, /7)

Le site public de NovaTech est accessible à l'adresse indiquée par le
surveillant (`http://<ip-osint>/`).

1. **Flag facile (/2)** : NovaTech publie-t-elle volontairement tout ce qui
   est accessible sur son site ? Un fichier standard vous dira ce qu'un moteur
   de recherche n'est pas censé indexer — et donc ce qu'il reste possible de
   visiter à la main. Trouvez le flag et dites quelle différence il y a entre
   « publié » et « juste pas censé être trouvé ».

2. **Flag moyen (/3)** : un document publié sur le site contient plus
   d'informations que ce qu'il affiche à l'écran. Avec l'outil adapté,
   retrouvez l'auteur du document et le flag caché dans ses métadonnées.
   Qui est cette personne, et pourquoi son nom est-il utile à un fraudeur
   alors qu'elle n'apparaît nulle part sur le site ?

3. **Flag difficile (/2)** : une image du site n'est pas que ce qu'elle
   montre. Un fichier contient un autre fichier. Identifiez le vrai type du
   fichier, extrayez ce qu'il cache, puis décodez ce que vous trouvez pour
   obtenir le flag. Pourquoi l'extension d'un fichier ne prouve-t-elle rien ?

**À rendre** : les 3 flags, la commande ou l'outil utilisé pour chacun, et une
phrase expliquant ce qu'un fraudeur ferait de chaque information trouvée.

---

## Partie B — Analyse réseau avec Nmap (30 min, /5)

Un second réseau (`<plage-ip-interne>`, indiquée par le surveillant) héberge
plusieurs services internes de NovaTech.

1. Faites un scan de découverte d'hôtes sur la plage indiquée. Combien
   d'hôtes répondent ?
2. Scannez les ports et versions de chaque hôte (`-sV`). Un des hôtes répond
   au ping mais ne montre aucun port ouvert avec un scan par défaut.
   Pouvez-vous déjà conclure qu'il n'a aucun service ? Que feriez-vous pour
   vérifier (sans forcément le faire si ça prend trop de temps) ?
3. Un des hôtes fait tourner un service sur un port non standard, avec une
   bannière qui ne correspond à aucun produit connu de Nmap. Connectez-vous-y
   directement (`nc` ou équivalent) et relevez sa bannière. À quoi vous sert
   cette information si Nmap ne l'identifie pas tout seul ?
4. Un service de base de données en mémoire n'a aucune authentification.
   Trouvez lequel, connectez-vous-y, et relevez l'information qui y est
   stockée en clair.
5. Un service SNMP répond avec une *community string* triviale. Relevez le
   nom, le contact et l'emplacement annoncés par l'équipement.

**À rendre** : votre carte des hôtes/services (IP, port, service, version ou
« non identifié »), les 2 informations trouvées en 4 et 5, et pour l'une
d'elles : quelle condition d'accès permettait d'y arriver, et quelle
protection y remédierait.

---

## Partie C — Injection SQL (25 min, /4)

L'application interne **NovaTrack** (`http://<ip-novatrack>:5000/`) gère la
flotte de véhicules de NovaTech.

1. **Connexion administrateur sans mot de passe valide.** Le formulaire de
   connexion (`/login`) construit sa requête SQL à partir de ce que vous
   tapez. Trouvez une valeur du champ *utilisateur* qui vous connecte en
   administrateur sans connaître le mot de passe. Récupérez le flag affiché.
   Expliquez pourquoi l'application a validé votre connexion.

2. **Lire plus que prévu.** La recherche de véhicules (`/vehicules?q=...`)
   passe aussi votre texte dans une requête SQL. Déduisez le nombre de
   colonnes renvoyées par la requête (une erreur contrôlée vous y aidera),
   puis utilisez un `UNION SELECT` pour faire apparaître dans les résultats
   une donnée qui ne devrait pas être accessible depuis cette page. Récupérez
   le flag.

**À rendre** : la requête (ou l'URL/le champ de formulaire) qui a fonctionné
pour chaque sous-partie, le flag, et une défense pour chacune (une seule
suffit si elle couvre les deux cas).

---

## Partie D — Brute force (15 min, /2)

NovaTrack propose aussi un **portail technicien** (`/technicien`), avec un
compte `jbernard` dont le mot de passe est faible. Rien ne limite le nombre
de tentatives.

Automatisez les tentatives de connexion avec `ffuf` ou `hydra`, en utilisant
la liste de mots de passe fournie par le surveillant (`wordlist-examen.txt`),
contre `/technicien/login` (`username=jbernard&password=FUZZ`, en filtrant la
réponse qui contient « Identifiants invalides »). Récupérez le mot de passe
et le flag.

**À rendre** : la commande utilisée, le mot de passe trouvé, le flag, et une
phrase sur ce qui aurait empêché cette attaque (au moins deux mesures).

---

## Partie E — Synthèse et défenses (15 min, /2)

Pour **trois** des failles rencontrées (une par partie B, C ou D minimum),
rédigez en 2-3 lignes chacune : **la faille, sa cause, et la défense côté
développeur/administrateur.**

---

## Bonus théorique (optionnel, /2, QCM)

1. Encoder un contenu en base64, est-ce la même chose que le chiffrer ?
   Justifiez en une phrase.
2. Qu'est-ce qui distingue l'authentification de l'autorisation ?
3. Pourquoi une politique de mot de passe seule ne suffit-elle pas à empêcher
   le brute force vu en partie D ?

---

## Sites autorisés pendant l'examen

Tout le reste est bloqué par le pare-feu de la salle.

- `nmap.org` — documentation Nmap / scripts NSE
- `owasp.org` et `cheatsheetseries.owasp.org` — fiches de référence
- `exiftool.org` — documentation exiftool

**IA** : autorisée comme tuteur pour expliquer une commande ou une sortie,
jamais presse-bouton. Vous devez pouvoir expliquer à l'oral tout ce que vous
rendez.
