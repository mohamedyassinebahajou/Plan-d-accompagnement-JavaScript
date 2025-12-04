
# Plan d'accompagnement pour méthodes JavaScript

## Synthèse technique des méthodes

### 1. **Méthodes de Recherche**

-   **filter()**
-   **find()** 
-   **findIndex()** 
-   **indexOf()**
-   **includes()** 
-   **some()**  
-   **every()** 
    

### 2. **Méthodes de Transformation**

-   **map()** 
    
-   **reduce()** 
    
-   **forEach()**
    
-   **sort()** 
    
-   **slice()** 
    
-   **splice()** 
    
-   **join()** 
    
-   **split()** 
    

### 3. **Méthodes de Manipulation de Tableau**

-   **push()**
    
-   **pop()**
    
-   **shift()** 
    
-   **unshift()**
    

### 4. **Boucles et Itérations**

-   **for...of** 
    
-   **for...in** 
    
-   **Set**
    

## Plan pédagogique en 3 étapes

### Étape 1 : Travail autonome (1 semaine)

**Consigne** : Étudier chaque méthode selon cette grille :

1.  **Définition et rôle** : À quoi sert cette méthode ?
    
2.  **Paramètres** : Quels arguments accepte-t-elle ?
    
3.  **Valeur retournée** : Que renvoie-t-elle ?
    
4.  **3 exemples concrets** :
    
    -   Sur un tableau
        
    -   Sur une string
        
    -   Sur un objet (quand applicable)
        

### Étape 2 : Session de validation individuelle (30 min/personne)

**Format** : Validation one-to-one avec démonstration

**Questions types** :

1.  "Peux-tu m'expliquer la différence entre `map()` et `forEach()` ?"
    
2.  "Quand utiliserais-tu `find()` plutôt que `filter()` ?"
    
3.  "Montre-moi comment transformer un tableau d'objets avec `reduce()`"
    
4.  "Comment vérifier si tous les éléments d'un tableau satisfont une condition ?"
    
5.  "Différence entre `slice()` et `splice()` ?"
    

**Exercices pratiques pendant la session** :

// Exemple 1 : À partir de ce tableau, utilise la bonne méthode pour...
const produits = [
  { nom: "Laptop", prix: 1000, stock: 5 },
  { nom: "Phone", prix: 500, stock: 0 },
  { nom: "Tablet", prix: 300, stock: 10 }
];

// 1. Trouver les produits en stock
// 2. Calculer la valeur totale du stock
// 3. Créer un tableau des noms uniquement

### Étape 3 : Défi d'application (Test final)

**Mission** : Créer une fonction de gestion de bibliothèque

javascript

// Données de départ
const livres = [
  { titre: "JS pour débutants", pages: 200, lu: true },
  { titre: "React avancé", pages: 350, lu: false },
  { titre: "Algorithmes", pages: 450, lu: true }
];

// Tâches à accomplir :
// 1. Filtrer les livres non lus
// 2. Calculer le total de pages lues
// 3. Trier par nombre de pages
// 4. Vérifier si tous les livres ont plus de 150 pages
// 5. Créer un résumé statistique
