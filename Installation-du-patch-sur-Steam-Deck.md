Le patch fonctionne avec le Steam Deck, mais il y a quelques étapes à réaliser:

1. Lancer le [mode desktop](https://help.steampowered.com/fr/faqs/view/671A-4453-E8D2-323C) du Steam Deck.
2. Installer [Wine](https://www.winehq.org/) via le gestionnaire d'application (Discover).
3. Télécharger la [dernière version du patch](https://github.com/Noxalus/KHFM-VF-Patch/releases/latest) (vous pouvez installer et utiliser Firefox pour cela) et l'extraire dans un dossier.
4. Double cliquer sur le fichier `KHFM-VF-Patch.exe`, cela devrait l'exécuter en passant par Wine (si ce n'est pas le cas, vous pouvez lancer un terminal dans le dossier et taper la commande `wine KHFM-VF-Patch.exe`)
5. Si c'est la première fois que vous lancez le patch, vous risquez d'avoir un message d'erreur car .NET n'est pas installé par défaut. Il vous proposera alors de l'installer, vous pouvez cliquer sur "Yes" ou bien le télécharger via [ce lien](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-8.0.6-windows-x86-installer).

<p align="center">
    <img src="https://github.com/Noxalus/KHFM-VF-Patch/assets/1321964/a105bdae-e67a-448f-882c-dba3f63dc0e3" />
</p>

6. Une fois .NET téléchargé, vous pouvez le lancer via Wine (en double cliquant sur le .exe ou bien en le faisant via un terminal).
7. Quand l'installation de .NET est terminé, vous pouvez relancer le patch et suivre les instructions jusqu'au bout ! 🎉 

Par défaut, le patch va essayer de trouver le dossier d'installation du jeu tout seul, mais si par hasard il ne le trouve pas, vous aurez cette fenêtre:

<p align="center">
    <img src="https://github.com/Noxalus/KHFM-VF-Patch/assets/1321964/2854a0de-6397-45ff-b7b6-bb771f36aada" />
</p>

Pas de panique, il vous suffira alors d'indiquer où se trouve l'installation de votre jeu. Pour cela, le plus simple est de cliquer sur le bouton "Parcourir les fichiers locaux du jeu" depuis Steam:

<p align="center">
    <img src="https://github.com/Noxalus/KHFM-VF-Patch/assets/1321964/9d1ed8e8-d183-429e-8708-57effa5e4a21" />
</p>

Puis de copier l'adresse du dossier qui vient de s'ouvrir et de le coller dans la fenêtre du patch. Si vous faîtes cela, pensez bien à remplacer tous les `/` par des `\` parce que Wine ne semble pas apprécier qu'il y ait des `/` dans les chemins 🤔 