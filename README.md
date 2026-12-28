# RETRO ARCADE

Catalogue web de jeux Game Boy, conçu pour GitHub Pages et les navigateurs mobiles et de bureau.

## Ajouter un jeu

1. Ajoute dans `roms/` un fichier `.gb` que tu as le droit de distribuer.
2. Dans `index.html`, ajoute une carte avec un bouton `play('nom-exact.gb')`.
3. Le nom doit correspondre exactement au fichier placé dans `roms/`. Le lecteur vérifie la présence du fichier avant de charger EmulatorJS.
4. Envoie les changements sur `main`. GitHub Actions publiera le site.

Aucune ROM n’est incluse actuellement. Ajoute uniquement des fichiers que tu es autorisé à distribuer. Les sauvegardes EmulatorJS, si disponibles pour le jeu et le navigateur, restent locales à l’appareil et au navigateur.
