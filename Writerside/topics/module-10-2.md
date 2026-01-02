# Module 10 : Architecture Logicielle et Design Patterns

## Partie 2 : Pour aller plus loin – Principes SOLID et Architecture N-Tiers

### Objectifs pédagogiques
*   Appliquer les principes **SOLID** (S, O et D) pour un code robuste.
*   Comprendre et structurer une application en **Architecture N-Tiers**.
*   Séparer les préoccupations (**SoC**) entre l'interface, la logique et les données.
*   Organiser un projet en bibliothèques de classes (.dll) professionnelles.

---

### Pourquoi est-ce utile ?

Imaginez que vous construisez un gratte-ciel. Si vous mélangez le béton, l'électricité et la plomberie dans un seul et même conduit emmêlé, la moindre fuite d'eau provoquera un court-circuit et fera s'effondrer le bâtiment.

En informatique, c'est ce qu'on appelle le "code spaghetti". Les principes **SOLID** et l'**Architecture N-Tiers** sont les plans de l'architecte qui permettent de séparer chaque métier. Si vous voulez changer le carrelage (l'interface), vous ne devriez pas avoir à toucher aux fondations (la base de données). C'est ce qui différencie un développeur amateur d'un Concepteur Développeur d'Application professionnel.

---

### 1. Les principes SOLID (S, O, D)

#### L'analogie du couteau suisse vs le set de cuisine
Un couteau suisse fait tout, mais il fait tout moyennement. Si la lame de scie casse, vous perdez aussi vos ciseaux le temps de la réparation. Un grand chef préfère un set de couteaux : un couteau à pain, un couteau à viande, un économe. Chaque outil a une **responsabilité unique**.

#### La notion
*   **S (Single Responsibility)** : Une classe ne doit avoir qu'une seule raison de changer. Elle ne doit faire qu'une seule chose.
*   **O (Open/Closed)** : Votre code doit être ouvert à l'extension (on peut ajouter des fonctionnalités) mais fermé à la modification (on ne touche pas au code qui marche déjà).
*   **D (Dependency Inversion)** : Dépendre des abstractions (interfaces), pas des implémentations concrètes (classes).

#### Exemple concret (S - Responsabilité Unique)

```c#
// MAUVAIS : Cette classe gère le calcul ET l'affichage
public class Invoice 
{
    public void CalculateTotal() { /* ... */ }
    public void PrintInvoice() { Console.WriteLine("Facture..."); }
}

// BIEN : On sépare les rôles
public class InvoiceCalculator 
{
    public decimal Calculate(InvoiceData data) { return 100; }
}

public class InvoicePrinter 
{
    public void Print(InvoiceData data) { /* ... */ }
}
```

#### Exercice 1 : Appliquer le principe "O"
Vous avez une classe `AreaCalculator` qui calcule l'aire de carrés. Modifiez le design (utilisez une interface `IShape`) pour qu'on puisse ajouter des cercles ou des triangles sans jamais modifier la classe `AreaCalculator`.

#### Correction exercice 1 {collapsible='true'}
```c#
public interface IShape
{
    double GetArea();
}

public class Square : IShape
{
    public double Side { get; set; }
    public double GetArea() => Side * Side;
}

public class Circle : IShape
{
    public double Radius { get; set; }
    public double GetArea() => Math.PI * Radius * Radius;
}

// Cette classe est "Fermée à la modification"
// On peut ajouter 100 formes sans la toucher !
public class AreaCalculator
{
    public double TotalArea(List<IShape> shapes)
    {
        double area = 0;
        foreach (var shape in shapes) area += shape.GetArea();
        return area;
    }
}
```

---

### 2. L'Architecture N-Tiers (ou en Couches)

#### L'analogie du restaurant étoilé
Dans un restaurant, il y a trois zones distinctes :
1.  **La Salle (Presentation Layer)** : Où le client interagit avec le menu.
2.  **Le Passe (Business Layer)** : Où le chef vérifie que la commande est valide et coordonne la cuisson.
3.  **Le Garde-manger (Data Layer)** : Où les ingrédients sont stockés et récupérés.
    Le client ne rentre jamais dans le garde-manger !

#### La notion {id="la-notion_1"}
On découpe la solution technique en plusieurs projets (Class Libraries) :
*   **MyApp.Models** : Les objets simples (POCO).
*   **MyApp.Data** : Les Repositories (accès aux fichiers/BDD).
*   **MyApp.Business** : Les Services (calculs, règles de gestion).
*   **MyApp.Console** : L'interface utilisateur.

#### Diagramme d'Architecture N-Tiers

```plantuml
@startuml
package "Interface (UI)" {
  [ConsoleApp]
}
package "Métier (BLL)" {
  [BusinessLogic]
}
package "Données (DAL)" {
  [DataRepository]
}

[ConsoleApp] --> [BusinessLogic] : appelle
[BusinessLogic] --> [DataRepository] : utilise
@enduml
```

---

### TP : Le Système de Gestion de Bibliothèque Professionnel

#### Énoncé
Vous allez structurer une application de bibliothèque respectant les principes SOLID et l'architecture en couches.

**Étapes :**
1.  **DAL (Data Access Layer)** : Créez une interface `IBookRepository` et une implémentation `JsonBookRepository` qui gère la persistance.
2.  **BLL (Business Logic Layer)** : Créez un `LibraryService`. Ce service doit vérifier une règle métier : "On ne peut pas ajouter un livre s'il existe déjà un livre avec le même titre".
3.  **UI (User Interface)** : Créez un programme console qui demande un titre à l'utilisateur et utilise le service pour l'ajouter.
4.  **SOLID** : Assurez-vous que le service utilise l'injection de dépendances pour son repository.

#### Correction du TP {collapsible='true'}

<tabs>
<tab title="DAL">

```c#
public class Book { public string Title { get; set; } }

public interface IBookRepository
{
    List<Book> GetAll();
    void Save(Book book);
}

public class FakeBookRepository : IBookRepository
{
    private List<Book> _db = new List<Book>();
    public List<Book> GetAll() => _db;
    public void Save(Book book) => _db.Add(book);
}
```

</tab>
<tab title="BLL">

```c#
public class LibraryService
{
    private readonly IBookRepository _repository;

    public LibraryService(IBookRepository repository)
    {
        _repository = repository;
    }

    public bool AddNewBook(string title)
    {
        // Règle métier
        var books = _repository.GetAll();
        if (books.Any(b => b.Title == title)) return false;

        _repository.Save(new Book { Title = title });
        return true;
    }
}
```

</tab>
<tab title="UI">

```c#
class Program
{
    static void Main()
    {
        // Assemblage (DI manuelle)
        var repo = new FakeBookRepository();
        var service = new LibraryService(repo);

        Console.WriteLine("Titre du livre ?");
        string title = Console.ReadLine();

        if (service.AddNewBook(title))
            Console.WriteLine("Livre ajouté !");
        else
            Console.WriteLine("Erreur : doublon détecté.");
    }
}
```

</tab>
</tabs>

---

### Auto-évaluation

**Questions ouvertes :**
1. Expliquez avec vos propres mots le principe de Responsabilité Unique (S).
2. Dans une architecture N-Tiers, pourquoi la couche UI ne doit-elle pas parler directement à la couche Data ?

**QCM :**
1. Que signifie le "O" dans SOLID ?
    - a) Objets et Classes.
    - b) Organisation des fichiers.
    - c) Ouvert à l'extension, fermé à la modification.
