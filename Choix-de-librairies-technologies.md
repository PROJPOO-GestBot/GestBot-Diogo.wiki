Dans ce projet, plusieurs librairies/technologies ont été soigneusement choisies. Dans cette page Wiki, je ne vais évoquer que celles qui touchent ce dépôt.

- Python 3.10.8<br>
-> Version fonctionnelle sur tout les OS que nous utilisons actuellement dans l'équipe (Windows/MacOS/Linux) suite à des problèmes de stabilité avec Python 3.11<br>
- PyCord<br>
-> Nous choisissons PyCord et non Discord.py car celui-ci est une version moderne et mise à jour de Discord.py avec une communauté et des développeurs extrêmement actifs.<br>
- Wavelink et Lavalink Server<br>
-> Dans notre cas, notre bot intègre une partie de musique. Pour cela, au lieu de téléchargé les musiques puis les jouer, comme les bots le faisaient auparavant, nous utilisons un serveur Lavalink, un serveur audio utilisé par énormément de bot discord dont FredBoat ou encore Dyno. Pour communiquer avec celui, nous utilisons la librairie Wavelink, librairie la plus simple d'utilisation intégrant également la compatibilité avec Spotify.<br>
- JDK 17<br>
-> Pour le serveur Lavalink, il est conseillé d'avoir cette version pour la meilleure compatibilité.