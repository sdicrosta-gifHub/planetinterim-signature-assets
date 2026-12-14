# Visuels de signature — Planet Interim Services

Servis par GitHub Pages, joignables depuis n'importe quel réseau et par n'importe quelle
messagerie. C'est ce qui compte ici : un serveur interne ne convient pas, une signature est lue
depuis l'extérieur.

| Fichier | Langue | Format |
|---|---|---|
| `pis-signature-2027-fr.gif` | français | 1200 × 300, à afficher en 600 × 150 |
| `pis-signature-2027-pt.gif` | portugais | idem |
| `pis-signature-2027-es.gif` | espagnol | idem |

## Dans une signature

```html
<img src="https://sdicrosta-gifhub.github.io/planetinterim-signature-assets/pis-signature-2027-fr.gif"
     width="600" height="150" alt="Merci pour cette annee - belles fetes et une belle annee 2027. Planet Interim Services">
```

## L'an prochain

Remplacer le fichier **en gardant le même nom** : toutes les signatures déjà en place affichent
le nouveau visuel, personne n'a rien à refaire.

Le visuel se fabrique dans le dépôt de l'app :
`node app/scripts/rendre-bandeau-signature.js` (voir `docs/signature/`).

## Deux choses que les messageries font, et qu'on ne contrôle pas

- **Outlook bloque les images d'internet** tant qu'on ne clique pas « Afficher les images ».
- **Outlook pour Windows ne joue pas les animations** : il fige le GIF sur sa première image.
  Celle-ci porte donc déjà tout le texte.
