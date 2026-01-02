# Projet : Gestionnaire de Contacts en Ligne de Commande (CLI)

## 1. Description Générale

Le projet consiste à développer une application en console (.NET) permettant à un utilisateur de gérer une liste de contacts personnels. L'application doit offrir des fonctionnalités de base pour créer, afficher, rechercher et supprimer des contacts. Toutes les données seront stockées de manière persistante dans une base de données locale **SQLite**, garantissant que les informations ne sont pas perdues à la fermeture de l'application.

Ce projet vise à mettre en pratique les compétences fondamentales du développement d'applications .NET, notamment la structuration du code, la programmation orientée objet et l'accès aux données via ADO.NET.

**Environnement Technique :**
*   **Langage :** C#
*   **Plateforme :** .NET 8 (ou supérieur)
*   **Base de Données :** SQLite (via un fichier local `contacts.db`)
*   **Accès aux Données :** ADO.NET avec le fournisseur `Microsoft.Data.Sqlite`

---

## 2. Liste des Fonctionnalités

L'application doit fournir à l'utilisateur un menu interactif offrant les options suivantes :

1.  **Lister tous les contacts :** Afficher la liste complète des contacts enregistrés avec leurs informations principales (ID, Nom, Email, Téléphone).
2.  **Ajouter un nouveau contact :** Permettre à l'utilisateur de saisir les informations d'un nouveau contact (Nom, Email, Téléphone) et de l'enregistrer dans la base de données.
3.  **Rechercher un contact :** Permettre à l'utilisateur de saisir un terme de recherche (une partie du nom) et d'afficher tous les contacts correspondants.
4.  **Supprimer un contact :** Permettre à l'utilisateur de supprimer un contact en spécifiant son ID unique.
5.  **Quitter l'application :** Terminer le programme proprement.

---

## 3. Diagramme de Cas d'Utilisation

Ce diagramme illustre les interactions possibles entre l'utilisateur et le système.

```plantuml
@startuml
!theme plain
left to right direction

actor Utilisateur

rectangle "Gestionnaire de Contacts" {
  Utilisateur -- (Lister les contacts)
  Utilisateur -- (Ajouter un contact)
  Utilisateur -- (Rechercher un contact)
  Utilisateur -- (Supprimer un contact)
  Utilisateur -- (Quitter l'application)
}
@enduml
```

---

## 4. Modèle de Données et Diagramme de Classe

La base de données contiendra une seule table, `Contacts`, qui sera représentée dans le code C# par une classe `Contact`.

**Structure de la table `Contacts` :**
*   `Id` (INTEGER, Primary Key, Auto-increment) : Identifiant unique du contact.
*   `Name` (TEXT, NOT NULL) : Nom complet du contact.
*   `Email` (TEXT, NULL) : Adresse e-mail du contact (optionnelle).
*   `PhoneNumber` (TEXT, NULL) : Numéro de téléphone du contact (optionnel).

**Diagramme de Classe de l'entité `Contact` :**

```plantuml
@startuml
!theme plain
skinparam class {
    BackgroundColor White
    BorderColor #333
    ArrowColor #333
}

class Contact {
  + Id: int { get; set; }
  + Name: string { get; set; }
  + Email: string? { get; set; }
  + PhoneNumber: string? { get; set; }
}
@enduml
```

---

## 5. User Stories et Critères d'Acceptation

### **User Story 1 : Lister les Contacts**

**En tant qu'** utilisateur, **je veux** pouvoir afficher la liste de tous mes contacts **afin de** voir rapidement qui est dans mon carnet d'adresses.

*   **Critères d'Acceptation :**
    1.  Quand je sélectionne l'option "Lister tous les contacts", le système doit afficher chaque contact sur une nouvelle ligne.
    2.  Chaque ligne doit afficher au minimum l'ID et le nom du contact.
    3.  Si un contact n'a pas d'email ou de numéro de téléphone, un texte de remplacement (ex: "N/A") doit être affiché.
    4.  Si le carnet d'adresses est vide, un message clair (ex: "Aucun contact trouvé.") doit être affiché.

