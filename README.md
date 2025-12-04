
# Activité d'apprentissage : Découverte des méthodes JavaScript

## **Mission : Le Carnet du Développeur**

### **Scénario**
Vous êtes un nouvel développeur dans une startup tech. Votre mentor vous a confié un **carnet d'apprentissage** à remplir pour maîtriser les méthodes JavaScript essentielles. Chaque méthode est un nouvel outil dans votre boîte à outils !

----------

##  **PHASE 1 : L'EXPLORATION (Travail individuel - 1 semaine)**

### **Votre matériel :** Le Carnet des Méthodes (à remplir)

Pour **chaque méthode**, répondez dans votre carnet :

#### **Fiche Méthode #__** (exemple pour `.filter()`)

// ==============================
// MÉTHODE : [Nom de la méthode]
// ==============================

//  **1. MA DÉFINITION PERSONNELLE**
// (Écris avec tes propres mots)

//  **2. PARAMÈTRES ACCEPTÉS**
// Qu'est-ce que je peux mettre entre les parenthèses ?

//  **3. CE QU'ELLE RETOURNE**
// Qu'est-ce qu'elle me donne en retour ?

//  **4. QUAND L'UTILISER ?**
// Dans quelles situations cette méthode est utile ?

//  **5. CE QU'ELLE NE FAIT PAS**
// Les erreurs à éviter

----------

##  **CHALLENGE 1 : Les 3 Visages d'une Méthode**

Pour chaque méthode, trouve **3 utilisations différentes** :

### **Exemple pour `.filter()` :**

// SUR UN TABLEAU
const étudiants = [
  { nom: "Alice", note: 15, présent: true },
  { nom: "Bob", note: 8, présent: false },
  { nom: "Charlie", note: 18, présent: true }
];

// Mon code :
const présents = étudiants.filter(étudiant => étudiant.présent);
// Résultat attendu : [{Alice}, {Charlie}]

// SUR UNE STRING
const phrase = "Je suis développeur web";

// Mon code :
const motsLongs = phrase.split(' ').filter(mot => mot.length > 3);
// Résultat attendu : ["suis", "développeur"]

// SUR UN OBJET
const config = { theme: "dark", lang: "fr", notifications: true };

// Mon code :
const configActives = Object.entries(config)
  .filter(([clé, valeur]) => valeur === true)
  .reduce((acc, [clé, valeur]) => ({ ...acc, [clé]: valeur }), {});
// Résultat attendu : {notifications: true}

**Attention !** Certaines méthodes ne fonctionnent pas directement sur les strings ou objets. Trouve des astuces !

----------

## **PHASE 2 : Le Laboratoire**

### **Atelier Pratique - Niveau 1**

// DONNÉES DE DÉPART
const produits = [
  { id: 1, nom: "Ordinateur", prix: 999, catégorie: "électronique", stock: 5 },
  { id: 2, nom: "T-shirt", prix: 25, catégorie: "vêtement", stock: 0 },
  { id: 3, nom: "Livre JS", prix: 35, catégorie: "livre", stock: 12 }
];

//  TES MISSIONS :
// 1. Trouve tous les produits en stock (stock > 0)
// 2. Calcule le prix total de tous les produits
// 3. Crée un tableau des noms de produits en majuscules
// 4. Vérifie si tous les produits coûtent plus de 20€
// 5. Trouve le produit avec l'id 2
// 6. Ajoute un nouveau produit à la fin
// 7. Enlève le premier produit
// 8. Trie les produits par prix (croissant)

### ** Atelier Pratique - Niveau 2 (Expert)**


// SIMULATEUR DE PANIER D'ACHAT
const panier = [];
const catalogue = [
  { id: "A1", nom: "Pomme", prix: 1.5, promo: false },
  { id: "A2", nom: "Banane", prix: 2, promo: true },
  { id: "B1", nom: "Lait", prix: 3.5, promo: false }
];

//  TON DÉFI : Crée ces fonctions
function ajouterAuPanier(idProduit, quantité) {
  //  trouver le produit
  //   l'ajouter au panier
}

function calculerTotal() {
  //    calculer le total
}

function appliquerPromotion() {
  //  appliquer 10% de réduction sur les produits en promo
}

function produitsChers(seuil) {
  //  trouver les produits au-dessus du seuil
}

function viderPanier() {
  //   vider le panier
}
