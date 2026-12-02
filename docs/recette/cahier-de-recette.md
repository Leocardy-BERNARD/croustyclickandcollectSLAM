# Cahier de recette

> Un **test de recette** se fait à la main, dans le navigateur, comme le ferait un client.
> On écrit à l'avance ce qu'on fait et ce qu'on doit voir, puis on note le résultat.
> À compléter à chaque sprint : on ajoute des lignes, on ne supprime jamais les anciennes.
> Avant chaque fin de sprint, on **rejoue tous les tests** : si un test qui passait ne passe
> plus, c'est une **régression** à corriger en priorité.

| N° | Sprint | Ce que je fais | Ce que je dois voir | Résultat (date, OK / KO) |
|---|---|---|---|---|
| 1 | 1 | J'ouvre la page d'accueil | « ✔ Base de données connectée : 9 produits trouvés » | 02/12/2026 — OK |
| 2 | 1 | Je clique sur « La carte » | 9 produits, avec leur prix au format 9,00 € | 02/12/2026 — OK |
| 3 | 2 | J'ouvre « Nos restaurants » | Les 3 restaurants s'affichent avec leur statut d'ouverture selon l'heure | 02/12/2026 — OK |
| 4 | 2 | J'ouvre les pages légales (Mentions légales, Confidentialité, CGV) | Les pages s'affichent sans « [À compléter] » | 02/12/2026 — OK |
| 5 | 3 | Je choisis le restaurant République, ajoute 2 crousty classiques (2 sauces différentes) et 1 soda dans le panier | 3 lignes dans le panier et un total de 20,50 € | 02/12/2026 — OK |
| 6 | 3 | Je clique sur « Retirer » sur la ligne du soda | Le soda disparaît et le total passe à 18,00 € | 02/12/2026 — OK |
| 7 | 3 | J'essaie d'ajouter un 11e article au panier | L'ajout est refusé et un message d'erreur s'affiche (maximum 10 articles) | 02/12/2026 — OK |
