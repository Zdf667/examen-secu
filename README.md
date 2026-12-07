# Examen de sécurité — infrastructure NovaTech

## Démarrage

Sur votre VM Kali d'examen (les images sont déjà préchargées, aucun accès
Internet n'est nécessaire) :

```
git clone https://github.com/Zdf667/examen-secu.git
cd examen-secu-etudiant
docker compose up -d
docker compose ps        # vérifier que les 7 conteneurs sont up
```

Pour tout arrêter en fin d'épreuve : `docker compose down`.

Si `docker compose ps` affiche des images manquantes, prévenez le surveillant
avant de continuer : il manque le chargement des images sur votre poste
(`docker load -i images-examen.tar`), ce n'est pas à vous de les construire.

## Cibles

| Service | IP | Port |
|---|---|---|
| Site NovaTech (partie OSINT) | `172.28.0.10` | 80 (HTTP) |
| Réseau interne NovaTech (partie Nmap) | `172.30.0.0/24` | — |
| Application NovaTrack (parties injection SQL / brute force) | `172.30.0.20` | 5000 (HTTP) |

## Contenu de ce dépôt

- `enonce/examen.md` — le sujet de l'examen.
- `docker-compose.yml` — démarre les cibles.
- `pare-feu/whitelist.txt` — rappel des sites autorisés pendant l'épreuve.
- `webapp/wordlist-examen.txt` — liste de mots de passe à utiliser pour la
  partie brute force (partie D de l'énoncé).

Lisez `enonce/examen.md` pour la suite.
