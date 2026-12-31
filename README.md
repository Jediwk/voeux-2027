# Une carte de vœux pour 2027

Carte de vœux interactive en quatre modèles : un pagne tissé dont le motif dépend des prénoms, et trois photos où le « 2027 » passe derrière le sujet. Chacun crée la sienne, l'envoie sur WhatsApp ou en fait une image de statut.

En ligne : https://jediwk.github.io/voeux-2027/

## Fonctionnement

- Un seul fichier, `index.html`, sans back-end.
- Les prénoms et le message sont placés après le `#` du lien : ils ne sont pas envoyés au serveur.
- `apercu.jpg` est l'image affichée par WhatsApp et Facebook quand on partage le lien.

## Photos

Licence Unsplash, chargées depuis `images.unsplash.com` : [Baobab](https://unsplash.com/photos/uhN5irc6-i0) par Rafael Peier, [Étincelle](https://unsplash.com/photos/XyDiDwF2t2M) par Sapan Patel, [Fleurs](https://unsplash.com/photos/84h6C0j0jSM) par Filza H.

## Personnaliser

Les vœux proposés (`VOEUX`), les modèles (`MODELES`) et la signature (`SIGNATURE`) se trouvent au début du script. Si l'adresse du site change, modifier aussi les balises `og:url` et `og:image`.

## Publier

Settings > Pages > Deploy from a branch > `main` / `(root)`.
