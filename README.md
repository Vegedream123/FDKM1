# FDKM – Boutique de boissons (prototype)

Prototype mobile d'abord d'une boutique de produits de grande consommation (boissons), livrée dans plusieurs pays d'Afrique.

## Lancer
Ouvrir `index.html` dans un navigateur. Aucun outil à installer.

## Mettre en ligne avec GitHub Pages
1. Pousser ces fichiers sur un dépôt GitHub.
2. Dépôt > Settings > Pages > Branch : `main`, dossier `/ (root)`.
3. Le site est disponible à l'adresse indiquée par GitHub.

## Structure du code (dans `index.html`)
- DONNÉES : produits, pays et tarifs de livraison, codes promo, niveaux (en haut du script).
- ÉCRANS : un objet `V` avec une fonction par écran.
- ÉTAT et ACTIONS : objet `S` et fonction `act`.

## Endroits à brancher
Chercher `BRANCHER ICI` dans le code : base de données, comptes (mots de passe hachés), paiement MTN MoMo / Orange Money.

## PWA (installation sur téléphone)
Fichiers : `manifest.webmanifest`, `sw.js`, icônes. Une fois le site en ligne en HTTPS (GitHub Pages), ouvrir le lien sur le téléphone puis « Ajouter à l'écran d'accueil ».

## Espace admin
Le premier compte créé voit « Ouvrir l'espace admin » dans l'onglet Compte : aperçu, commandes, produits (prix et stock), livraison par pays, codes promo, clients, journal d'activité.
Attention : dans ce prototype, tout est local au navigateur. En production, le rôle admin doit être vérifié côté serveur (BRANCHER ICI).

## Dépôt (solde FDKM)
Bouton animé « Dépôt » dans Accueil et Compte → écran : montant, montants rapides, méthode par pays, PAYER, assistance, instructions, historique. Le solde sert uniquement à payer des commandes (option « Solde FDKM » dans le panier) : ni retrait, ni transfert. Paiement simulé : chercher `BRANCHER ICI` (action `dpay`).

## Reste à faire
- Vraies photos produits (champ images).
- Vraie base de données et vrai paiement.
