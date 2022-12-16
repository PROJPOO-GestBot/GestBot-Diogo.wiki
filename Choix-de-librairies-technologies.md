Dans ce projet, plusieurs librairies/technologies ont été soigneusement choisies. Dans cette page Wiki, je ne vais évoquer que celles qui touchent ce dépôt.

- Python 3.10.9<br>
-> Version compatible avec toutes les dépendances de notre projet et également, suite à des problèmes avec Python 3.11 sur les OS Linux, nous avons décidé de partir sur celle-la étant la plus stable sur tout les OS utilisés.<br>
- PyCord v2.3<br>
-> Nous choisissons PyCord et non Discord.py car celui-ci est une version moderne et mise à jour de Discord.py avec une communauté et des développeurs extrêmement actifs et réactifs.<br>
- Wavelink et Lavalink Server<br>
-> Dans notre cas, notre bot intègre une partie de musique. Pour cela, au lieu de téléchargé les musiques puis les jouer, comme les bots le faisaient auparavant, nous utilisons un serveur Lavalink, un serveur audio utilisé par énormément de bot discord dont FredBoat ou encore Dyno et recommandé par PyCord. Pour communiquer avec celui, nous utilisons la librairie Wavelink, librairie la plus simple d'utilisation intégrant également la compatibilité avec Spotify.<br>
- JDK 13<br>
-> Pour le serveur Lavalink, il est conseillé d'avoir cette version pour la meilleure compatibilité ([GitHub Lavalink](https://github.com/freyacodes/Lavalink/blob/3.4/README.md)).