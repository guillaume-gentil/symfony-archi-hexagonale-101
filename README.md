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
  - on va créer une interface (qui s'apparente à un _port_)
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
  - ex: une classe va dire "moi qui suis spécialisé dans le stockage de donnée, je suis capable de me brancher sur ce port et d'en respecter le contrat"
