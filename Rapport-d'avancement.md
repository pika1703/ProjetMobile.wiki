# Rapport d'avancement 4/11 : 

Pour l'instant, il reste tout à faire, seul la structure de l'application est en cours de développement c'est-à-dire : 
- Page d'accueil
- Page bilan
- Fonctionnalité d'ajout de dépense

## Accueil

### A Faire
- Solde du mois
- Dépenses du mois
- Liste des dernières dépenses
- Bouton pour accéder à la liste complète des dépenses
- Objectif d'épargne (barre de chargement)
- Graphique de répartition des dépenses du mois (pas sûr, encore à voir)

### Terminé


## Bilan

### A Faire
- $ épargnés au total
- objectifs atteints (à voir)
- Courbe de dépenses selon les mois (à voir)
- Courbe d'économie selon les mois (à voir)

### Terminé

## Ajout d'une dépense

### A Faire
- Bouton + d'ajout de dépense
- Pop Up avec montant, catégorie, Nom et Date à entrer
- Enregistrement de la dépense
- Maj de toutes les variables associées (solde du mois, dépenses du mois, ajout à la liste des dépenses...)

### Terminé

# Rapport d'avancement 11/11 : 

L'enregistrement des dépenses est fonctionnel et la page d'accueil est quasi complète. La page "Bilan" reste à faire. L'incrustation de graphique est un succès malgré la difficulté à l'afficher correctement.

## Accueil

### A Faire
- Solde du mois
- Objectif d'épargne (barre de chargement)

### Terminé
- Dépenses du mois
- Liste des dernières dépenses
- Bouton pour accéder à la liste complète des dépenses
- Graphique de répartition des dépenses du mois (pas sûr, encore à voir) → finalement un succès

## Bilan

### A Faire
- $ épargnés au total
- objectifs atteints (à voir)
- Courbe de dépenses selon les mois (à voir)
- Courbe d'économie selon les mois (à voir)

### Terminé

## Ajout d'une dépense

### A Faire
- Maj de toutes les variables associées (solde du mois, dépenses du mois, ajout à la liste des dépenses...)

### Terminé
- Bouton + d'ajout de dépense
- Pop Up avec montant, catégorie, Nom et Date à entrer
- Enregistrement de la dépense

# Rapport d'avancement 24/11 : 

Le choix du budget du mois sur la page d'accueil est maintenant implémenté et son solde restant est indiqué juste en dessous. Autrement, un fix a été fait sur les dates des objets Expense stockés dans la BDD. Le but est de pouvoir afficher correctement les dépenses de la plus récente à la plus ancienne.

## FIX
Les dates stockées dans la BDD sont maintenant au format ISO (yyyy-MM-dd) pour faciliter l'affichage des dépenses par date décroissante via une requête SQL. De plus, certains bouts de code ont été adaptés de manière à toujours afficher les dates au format français (jj/MM/aaaa) dans l'appli pour garder l'expérience utilisateur.

## Accueil

### A Faire
- Objectif d'épargne (barre de chargement) → pas certain de le faire 

### Terminé
- **Solde du mois**
- Dépenses du mois
- Liste des dernières dépenses
- Bouton pour accéder à la liste complète des dépenses
- Graphique de répartition des dépenses du mois (pas sûr, encore à voir)

## Remarque

Les autres catégories n'ont pas évolué depuis le dernier rapport. De ce fait, je me permets de ne pas les indiquer.