*   **Critères de Test (Given/When/Then) :**
    *   **Scénario 1 : La base de données contient des contacts.**
        *   **Given** (Étant donné) que des contacts existent dans la base de données.
        *   **When** (Quand) je choisis l'option "1. Lister tous les contacts".
        *   **Then** (Alors) une liste formatée de tous les contacts s'affiche à l'écran.
    *   **Scénario 2 : La base de données est vide.**
        *   **Given** (Étant donné) qu'il n'y a aucun contact dans la base de données.
        *   **When** (Quand) je choisis l'option "1. Lister tous les contacts".
        *   **Then** (Alors) le message "Aucun contact trouvé." s'affiche.

### **User Story 2 : Ajouter un Contact**

**En tant qu'** utilisateur, **je veux** pouvoir ajouter un nouveau contact avec son nom, son email et son numéro de téléphone **afin de** pouvoir enrichir mon carnet d'adresses.

*   **Critères d'Acceptation :**
    1.  Quand je sélectionne l'option "Ajouter un contact", le système doit me demander de saisir le nom, l'email et le téléphone.
    2.  Le nom est un champ obligatoire ; l'application doit afficher un message d'erreur si je le laisse vide.
    3.  L'email et le téléphone sont des champs optionnels.
    4.  Après la saisie, un nouveau contact doit être créé dans la base de données.
    5.  Un message de confirmation (ex: "Contact ajouté avec succès !") doit être affiché.

*   **Critères de Test (Given/When/Then) :**
    *   **Scénario 1 : Ajout d'un contact complet.**
        *   **Given** (Étant donné) que je suis sur le menu principal.
        *   **When** (Quand) je choisis l'option "2. Ajouter un contact" et que je saisis un nom, un email et un téléphone valides.
        *   **Then** (Alors) le message "Contact ajouté avec succès !" s'affiche, et le nouveau contact est visible lorsque je liste les contacts.
    *   **Scénario 2 : Ajout d'un contact sans nom.**
        *   **Given** (Étant donné) que je suis sur le menu d'ajout.
        *   **When** (Quand) je ne saisis pas de nom et que je valide.
        *   **Then** (Alors) le message "Le nom ne peut pas être vide." s'affiche et aucun contact n'est ajouté.

### **User Story 3 : Rechercher un Contact**

**En tant qu'** utilisateur, **je veux** pouvoir rechercher un contact par son nom **afin de** retrouver rapidement ses informations sans avoir à parcourir toute la liste.

*   **Critères d'Acceptation :**
    1.  Quand je sélectionne l'option "Rechercher un contact", le système doit me demander de saisir un terme de recherche.
    2.  Le système doit afficher la liste de tous les contacts dont le nom contient (partiellement ou entièrement) le terme de recherche.
    3.  La recherche ne doit pas être sensible à la casse (rechercher "ali" doit trouver "Alice").
    4.  Si aucun contact ne correspond, un message clair doit être affiché.

*   **Critères de Test (Given/When/Then) :**
    *   **Scénario 1 : Recherche avec des résultats.**
        *   **Given** (Étant donné) qu'un contact nommé "Alice Martin" existe.
        *   **When** (Quand) je choisis l'option de recherche et que je saisis "lice".
        *   **Then** (Alors) le contact "Alice Martin" est affiché dans les résultats.
    *   **Scénario 2 : Recherche sans résultat.**
        *   **Given** (Étant donné) qu'aucun contact ne s'appelle "Zorro".
        *   **When** (Quand) je recherche le terme "Zorro".
        *   **Then** (Alors) le message "Aucun contact correspondant trouvé." s'affiche.

### **User Story 4 : Supprimer un Contact**

**En tant qu'** utilisateur, **je veux** pouvoir supprimer un contact **afin de** garder mon carnet d'adresses à jour.

*   **Critères d'Acceptation :**
    1.  Quand je sélectionne l'option "Supprimer un contact", le système doit me demander de saisir l'ID du contact à supprimer.
    2.  Si l'ID correspond à un contact existant, ce dernier doit être définitivement supprimé de la base de données.
    3.  Un message de confirmation doit être affiché après l'opération.
    4.  Si l'ID saisi n'est pas un nombre valide, un message d'erreur doit être affiché.

*   **Critères de Test (Given/When/Then) :**
    *   **Scénario 1 : Suppression d'un contact existant.**
        *   **Given** (Étant donné) qu'un contact avec l'ID 5 existe.
        *   **When** (Quand) je choisis l'option de suppression et que je saisis l'ID 5.
        *   **Then** (Alors) le contact avec l'ID 5 n'apparaît plus dans la liste des contacts.