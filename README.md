# LE BAOBAB — site version simple

Site du restaurant **LE BAOBAB** (Douala, Cameroun), en **HTML + CSS + JavaScript** seulement.
Aucun outil à installer, aucune commande à taper.

## Voir le site

Ouvre le fichier `index.html` dans un navigateur (double-clic).
Ou, si le dépôt est publié sur GitHub Pages, ouvre l'adresse du site.

## Les fichiers

```
├── index.html    Le contenu : accueil, carte, réservation, espace personnel
├── style.css     L'apparence : couleurs, grilles, photos, écran de téléphone
├── app.js        Le panier, les commandes, la connexion, le stock
└── images/       Les photos du restaurant (non retouchées)
```

Les trois fichiers sont commentés en français, partie par partie, pour une personne débutante.

## Ce que fait le site

- **Accueil** : présentation du restaurant.
- **La carte** : filtre par catégorie, prix, stock, ajout au panier, total.
- **Commander** : le stock diminue, le panier se vide, un numéro de commande apparaît.
- **Réservation** : formulaire, puis ticket de confirmation.
- **Espace personnel** : connexion, liste des commandes, liste des réservations, et stock (gérant seulement).

## Comptes du personnel

| Rôle | Nom | Identifiant |
| --- | --- | --- |
| Gérant | `MBOM ALPHONSE` | `GERANT2026` |
| Employé | `NGONO SYLVIE` | `EMPLOYE2026` |

Ces comptes ne sont **pas affichés** sur le site. Ils sont écrits dans `app.js` (constante `PERSONNEL`).

Un message d'erreur de connexion reste toujours neutre : « Identifiants incorrects. ».
Il ne dit jamais si le nom existe ou si l'identifiant est faux.

## Les données

Pas de serveur, pas de base de données. Les commandes, réservations et le stock sont enregistrés dans le navigateur du visiteur (`localStorage`, clé `baobab.simple.v1`).

Vider les données du navigateur efface tout sur cet appareil.

## Les photos

Les trois photos du restaurant sont gardées telles quelles, sans rognage :
- `images/brochettes.jpg` → Brochettes de bœuf (Entrées) ;
- `images/poulet-dg.jpg` → Poulet DG (Plats) ;
- `images/bissap.jpg` → Jus de bissap (Desserts et Boissons).

## Pour aller plus loin

- Ajouter un plat : copie un bloc dans `PLATS` (fichier `app.js`), puis change l'`id`, le nom, le prix et le stock.
- Changer un prix : modifie la valeur `prix` du plat.
- Changer les couleurs : modifie les variables du bloc `:root` en haut de `style.css`.
