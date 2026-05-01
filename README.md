# READ ME

Création et modification d'une app symfony suivant le modèle d'architecture hexagoanle (port/adapters).

- @video_tuto : https://www.youtube.com/watch?v=rjqE3B7nrJk
- @repo : https://github.com/blanc-frederic/demo-hexa

## Set-up de l'architecture Symfony (3 étapes)

La _transformation_ d'une webapp Symfony standard vers une infra pensée _hexagonal_ se fait très simplement en 3 étapes.


1. mettre à jour l'auto-load
    - `composer.json`

2. déplacer le Kernel Symfony et relier la config
    - `src/Infrastructure/Symfony/Kernel.php`
    - `bin/console`
    - `public/index.php`
    - `.env.test`

3. mettre à jour les liens des services
    - `config/services/yml`


## Règles strict de travail

> Note: l'architecture hexagonale peut aussi s'appeler : _port_ / _adaptater_


__Domain__ (_Le Métier_)

---
- Aucune dépendance externe
  - rien de ce qui est dans l'Infra ne doit être utilisé (y compris le framework)
  - on aura donc que du code PHP pur
  - on peut toutefois s'autoriser des extensions PHP (des extensions qui _devraient_ faire partie du langage)

- Organisation métier
  - le vocabulaire utilisé __DOIT__ être celui du métier (ultra spécifique) en opposition à l'Infra
  - ex: si mon métier est vendeur de vélos, je ne parle pas de "data" mais de "vélos"

- Interface pour chaque besoin
  - on va créer une interface (qui s'apparente à un _port_, on parle aussi de _Contract_/_Contrat_)
  - ex: je fais une modificaiton sur un produit vendu sur mon e-commerce, j'ai besoin d'enregistrer ces modifications => le Domain ne s'occupe pas de l'enregitrement, il ne fait que déclarer une interface qui dit "j'ai besoin d'enregistrer un produit". Le choix technique de la sauvegarde (dans un fichier, une DB,...) ne concerne pas le Domain

- Tests 100% coverage
  - non négociable
  - le Domain c'est la valeure ajoutée, ce qui rapporte de l'argent à l'entreprise qui se lance dans la création d'une application. Il faut donc que ce soit 100% sécurisé. C'est ce que doit permettre une couverture du code à 100%.


__Infrastructure__ (_La Technique_)

---
- Organisation technique
  - on retrouve dans l'Infra que des termes techniques en opposition au Domain
  - on aura par exemple des "Controllers", "Commands", "Doctrine",...

- Implémenter interfaces
  - on va créer une classe (qui s'apparente à un _adaptater_)
  - ex: une classe va dire "moi qui suis spécialisé dans le stockage de donnée, je suis capable de me brancher sur ce port et d'en respecter le _Contract_"


### Architecture avancée

Au cours du développement, l'infrastructure va s'étoffer : Symfony, Doctrine,...

Et parfois, il va falloir créer une classe dans l'Infra Doctrine qui utilise Symfony.

Il est strictement __interdit d'avoir des dépendances entre les contextes__. Ils peuvent communiquer entre eux par le biais d'interface.

Grâce à cette contrainte, il sera possible de changer Doctrine par un autre ORM en un claquement de doigt.


```ini
src
├── Domain
├── Infrastructure
│   ├── Symfony
│   ├── Doctrine
│   └── ...
```


### Architecture avec des contextes multiples

Dans le cas d'une application avec des contextes multiples,

```ini
src
├── Context 1
│   ├── Domain
│   └── Infrastructure
├── Context 2
│   ├── Domain
│   └── Infrastructure
├── Context ...
│   ├── Domain
│   └── Infrastructure
└── Shared
    └── Infrastructure
        └── Symfony
            └── Kernel.php
```

Dans ce cas, il est strictement __interdit d'avoir des dépendances entre les contextes__. Ils peuvent communiquer entre eux par le biais :

- d'une API pour une communication synchrone
- d'un Event (message bus et non <s>event dispatcher</s>) pour une communication asynchrone

### Architecture avec surcouche applicative

Dans le cas d'une très grosse application, il est possible d'ajouter une _surcouche_ "Application" qui va venir _protéger_ le _Domain_.

Cette _surcouche_ ou _proxy_, permet de sécuriser les dépendances de l'Infra vers le Domain, et ainsi modifier le code du Domain sans se soucier de l'utilisation qui en est fait par l'Infra.

```ini
src
├── Application
├── Domain
├── Infrastructure
│   ├── Symfony
│   ├── Doctrine
│   └── ...
```


## Contrôle du respect des règles

Afin de s'assurer que l'on ne fait pas de dépendances interdites (Domain -> Infra), on peut utiliser la librairie [deptrac](https://deptrac.github.io/deptrac/), qui permet de lever des erreurs avant de commit/push.

Il est possible d'automatiser ce traitement dans une CI/CD.
