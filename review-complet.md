# REVIEW

## 1. Introduction

La performance d'une application web est cruciale pour offrir une expérience utilisateur optimale. Des temps de chargement rapides et une navigation fluide sont essentiels pour maintenir l'engagement des utilisateurs et réduire le taux de rebond. En effet, le propriétaire du site web en est le parfait exemple, car après avoir réécrit le site web, il a constaté une baisse significative du nombre de visiteurs et des ventes. Cela peut être attribué à des problèmes de performance qui ont un impact direct sur l'expérience utilisateur.

De plus, son VPS n'a que 2 cœurs et 2 Go de RAM. Chaque requête inutile (SQL ou HTTP) consomme une ressource rare. Avec quelques visiteurs simultanés, le serveur peut rapidement devenir surchargé.

La performance a aussi un impact sur le référencement : Google utilise les Core Web Vitals (LCP, INP, CLS) dans son classement. Une page lente descend dans les résultats de recherche et reçoit donc encore moins de visiteurs.

C'est pourquoi il est important d'identifier les problèmes de performance et de mettre en place des solutions pour les résoudre. Dans ce rapport, nous allons examiner les problèmes de performance du site web et proposer des recommandations pour améliorer la vitesse de chargement et l'expérience utilisateur globale.

## 2. Hypothèse

En premier lieu, nous allons lancer Lighthouse sur la page d'accueil du site web pour identifier les problèmes de performance. Lighthouse est un outil disponible sur Chrome DevTools qui permet d'analyser les performances, l'accessibilité et les bonnes pratiques d'une application web. Il fournit des recommandations pour améliorer la vitesse de chargement et l'expérience utilisateur.

[Lighthouse Screenshots](./assets/lighthouse.png)

On peut constater que le score de performance est de 54/100, ce qui est relativement faible. Cela indique qu'il y a des problèmes de performance qui doivent être résolus pour améliorer l'expérience utilisateur.

### Hypothèse 1 : Problèmes de performance liés aux images

En consultant le site web, j'ai remarqué que les images des produits mettaient beaucoup de temps à se charger. Dès qu'elles ne sont plus dans le viewport, elles sont rechargées. Les images sont donc chargées, en même temps et à chaque fois qu'elles sont visibles, ce qui ralentit le temps de chargement.

Aussi, j'ai remarqué les images ont une grande résolution (par exemple pour la première image : 3729 × 5612 px), ce qui peut ralentir le temps de chargement. Il serait intéressant de vérifier si les images sont optimisées pour le web et si elles sont servies dans un format approprié.

### Hypothèse 2 : Problèmes de cache du navigateur

Avec la première hypothèse, on peut se demander si le problème de performance peut être lié à un problème de cache du navigateur. Si les images ne sont pas correctement mises en cache, cela peut entraîner des temps de chargement plus longs et une expérience utilisateur médiocre.

Lorsqu'on navigue sur le site web, on peut constater que les images sont rechargées à chaque fois qu'on rafraîchit la page. Cela peut être dû à un problème de configuration du serveur ou à une mauvaise gestion des en-têtes HTTP.

### Hypothèse 3 : Beaucoup de requêtes SQL

Sur le Symfony Profiler, on peut constater qu'il y a beaucoup de requêtes vers la base de données pour charger la page d'accueil : 164 requêtes. Cela peut entraîner des temps de chargement plus longs et une expérience utilisateur médiocre. Il serait intéressant de vérifier si le code est optimisé pour réduire le nombre de requêtes nécessaires pour charger la page d'accueil.

[Voir le screenshot](./assets/http-requests.png)

En regardant le contrôleur [CarouselController](./app/src/Controller/CarouselController.php), on voit que les méthodes `find()` et `findBy()` sont appelées dans deux boucles imbriquées, ce qui crée un problème de type N+1. On peut aussi se demander si la colonne utilisée pour la jointure (`modeles_files.modeles_id`) possède un index.

### Hypothèse 4 : Les images passent par Symfony

L'application tourne en mode `dev` (il n'y a pas de fichier `.env`, Symfony utilise donc `.env.dist` avec `APP_ENV=dev`). Dans ce mode, AssetMapper sert chaque image en démarrant Symfony, au lieu de laisser le serveur web envoyer un simple fichier. En plus, le serveur utilisé est `php -S`, le serveur intégré de PHP, qui ne traite qu'**une seule requête à la fois**. Les 121 images passent donc les unes après les autres dans PHP.

## 3. Tests et mesures

