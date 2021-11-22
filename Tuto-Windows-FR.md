# Tutoriel Windows FR
Tutoriel initié dans la discussion Deallabs https://www.dealabs.com/comments/permalink/35331777 : 

***

- il faut installer WSL, ça permet de faire tourner des outils Linux depuis Windows. `studio-pack-generator` utilise d'autres programmes pour générer les sons et les images des menus, augmenter le son des histoires (entre autre). Pour installer WSL, il faut suivre la doc de Microsoft : https://docs.microsoft.com/fr-fr/windows/wsl/install
- il faut ouvrir un terminal/console, par exemple en cliquant sur le bouton démarrer et taper `powershell` puis appuyer sur la touche Entrée.
- une fenêtre sombre apparait, c'est là-dedans que tu peux taper des commandes.
- il faut installer les fameux outils en tapant : `wsl sudo apt update` puis Entrée, et une fois que cette commande est finie, taper `wsl sudo apt install -y ffmpeg libttspico-utils imagemagick` et Entrée.
- il faut télécharger et dézipper `studio-pack-generator`
- là il faut lancer `studio-pack-generator` avec des "instructions". Par exemple, tu peux attraper le fichier `studio-pack-generator-x86_64-windows.exe` et le déposer sur la fenêtre "PowerShell", le chemin complet vers le fichier apparait. Il faut ajouter un espace et ensuite, l'adresse vers un flux RSS d'un podcast comme `http://radiofrance-podcast.net/podcast09/rss_19721.xml`, appuyer enfin sur Entrée.
- Si ça se passe bien, le programme commence le téléchargement et va générer le zip au bout de quelques minutes. Le fichier va être généré dans le dossier "en cours" de la console, on le voit avant le `>`, par défaut, c'est le dossier de l'utilisateur, dans `C:\Users`.

Ça donne qq chose comme ça avant d'appuyer sur Entrée :
![](https://static-pepper.dealabs.com/comments/raw/141TW/35334747_1/re/1024x1024/qt/80/35334747_1.jpg)

Pour d'autres podcasts, il faut faire la même manip "là il faut lancer studio-pack-generator" en changeant l'adresse du podcast.
Pour un pack "perso", il faut avoir préparé un dossier avec la bonne structure, et mettre le chemin vers ce dossier à la place de l'adresse du podcast, par exemple en glissant-deposant le dossier sur la fenêtre de la console :

![](https://static-pepper.dealabs.com/comments/raw/PpXhM/35334747_1/re/1024x1024/qt/80/35334747_1.jpg)


***
Complété par gayel49 : 
Pour essayer de compléter ce tuto avec ma petite expérience de ce logiciel, je dézippe studio-pack-generator dans un dossier, puis je crée mes sous-dossiers contenant les mp3 dans un sous-dossiers "Choisis ton histoire" par exemple. Dans l'explorateur windows, je me rends dans ce dossier `studio-pack-generator-x86_64-windows`, en dans la barre d'adresses, je remplace le chemin `C:\Users\<USER>\Downloads\studio-pack-generator-x86_64-windows` par `cmd` et touche "Entrée" pour valider.

![](https://static-pepper.dealabs.com/comments/raw/pSkoj/35335209_1/fs/1090x545/qt/80/35335209_1.jpg)

La console se lance et il faut saisir le nom de l'exécutable, suivi du nom du dossier contenant les histoires (ou URL du flux RSS), entre guillemets.

![](https://static-pepper.dealabs.com/comments/raw/Yx6bh/35335209_1/fs/1090x545/qt/80/35335209_1.jpg)

Astuce : dans la console `cmd`, tapez "s", puis touche "Tabulation" et Windows complètera tout seul le nom de l'exécutable. Si un dossier d'histoires commence aussi par "s", tapez sur Tabulation plusieurs fois pour arriver au nom de l'exécutable.
A la fin de l'exécution du code, vous devez voir apparaître un fichier zip dans ce dossier, copiez-le simplement dans le répertoire `C:\Users\<votre nom d'utilisateur>\.studio\library`, et lancez Studio.
On peut lancer la commande studio-pack et regénérer autant de fois qu'on veut le zip, si l'on souhaite par exemple modifier les fichiers d'images avec un logiciel de retouche pour y mettre la couverture du livre. Pour cela, vous retournez dans le dossier de mp3, et vous trouverez des fichiers "PNG" correspondant aux vignettes d'images générées par studio-pack. Modifiez-les avec photofiltre ou autre et enregistrez le PNG en l'écrasant (attention à garder les dimensions 320x240px).


Pour revenir à la procédure d'installation, j'ai dû installer sur mon PC, après WSL, les utilitaires ffpmeg, imagemagick et picotts avec ces lignes de commandes :

```
wsl sudo apt update
wsl sudo apt install -y ffmpeg libttspico-utils imagemagick
```
A lancer dans la fenêtre powershell après l'install de WSL.
