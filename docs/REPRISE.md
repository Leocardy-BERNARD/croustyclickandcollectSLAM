# Note de reprise après le stage

> À remplir **par chaque membre** à la fin du sprint 3 (avant le 11 décembre), puis à relire
> à la première séance après le stage. Elle vous fera gagner du temps au retour.

## Pour relancer le projet

- [x] XAMPP : démarrer MySQL
- [x] `git pull` sur la branche `main`
- [x] `dotnet run --project src/CroustyClickCollect`, puis http://localhost:5000
- [x] L'accueil affiche ✔

## Mon bilan personnel

**Prénom :** Chadi

- Ce que j'ai réalisé dans le projet (numéros de TODO, liens des pull requests) :
  - Sprint 1 : `S1-04 (afficher le prix du produit).
  - Sprint 2 : `S2-01` (affichage des restaurants), `S2-03` (activation des tests des horaires — PR #14), revue et fusion de pull requests.
  - Sprint 3 : `S3-01` (lecture d'un produit par son identifiant — PR #15, `S3-02` mémorisation du restaurant choisi en session PR #17, `S3-03` ajout d'un article au panier avec gestion des doublons et limite à 10 — PR #16), mise à jour du `README.md`
  - Sprint 4 : `S4-02` (Fabriquer le code de retrait) RG8.
  - (captures d'écran) et du cahier de recette `docs/recette/cahier-de-recette.md`, revue et fusion de pull requests.
- Ce que je sais maintenant faire seul : développer des fonctionnalités en C# / ASP.NET Core (services, session, contrôleurs), exécuter et vérifier les tests unitaires (`dotnet test`), gérer les branches, pull requests et tags Git sur GitHub.
- Ce que je n'ai pas encore compris : la persistance complète d'une commande en base de données (Sprint 4) et la lecture détaillée de certains diagrammes UML/classes.
- Ce qui n'est pas terminé et où ça en est (nom de la branche) : finalisation de `docs/REPRISE.md` et vérification finale de la branche `main` (`v1.0`) avant le stage ; suite du projet (commande et suivi) prévue au retour de stage.

---

**Prénom :** Leocardy

* Ce que j'ai réalisé dans le projet :
   * Sprint 1 : Scrum Master du sprint ; création du tableau GitHub Projects, des premières issues et organisation des points de début de séance.
   * Sprint 2 :
      * `S2-02` : règle d'ouverture des restaurants dans `HorairesService.EstOuvert` (ouverture incluse, fermeture exclue) PR #10.
      * `S2-06` : rédaction de la politique de confidentialité (données collectées, finalités, accès, durée de conservation de 3 mois pour les invités, droits RGPD) PR #12.
      * Conception : MCD et MLD de la base à partir de `sql/01-schema.sql` (6 entités, 5 associations et leurs cardinalités), réalisés avec draw.io (`docs/conception/MCD.png`, `docs/conception/MLD.png`) PR #21.
   * Sprint 3 :
      * `S3-04` : calcul du total du panier dans `PanierService.CalculerTotal` (somme de prix unitaire × quantité, en `decimal`) PR #23.
      * `S3-05` : retrait d'une ligne du panier dans `PanierService.Retirer`, avec vérification que la position existe PR #25.
      * Conception : diagramme de classes du dossier `Models` avec 8 classes, composition Commande, LigneCommande, dépendances par identifiant PR #31.
      * Aide à un coéquipier sur `S3-07` (bouton « Retirer » du panier).
   * Sprint 4 :
      * `S4-01` : calcul des créneaux de retrait de 15 minutes dans `CreneauService` au moins 20 minutes après l'heure actuelle et fin au plus tard à la fermeture, (RG3) PR #35.
      * `S4-03` : prix recalculés côté serveur dans `CommandeService.Valider` relecture de chaque produit en base, refus si le produit n'existe plus ou n'est plus actif, (RG5) PR #36.
* Ce que je sais maintenant faire seul :
   * Concevoir un MCD, un MLD et un diagramme de classes, et les justifier.
   * Écrire des règles métier en C# dans la couche Services, conditions, boucles `for`, `foreach` et `while`, listes, `DateTime` et `TimeSpan`.
   * Suivre le processus de l'équipe : issue, branche dédiée, commit, pull request avec `Closes #`, relecture, fusion, puis mise à jour du tableau.
   * Vérifier mon travail avec `dotnet build` et `dotnet test`, et lire un `git diff` pour ne commiter que les bons fichiers.
* Ce que je n'ai pas encore compris :
   * Comment la session garde le panier d'une page à l'autre sérialisation dans `PanierSession`.
   * Comment Dapper transforme le résultat d'une requête SQL en objet C#.
* Ce qui n'est pas terminé et où ça en est:
   * Toutes mes tâches des sprints 1, 2, 3 sont fusionnées sur `main` ; les branches `S4-01-creneaux` et `S4-03-prix-serveur` sont en cours.
---

**Prénom :** Idriss

- Ce que j'ai réalisé dans le projet (numéros de TODO, liens des pull requests) :
  - Sprint 1 : `S1-05` (Ecrire le texte de presentation de l'enseigne) V1.   
  - Sprint 2 : `S2-04` (affichage de l'état d'ouverture des restaurants — PR #19).
  - Sprint 3 : `S3-06` et `S3-08` (panier et tests unitaires du panier — PR #27, PR #29).
- Ce que je sais maintenant faire seul : - Lancer et vérifier les tests unitaires avec `dotnet test`, et lire un test rouge pour savoir quelle valeur était attendue.
  - Activer un test en retirant le `Skip` de `[Fact(Skip = "...")]`.
  - Travailler sur une branche dédiée (une branche par TODO) et ouvrir une pull request avec `Closes #numéro`.
  - Appeler une méthode d'un service statique depuis un contrôleur, et écrire une règle simple dans un service (comparaison avec `ArticlesMaximum` en s'appuyant        sur `CompterArticles`).
- Ce que je n'ai pas encore compris :  Pourquoi un test peut être vert alors que la méthode n'est pas finie (exemple : `CalculerTotal_PanierVide_Donne0` passe        tant que `CalculerTotal` renvoie `0`).
- Ce qui n'est pas terminé et où ça en est (nom de la branche) : finalisation de `docs/REPRISE.md` et vérification finale de la branche `main` (`v1.0`) avant le      stage ; suite du projet (commande et suivi) prévue au retour de stage.

---

**Prénom :** Cindy

- Ce que j'ai réalisé dans le projet (numéros de TODO, liens des pull requests) :
  - Sprint 1 : `S1-02` (Signer le site avec le nom de votre equipe) 
  - Sprint 2 : mentions légales et mise à jour du footer (PR #13).
  - Sprint 3 : `S3-07` (bouton de suppression d'une ligne du panier — PR #28) et avancée sur l'état de commande (PR #26).
  - Ce que je sais maintenant faire seul : modifier des vues Razor (`.cshtml`), relier des actions aux contrôleurs et pousser des modifications via pull request.
- Ce que je n'ai pas encore compris : Rien.
- Ce qui n'est pas terminé et où ça en est (nom de la branche) : tâches du Sprint 3 fusionnées sur `main` ; à relire et compléter si besoin avant le 11 décembre.
