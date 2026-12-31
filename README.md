# Un pagne de vœux pour 2027

Carte de vœux interactive : un pagne se tisse à l'écran, avec un motif calculé à partir des prénoms. Chacun peut créer la sienne, l'envoyer sur WhatsApp ou en faire une image de statut.

En ligne : https://jediwk.github.io/voeux-2027/

## Fonctionnement

- Un seul fichier, `index.html`, sans dépendance ni back-end.
- Les prénoms et le message sont placés après le `#` du lien : ils ne sont pas envoyés au serveur.
- `apercu.jpg` est l'image affichée par WhatsApp et Facebook quand on partage le lien.

## Personnaliser

Les vœux proposés (`VOEUX`) et la signature (`SIGNATURE`) se trouvent au début du script. Si l'adresse du site change, modifier aussi les balises `og:url` et `og:image`.

## Publier

Settings > Pages > Deploy from a branch > `main` / `(root)`.