Pour tester les hypothèses, nous allons effectuer des mesures de performance sur la page d'accueil du site web. Nous allons utiliser des outils tels que Lighthouse, Chrome DevTools, psql et Symfony Profiler pour mesurer le temps de chargement, le poids des images et le nombre de requêtes HTTP.

### Tests et mesures pour l'hypothèse 1 et 2

Si on s'attarde aux requetes HTTP, sur 130 requêtes, 122 sont des images. Elles font au total 736 Mo, ce qui est très lourd. [Voir le screenshot](./assets/image-request-http.png)

On remarque aussi sur ce screenshot que la colonne « Type » indique `text/html` pour toutes les images : le serveur annonce un mauvais type de fichier.

Voici un tableau récapitulatif des mesures concernant les images sur la page d'accueil du site web :

| Mesure                              | Valeur                                        |
| ----------------------------------- | --------------------------------------------- |
| Images dans la page                 | 121                                           |
| Poids total des images téléchargées | 736 Mo                                        |
| Images de plus de 1 Mo              | 83                                            |
| Images de plus de 5 Mo              | 60                                            |
| Plus grosse image                   | 19,3 Mo                                       |
| Image LCP                           | 3729×5612 px, 1,87 Mo, affichée en 516×640 px |
| Images en `loading="lazy"`          | Aucune                                        |

Dans le rapport Lighthouse, on peut voir que les images sont identifiées comme un problème de performance, l'élément LCP est une image. Elle met 671.4 s à se charger. Cela signifie que l'image est le principal élément visible pour l'utilisateur et qu'elle doit être chargée rapidement pour offrir une bonne expérience utilisateur. [Voir le screenshot Lighthouse LCP](./assets/image-lcp.png)

Si on observe le temps de chargement de l'image, on constate que le téléchargement de l'image ne prend que 90 ms mais le « délai de rendu de l'élément » est de 9 010 ms. Le cache ne suffit donc pas à régler le problème : l'image est trop grosse, même une fois téléchargée.

De plus, aucune image n'est chargée en lazy loading, ce qui signifie que toutes les images sont chargées en même temps, même celles qui ne sont pas visibles à l'écran.
Sur une connexion à 9 Mbit/s, télécharger 736 Mo prend environ 10 minutes. La page ne finit jamais de charger pour un visiteur réel.

L'hypothèse 1 est confirmée.

Pour le cache (hypothèse 2), on revient sur le screenshot de l'onglet Network. Dans la colonne « Size », toutes les images indiquent `(disk cache)` : elles sont donc bien gardées en cache par le navigateur. [Voir le screenshot](./assets/image-request-http.png)

Le rechargement observé ne vient donc pas d'un manque de cache, mais de la taille des images : même lues depuis le cache, le navigateur doit décoder à nouveau des photos de plus de 20 millions de pixels, ce qui prend du temps (voir le délai de rendu de 9 010 ms plus haut). L'hypothèse 2 est donc une conséquence de l'hypothèse 1.

### Tests et mesures pour l'hypothèse 3

Le Symfony Profiler confirme le problème, on voit 164 requêtes SQL pour afficher une seule page, mais seulement 4 requêtes sont différentes. [Voir le screenshot](./assets/http-requests.png)

En groupant les requêtes identiques dans le profiler, on voit d'où elles viennent : 121 requêtes sur `directus_files` (une par image), 21 sur `modeles` et 21 sur `modeles_files` (une par guitare), plus 1 sur `galaxy`. C'est bien un N+1. [Voir le screenshot](./assets/sql-n-plus-1.png)

La timeline du profiler montre que le contrôleur prend 107 ms sur les 154 ms de la page. [Voir le screenshot](./assets/profiler-performance.png)

| Mesure                               | Valeur                                          |
| ------------------------------------ | ----------------------------------------------- |
| Requêtes SQL                         | 164 (4 différentes)                             |
| Temps SQL (profiler)                 | entre 27 et 40 ms selon les essais              |
| Index sur `modeles_files.modeles_id` | aucun (seules les clés primaires sont indexées) |

Sur un VPS de 2 cœurs, 164 allers-retours vers la base de données coûtent cher dès que plusieurs visiteurs arrivent en même temps. L'hypothèse 3 est confirmée.

### Tests et mesures pour l'hypothèse 4

Dans l'onglet Network, la colonne « Type » indique `text/html` pour toutes les images au lieu de `jpeg`. Cela montre qu'elles ne sont pas envoyées comme de simples fichiers par le serveur web, mais générées par PHP via Symfony. [Voir le screenshot](./assets/image-request-http.png)

Comme le serveur `php -S` ne traite qu'une requête à la fois, la page HTML et les 121 images font la queue dans un seul processus PHP. L'hypothèse 4 est confirmée.