2. Dans quelle couche place-t-on généralement les calculs de taxes ou les validations de droits ?
    - a) Business Logic Layer (BLL).
    - b) Data Access Layer (DAL).
    - c) Presentation Layer (UI).
3. Le principe d'Inversion de Dépendance (D) suggère de :
    - a) Ne jamais utiliser de classes.
    - b) Inverser l'ordre des méthodes dans le code.
    - c) Dépendre des interfaces plutôt que des classes concrètes.

---

### Conclusion
Félicitations ! Vous avez terminé ce parcours sur l'architecture logicielle. Vous ne vous contentez plus de "coder", vous "concevez". En appliquant SOLID et l'architecture N-Tiers, vous garantissez que vos applications pourront grandir sans devenir un cauchemar de maintenance. Vous parlez désormais le même langage que les architectes logiciels seniors.

**Pistes pour aller plus loin :**
*   Explorez l'**Architecture Hexagonale** (ou Ports & Adapters) pour encore plus d'isolation.
*   Étudiez le **Domain Driven Design (DDD)** pour gérer des logiques métier très complexes.

---

### Suggestions de projets

*   **Application de Quizz multi-projets (Intermédiaire) :** Un moteur de quizz où les questions sont dans une DLL, la logique de score dans une autre et l'interface dans une troisième.
    *   *Piste technique :* Création d'une solution avec 3 projets "Class Library" et 1 projet "Console".
*   **Système de Gestion de Stock (Avancé) :** Une application complète avec Repository JSON, Service de validation (stock minimum, alertes) et interface console soignée.
    *   *Piste technique :* Appliquer strictement SOLID et l'Architecture N-Tiers.



