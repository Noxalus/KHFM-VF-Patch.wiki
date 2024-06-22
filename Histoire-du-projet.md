# Histoire du projet

## Les débuts

Pendant plusieurs années, j'ai régulièrement fait la recherche `Kingdom Hearts PC` / `Kingdom Hearts Steam` dans un moteur de recherche en espérant tomber sur un résultat, mais sans grand succès. 

Depuis que Square Enix a sorti en 2013 la version Final Mix remasterisée pour PS3 intitulée *Kingdom Hearts HD 1.5 Remix* (incluant *Kingdom Hearts Final Mix* mais aussi *Re:Chain of Memories*), un espoir c'est fait sentir, mais toujours pas d'annonce pour une éventuelle version PC. 

Plus tard, en 2017, Square Enix décide cette fois de sortir la même version de Kingdom Hearts Final Mix HD dans une compilation sur PS4 cette fois nommée *Kingdom Hearts HD 1.5 + 2.5 Remix*, toujours pas de nouvelle d'une version PC.

En 2019 sort Kingdom Hearts III presque 10 ans après son annonce, remettant un peu les projecteurs sur la série.

C'est seulement 2 ans plus tard qu'on apprend que Square Enix prévoit de sortir le jeu sur l'Epic Game Store pour le **30 mars 2021**! 🎉 

## La déception

Personnellement, Kingdom Hearts a beau être un jeu l'un de mes jeux favoris sur PS2, et un jeu de mon enfance, j'ai toujours refusé de le faire avec les voix anglaises. En effet, que cela soit sur PS3 ou sur PS4, le remake n'a jamais conservé ses voix localisées et ne propose que de l'anglais (ou du japonais).

J'avais beau avoir un peu d'espoir car la grogne des joueurs était forte, Square Enix ne nous a pas non plus proposé de voix française pour cette version PC à la grande déception d'une grande partie des joueurs.

## La contestation

L'incompréhension était totale, qu'est-ce qui finalement empêchait Square Enix de reprendre les voix qu'ils ont utilisés à l'époque ? Il y a bien eu des histoires de perte de code source du jeu d'origine, mais n'importe qui aujourd'hui, à partir d'un ISO du jeu PS2 devrait être capable d'en extraire les voix et donc potentiellement de remplacer celles de la version PC.

On a eu connaissance de la sortie du jeu avant qu'il ne sorte, ce qui m'a permis de commencer à réfléchir à comment est-ce que l'on pourrait retrouver les voix françaises sur la version PC. 

## GovanifY

Pour être honnête, n'ayant jamais créé de mod pour un jeu, j'espérais vraiment que quelqu'un s'occuperait de faire cela à ma place. C'est comme cela que je suis tombé sur [GovanifY](https://govanify.com), un français qui a travaillé sur un patch pour retrouver les voix françaises de Kingdom Hearts (1 et 2) pour la version Final Mix sortie sur PS3. Il a développé pas mal d'outils pour exploiter les fichiers du jeu et avait donc une excellente connaissance de l'architecture globale. J'ai donc imaginé qu'il serait peut-être tenté de porter sur travail sur la version PC et je me suis empressé de lui poser la question [ici](https://github.com/GovanifY/KH1FM_Toolkit/issues/1). Malheureusement, il ne prévoyait pas de continuer à travailler sur Kingdom Hearts:

![image](https://user-images.githubusercontent.com/1321964/153478286-c9c25a95-0f02-46bd-9476-82db28243167.png)

Dès la sortie du jeu, je me suis empressé d'aller voir la façon dont sont stockés les données, pour constater qu'il s'agissait d'un ensemble de gros fichier avec un coup `.pkg`/`.hed` et plusieurs fichiers par jeu:

![image](https://user-images.githubusercontent.com/1321964/153478874-58381b6c-e748-456c-9fc9-dc5f092bc041.png)

J'ai posté un nouveau message pour GovanifY lui demandant si c'était des extensions qui lui parlaient, mais ce n'était pas le cas. En revanche il m'a redirigé vers une communauté dont j'ignorais l'existence et qui est certainement celle avec le plus de connaissance sur le jeu, ainsi que celle sans qui rien de tout cela ne serait certainement arrivé à terme, ou du moins pas à la même vitesse, à savoir [**OpenKH**](https://openkh.dev).

## OpenKH

## Comprendre le format HED

## Recherche des MD5

[Lien](https://docs.google.com/spreadsheets/d/1vGLI4VkkOh621eBuMYKcKPbXDXXAmU7N2udRuHTN4GI/edit#gid=0)

## Comprendre le format PKG

## Patcher (repack PKG)

## Format SCD

[Lien](https://docs.google.com/spreadsheets/d/10eMBRFG1dAbAdOBqI38CY6TKn_c3_Hic7X83B73OJj8/edit#gid=0)

![image](https://user-images.githubusercontent.com/1321964/153729073-594a2dad-9e3a-4d32-b5cb-6aa08c6b9742.png)

## WAV ADPCM

## Ordre des sons

[Lien](https://docs.google.com/spreadsheets/d/1YuBxWBGwgQ845ZISUHFH-WeCFgvJIJsgpNhJx2_nnwM/edit#gid=0)

![image](https://user-images.githubusercontent.com/1321964/153467944-955aa8ee-bf5d-438a-b784-f14907cb8886.png)
