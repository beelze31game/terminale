# am i free?

Emploi du temps – Terminale T014.

Site statique, sans dépendance. Les horaires sont simplifiés par heure. Le statut utilise l’heure de Paris et ne tient pas compte des vacances, absences ou modifications. EMC uniquement en Q1.

## GitHub Pages

1. Décompresser le ZIP à la racine d’un dépôt GitHub.
2. Ouvrir Settings → Pages.
3. Choisir Deploy from a branch, main, / (root), puis Save.
4. Ouvrir l’adresse publiée par GitHub.

Le fichier index.html fonctionne également en local.

## Luna
Assistante locale à règles, sans API. Lecture vocale via Web Speech API ; les voix dépendent du navigateur et du système. Horaires arrondis, vacances non prises en compte, EMC conditionnel Q1.


## Visuel
Bannière cartoon intégrée : `assets/banner.webp`.

## Aperçu Discord
Dans Settings → Pages, choisir GitHub Actions comme source. Le workflow inclus génère automatiquement une URL absolue pour la bannière Open Graph. Si tu préfères Deploy from a branch, remplace `assets/discord-preview.jpg` dans la balise `og:image` par son URL publique complète. Discord peut conserver un ancien aperçu en cache.
