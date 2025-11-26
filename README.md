# BoutiqueDiayma2025
Nom du projet: Diayma
Chemin relatif: P2FixAnAppDotNetCode\Diayma.csproj
SDK Version: netcoreapp2.0

## Bugs Identifiés

### Bug 1: Framework obsolète et vulnérable
- **Description:** Le projet cible `netcoreapp2.0`, qui est une version de .NET Core hors support, et utilise des packages (`Microsoft.AspNetCore.All 2.0.6`, `Microsoft.NETCore.App 2.0.0`) avec des vulnérabilités connues.
- **Impact:** Risques de bugs d'exécution et de failles de sécurité dues à l'utilisation d'un framework et de dépendances obsolètes.
- **Correction proposée:** Migrer le projet vers un framework .NET supporté (par exemple, `net6.0` ou `net8.0`) et mettre à jour toutes les dépendances vers des versions sécurisées et à jour.

### Bug 2: Calcul incorrect du montant total du panier
- **Description:** La méthode `GetTotalValue()` dans `Cart.cs` calcule le total des articles en additionnant les prix des produits sans tenir compte de la quantité de chaque article dans la ligne du panier.
- **Impact:** Le montant total affiché et traité pour les commandes est incorrect si des articles ont une quantité supérieure à un, entraînant des pertes financières et des données de commande erronées.
- **Correction proposée:** Modifier la méthode `GetTotalValue()` pour multiplier le prix de chaque produit par sa quantité: `return GetCartLineList().Sum(l => l.Product.Price * l.Quantity);`.

## Analyse du Flux d'Exécution au Démarrage

Cette section détaille la séquence des appels visités lors du débogage avant l'affichage de la page d'accueil avec la liste des produits.

### Contexte du Débogage
Des points d'arrêt ont été placés aux emplacements suivants :
- `Startup.cs` (ligne 20)
- `ProductController.cs` (ligne 15)
- `CartSummaryViewComponent.cs` (ligne 12)
- `OrderController.cs` (ligne 17)
- `CartController.cs` (ligne 15)

### Séquence des Appels

1.  **`Startup.cs` - `ConfigureServices(IServiceCollection services)`**
    *   **Namespace :** `Diayma`
    *   **Classe :** `Startup`
    *   **Méthode :** `ConfigureServices`
    *   **Moment :** Ce point d'arrêt est atteint **une seule fois** au tout début du lancement de l'application. Le framework .NET appelle cette méthode pour configurer les services qui seront utilisés par l'application via l'injection de dépendances. C'est la première étape de la configuration de l'application.

2.  **`ProductController.cs` - `Index()`**
    *   **Namespace :** `Diayma.Controllers`
    *   **Classe :** `ProductController`
    *   **Méthode :** `Index`
    *   **Moment :** Ce point d'arrêt est atteint après le démarrage, lorsqu'une requête HTTP est faite vers la route correspondant à l'affichage des produits (typiquement la page d'accueil). Ce contrôleur est le point d'entrée pour gérer la requête web. Il est responsable de coordonner la récupération des données des produits et de les passer à la vue.

3.  **`CartSummaryViewComponent.cs` - `Invoke()`**
    *   **Namespace :** `Diayma.Components`
    *   **Classe :** `CartSummaryViewComponent`
    *   **Méthode :** `Invoke`
    *   **Moment :** Ce point d'arrêt est atteint pendant la phase de rendu de la vue retournée par le `ProductController`. Les View Components sont utilisés pour générer des fragments d'interface utilisateur réutilisables (comme un résumé de panier). Le moteur de rendu Razor exécute cette méthode pour insérer le HTML du panier dans la page finale (souvent via le layout `_Layout.cshtml`).

### Points d'Arrêt Non Atteints

-   **`CartController`** et **`OrderController`** : Ces contrôleurs ne sont pas sollicités pour l'affichage initial de la liste des produits. Leurs points d'arrêt ne seraient atteints que si l'utilisateur interagissait avec les fonctionnalités d'ajout au panier ou de passage de commande.

### Outil de Débogage Recommandé

Pour suivre cette séquence et inspecter le code à l'intérieur des méthodes appelées, le mode **"Pas à pas principal" (Step Into - F11)** est le plus adapté. Il permet de "plonger" dans les appels de méthode (par exemple, appeler un service depuis le contrôleur) pour une analyse détaillée du flux d'exécution.

## Lien vers l'executable
https://drive.google.com/drive/folders/1ANCSy7p_0futN-FI4YExcjXDC7uBPQx0?usp=drive_link