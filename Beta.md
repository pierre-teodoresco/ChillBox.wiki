## Environnement de test

#### Physique
* Lenovo Tab P11 (2nd Gen)
* Android 13
* 11.5"

#### Émulateur
* Google Pixel 8
* Android 15
* 6.2"

## Rapport d'avancement

#### Ce qui a été fait
* Mise à jour du Home Screen avec l'intégration d'un carousel pour choisir un widget.
* Refactoring de la code base pour utiliser l'architecture ViewModel.
* Passage d'une application à plusieurs activity à une seule activity avec un changement de screen.
* Custom Slider pour remplacer les sliders par défaut de Compose.
* Minuteur pomodoro avec timer personnalisable.
* Jeu de color picker.
* Son d'ambiance.
* Bug fix du back button qui faisait crasher l'application si l'utilisateur appuyait plusieurs fois rapidement dessus.

#### Ce qu'il reste à faire
* Infinite scroller de video d'animaux mignons.
* Moderniser le Home Screen.
* Changer la police
* Changer les couleurs
* Dark theme
* Splash screen au démarrage.
* Changer l'icône de l'application par le logo de Chillbox.
* Retour haptique sur les boutons.
* Dans la Lofi Radio faire en sorte que la musique reprenne là où elle s'est arrêté quand l'utilisateur quitte l'écran.

## Modifications
Concernant les fonctionnalités, nous avons choisi de ne pas poursuivre le développement d'un forum. Nous avons aussi modifié le Home Screen pour le rendre plus moderne.

Le reste des modifications concernent la code base avec un refactoring conséquent pour permettre de scale plus facilement l'application et garder une architecture cohérente.

## Scénario et questions

### Scénario
Nous aimerions que l'utilisateur commence par explorer le menu principal. Ensuite, il pourrait essayer les différents widgets. Il est important qu'on laisse une totale liberté à l'utilisateur pour vérifier si notre design est intuitif. Si un utilisateur reste trop longtemps sur un widget, il faut que nous l'orientons vers un autre widget pour lui faire explorer tous les widgets.

### Questions
* Est-ce que tu t'es senti perdu en parcourant l'application ?
* Si tu pouvais rajouter un widget, lequel ?
* Lequel des widgets actuels as-tu préféré utiliser ?
* Quelle fonctionnalité ou widget as-tu trouvé le plus difficile à comprendre ou à utiliser ? Pourquoi ?
* As-tu rencontré des bugs ou des problèmes techniques en utilisant l'application ? Si oui, lesquels ?
