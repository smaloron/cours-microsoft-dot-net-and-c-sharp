# Module 3 : La Programmation Orientée Objet (POO) en C# - L'essentiel

## Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Modéliser** des concepts du monde réel en utilisant des **classes** et des **objets**.
* **Définir** les membres d'une classe : champs, propriétés et méthodes.
* **Appliquer** le principe d'**encapsulation** pour protéger les données de vos objets.
* **Utiliser** les **propriétés** C# pour exposer des données de manière contrôlée.
* **Mettre en œuvre** l'**héritage** pour créer des hiérarchies de classes et réutiliser du code.

## Introduction : De la Recette de Cuisine à l'Usine Modulaire

Imaginez que vous deviez écrire les instructions pour construire une voiture. Une approche serait d'écrire une liste
séquentielle gigantesque : "Prendre une vis, la visser ici. Prendre une tôle, la souder là..." C'est ce qu'on appelle la
programmation procédurale. C'est long, répétitif, et si vous voulez construire une *autre* voiture, vous devez tout
réécrire.

La Programmation Orientée Objet (POO) propose une approche radicalement différente. Au lieu d'une seule grande recette,
vous allez concevoir des **plans** (des **classes**) pour chaque composant : un plan pour un "Moteur", un plan pour
une "Roue", un plan pour un "Châssis". Ensuite, pour construire une voiture, vous allez fabriquer des **exemplaires
concrets** (des **objets**) à partir de ces plans et les assembler.

Ce module vous apprend à devenir un ingénieur logiciel. Vous n'allez plus seulement écrire des instructions, vous allez
concevoir des systèmes modulaires, réutilisables et bien plus faciles à maintenir.

## 1. Les Plans et les Constructions : Classes et Objets

### Le plan de l'architecte et la maison

Qu'est-ce qu'une maison ? Avant qu'elle n'existe, il y a un **plan** sur papier. Ce plan décrit tout : le nombre de
pièces, la position des fenêtres, les matériaux... Le plan n'est pas la maison, c'est l'idée de la maison.
Une **classe** en C#, c'est ce plan. C'est un modèle qui définit les caractéristiques (**champs** et **propriétés**) et
les comportements (**méthodes**) d'un certain type de "chose".

Une fois que le maçon utilise ce plan pour construire une vraie maison en briques et en ciment, il crée un **objet**. Un
objet est une **instance** concrète d'une classe. Vous pouvez construire de nombreuses maisons (objets) à partir du même
plan (classe), et chaque maison peut avoir des caractéristiques différentes (une couleur de porte bleue, une autre
rouge).

```c#
using System;

// C'est le PLAN. La classe définit le concept de 'Voiture'.
public class Car
{
    // 1. Les Champs (Fields) : des variables internes à la classe.
    // Par convention, on les nomme souvent avec un '_' pour les
    // distinguer et on les garde 'private'.
    private string _color;
    private int _currentSpeed;

    // 2. Le Constructeur : une méthode spéciale appelée lors de la
    // création d'un objet ('new Car(...)').
    // Il sert à initialiser l'objet.
    public Car(string initialColor)
    {
        _color = initialColor;
        _currentSpeed = 0; // Une voiture est à l'arrêt au début.
        Console.WriteLine($"Une voiture de couleur {_color} a été créée !");
    }

    // 3. Les Méthodes : les actions que l'objet peut effectuer.
    public void Accelerate(int amount)
    {
        _currentSpeed += amount;
        Console.WriteLine($"La voiture accélère. Vitesse: {_currentSpeed} km/h");
    }

    public void DisplayInfo()
    {
        Console.WriteLine($"-- Info Voiture --\nCouleur: {_color}\nVitesse: {_currentSpeed} km/h");
    }
}

class Program
{
    static void Main(string[] args)
    {
        // On crée des CONSTRUCTIONS (objets) à partir du plan (classe).
        // 'myBlueCar' est une instance de la classe Car.
        Car myBlueCar = new Car("bleue");
        
        // 'anotherCar' est une autre instance, indépendante.
        Car anotherCar = new Car("rouge");

        // On interagit avec les objets en appelant leurs méthodes.
        myBlueCar.Accelerate(50);
        myBlueCar.DisplayInfo();

        anotherCar.Accelerate(20);
        anotherCar.DisplayInfo();
    }
}
```

```plantuml
@startuml
!theme plain
skinparam class {
    BackgroundColor White
    BorderColor #333
    ArrowColor #333
}

class Car {
    - _color: string
    - _currentSpeed: int
    + Car(initialColor: string)
    + Accelerate(amount: int): void
    + DisplayInfo(): void
}

class Program {
    + {static} Main(args: string[]): void
}

Program ..> Car : <<instancie>>
@enduml
```

### Exercice 1 : Créer une classe `Person`

Créez une classe `Person`.

1. Elle doit avoir deux champs privés : `_name` (string) et `_age` (int).
2. Créez un constructeur qui accepte un nom et un âge pour initialiser ces champs.
3. Créez une méthode `Introduce()` qui affiche dans la console un message comme : "Bonjour, je m'appelle [nom] et
   j'ai [âge] ans."
4. Dans `Main`, créez au moins deux objets `Person` différents et appelez leur méthode `Introduce()`.

### Correction exercice 1 {collapsible='true'}

```c#
using System;

// 1. Définition de la classe Person
public class Person
{
    // 1. Champs privés
    private string _name;
    private int _age;

    // 2. Constructeur
    public Person(string name, int age)
    {
        // Le mot-clé 'this' fait référence à l'instance actuelle
        // de l'objet. Il permet de lever l'ambiguïté entre le
        // champ '_name' et le paramètre 'name'.
        this._name = name;
        this._age = age;
    }

    // 3. Méthode
    public void Introduce()
    {
        Console.WriteLine(
            $"Bonjour, je m'appelle {this._name} et j'ai {this._age} ans."
        );
    }
}

class Program
{
    static void Main(string[] args)
    {
        // 4. Création et utilisation des objets
        Person alice = new Person("Alice", 30);
        Person bob = new Person("Bob", 25);

        alice.Introduce();
        bob.Introduce();
    }
}
```

---

## 2. Le Principe du "Besoin de Savoir" : L'Encapsulation

### Le tableau de bord de votre voiture

Quand vous conduisez, vous utilisez un volant, des pédales et un levier de vitesse. Vous n'avez pas besoin d'ouvrir le
capot et de manipuler directement les pistons ou l'injection de carburant. Le constructeur a **encapsulé** la complexité
du moteur derrière une interface simple et sûre.

L'**encapsulation** est l'un des quatre piliers de la POO. Elle consiste à :

1. **Regrouper** les données (champs) et les méthodes qui opèrent sur ces données au sein d'une même classe. (Nous
   l'avons déjà fait !)
2. **Cacher** les détails d'implémentation et les données sensibles (`private`), et n'exposer qu'une interface
   publique (`public`) pour interagir avec l'objet.

Cela protège les données. Imaginez que le champ `_currentSpeed` de notre voiture soit `public`. N'importe qui pourrait
écrire `myCar._currentSpeed = -500;`, ce qui n'a aucun sens. L'encapsulation nous permet de contrôler l'accès et de
valider les modifications.

### Les Propriétés : la voie royale en C#

Pour permettre un accès contrôlé aux champs privés, on utilise des **Propriétés**. Une propriété ressemble à un champ
public de l'extérieur, mais elle est en réalité une paire de méthodes spéciales : `get` (pour lire la valeur) et `set` (
pour écrire une valeur).

<tip title="Comparaison avec Java">
C'est une différence majeure avec Java ! En Java, vous créeriez des méthodes `getColor()` et `setColor()`. En C#, les propriétés offrent une syntaxe beaucoup plus propre et concise, tout en étant tout aussi puissantes.
</tip>

```c#
public class BankAccount
{
    // Champ privé qui stocke la donnée réelle.
    private double _balance;

    // Propriété publique 'Balance' qui encapsule le champ '_balance'.
    public double Balance
    {
        // L'accesseur 'get' retourne la valeur du champ privé.
        get { return _balance; }
        
        // L'accesseur 'set' reçoit la nouvelle valeur dans un
        // mot-clé implicite : 'value'.
        private set 
        {
            // On peut ajouter de la logique de validation !
            if (value < 0)
            {
                Console.WriteLine("Le solde ne peut pas être négatif !");
            }
            else
            {
                _balance = value;
            }
        }
    }

    public BankAccount(double initialDeposit)
    {
        // On utilise la propriété même à l'intérieur de la classe
        // pour bénéficier de la logique de validation.
        Balance = initialDeposit;
    }

    public void Deposit(double amount)
    {
        if (amount > 0)
        {
            Balance += amount; // Utilise le 'set' de la propriété
        }
    }
}

class Program
{
    static void Main(string[] args)
    {
        BankAccount myAccount = new BankAccount(100);

        // On lit la valeur via l'accesseur 'get'
        Console.WriteLine($"Solde initial : {myAccount.Balance}");

        // On ne peut pas modifier directement le solde de l'extérieur
        // car le 'set' est privé !
        // myAccount.Balance = 500; // Erreur de compilation !

        myAccount.Deposit(50);
        Console.WriteLine($"Nouveau solde : {myAccount.Balance}");
    }
}
```

```plantuml
@startuml
!theme plain
skinparam class {
    BackgroundColor White
    BorderColor #333
    ArrowColor #333
}

class BankAccount {
    - _balance: double
    + Balance: double { get; private set; }
    + BankAccount(initialDeposit: double)
    + Deposit(amount: double): void
}
@enduml
```

### Exercice 2 : Encapsuler la classe `Person`

Reprenez la classe `Person` de l'exercice précédent.

1. Transformez les champs `_name` et `_age` en propriétés publiques `Name` et `Age` avec des accesseurs `get`.
2. Le `set` de la propriété `Age` doit être `public`, mais il doit empêcher l'assignation d'un âge négatif. Si on tente
   de le faire, il doit afficher un message d'erreur et ne pas modifier la valeur.
3. Le `set` de la propriété `Name` peut être `public` sans validation particulière.
4. Adaptez le constructeur et la méthode `Introduce` pour utiliser les nouvelles propriétés.

### Correction exercice 2 {collapsible='true'}

```c#
using System;

public class Person
{
    // On garde un champ privé pour l'âge pour stocker la donnée.
    private int _age;

    // Propriété auto-implémentée pour le nom. C'est un raccourci
    // quand il n'y a pas de logique personnalisée. Le compilateur
    // crée un champ privé invisible pour nous.
    public string Name { get; set; }

    public int Age
    {
        get { return _age; }
        set
        {
            if (value >= 0)
            {
                _age = value;
            }
            else
            {
                Console.WriteLine("L'âge ne peut pas être négatif !");
            }
        }
    }

    public Person(string name, int age)
    {
        // On utilise les propriétés dans le constructeur.
        Name = name;
        Age = age;
    }

    public void Introduce()
    {
        Console.WriteLine(
            $"Bonjour, je m'appelle {Name} et j'ai {Age} ans."
        );
    }
}

class Program
{
    static void Main(string[] args)
    {
        Person person = new Person("Claire", 28);
        person.Introduce();

        Console.WriteLine("\nTentative de modification de l'âge...");
        person.Age = 30; // Valide
        person.Introduce();

        person.Age = -5; // Invalide
        person.Introduce(); // L'âge n'a pas changé
    }
}
```

---

## 3. Construire sur l'Existant : L'Héritage

### Les véhicules : du général au particulier

Imaginez que vous deviez modéliser les véhicules. Un "Véhicule" a une vitesse et une couleur. Une "Voiture" est un type
de véhicule, mais elle a en plus un nombre de portes. Un "Camion" est aussi un véhicule, mais il a une capacité de
chargement.

Plutôt que de tout redéfinir à chaque fois, l'**héritage** nous permet de dire qu'une classe **dérive** d'une autre. La
classe "enfant" (ou dérivée) **hérite** de toutes les propriétés et méthodes publiques de la classe "parent" (ou de
base).

C'est le principe de "est un(e)". Une `Voiture` **est un** `Véhicule`.

```c#
using System;

// Classe de BASE (Parent)
public class Vehicle
{
public int Speed { get; protected set; } // protected: visible par la classe et ses enfants

    public Vehicle()
    {
        Speed = 0;
        Console.WriteLine("Un véhicule est construit.");
    }

    public void Accelerate()
    {
        Speed += 10;
    }

}

// Classe DÉRIVÉE (Enfant)
// La syntaxe ':' indique que Car hérite de Vehicle.
public class Car : Vehicle
{
public int NumberOfDoors { get; set; }

    // Le constructeur de l'enfant doit appeler celui du parent.
    // On utilise le mot-clé 'base()' pour cela.
    public Car(int doors) : base()
    {
        NumberOfDoors = doors;
        Console.WriteLine("...et c'est une voiture !");
    }

}

class Program
{
static void Main(string[] args)
{
Car myCar = new Car(4);

        // 'Accelerate' est une méthode héritée de Vehicle !
        myCar.Accelerate();
        myCar.Accelerate();

        Console.WriteLine($"Vitesse de la voiture : {myCar.Speed}");
        Console.WriteLine($"Nombre de portes : {myCar.NumberOfDoors}");
    }

}

```

```plantuml
@startuml
!theme plain
skinparam class {
    BackgroundColor White
    BorderColor #333
    ArrowColor #333
}

class Vehicle {
    + Speed: int { get; protected set; }
    + Vehicle()
    + Accelerate(): void
}

class Car {
    + NumberOfDoors: int { get; set; }
    + Car(doors: int)
}

Vehicle <|-- Car : hérite de
@enduml
```

### Exercice 3 : Des animaux et leurs cris

1. Créez une classe de base `Animal` avec une propriété `Name` (string) et une méthode `Eat()` qui affiche
   `"[nom] est en train de manger."`.
2. Créez une classe `Dog` qui hérite d'`Animal`. Ajoutez-lui une méthode `Bark()` qui affiche `"Woof!"`.
3. Créez une classe `Cat` qui hérite d'`Animal`. Ajoutez-lui une méthode `Meow()` qui affiche `"Meow!"`.
4. Dans `Main`, créez une instance de `Dog` et une de `Cat`. Donnez-leur des noms et faites-les manger et crier.

### Correction exercice 3 {collapsible='true'}

```c#
using System;

// 1. Classe de base
public class Animal
{
    public string Name { get; set; }

    public Animal(string name)
    {
        Name = name;
    }

    public void Eat()
    {
        Console.WriteLine($"{Name} est en train de manger.");
    }
}

// 2. Classe dérivée Dog
public class Dog : Animal
{
    // Le constructeur du chien doit appeler celui de l'animal
    // pour que le nom soit initialisé.
    public Dog(string name) : base(name) { }

    public void Bark()
    {
        Console.WriteLine("Woof!");
    }
}

// 3. Classe dérivée Cat
public class Cat : Animal
{
    public Cat(string name) : base(name) { }

    public void Meow()
    {
        Console.WriteLine("Meow!");
    }
}

class Program
{
    static void Main(string[] args)
    {
        // 4. Utilisation des objets
        Dog myDog = new Dog("Médor");
        Console.WriteLine($"Mon chien s'appelle {myDog.Name}");
        myDog.Eat(); // Méthode héritée
        myDog.Bark(); // Méthode spécifique

        Console.WriteLine(); // Ligne vide pour la clarté

        Cat myCat = new Cat("Félix");
        Console.WriteLine($"Mon chat s'appelle {myCat.Name}");
        myCat.Eat(); // Méthode héritée
        myCat.Meow(); // Méthode spécifique
    }
}
```

---

## Travaux Pratiques : Gestion d'un inventaire de magasin

Mettons tout en pratique pour créer un mini-système de gestion d'inventaire.

### Étape 1 : Le produit de base (Classe et Objet)

Créez une classe `Product`. Elle doit avoir :

* Un champ privé `_price`.
* Un constructeur qui accepte un nom (`string`), un ID de produit (`int`) et un prix (`double`).
* Une propriété publique `Name` (string, get/set).
* Une propriété publique `ProductId` (int, get uniquement).
* Une propriété publique `Price` (double). L'accesseur `get` est public, mais le `set` doit être public et empêcher de
  définir un prix négatif ou nul.

### Étape 2 : Le produit alimentaire (Héritage)

Créez une classe `FoodProduct` qui hérite de `Product`.

* Ajoutez une propriété `ExpirationDate` (de type `DateTime`).
* Son constructeur doit accepter les mêmes paramètres que `Product`, plus une date d'expiration. Il devra appeler le
  constructeur de la classe de base `Product`.

### Étape 3 : L'affichage (Méthodes)

Ajoutez une méthode `DisplayDetails()` à la classe `Product` qui affiche le nom, l'ID et le prix du produit.

### Étape 4 : L'application

Dans votre méthode `Main` :

1. Créez une `List<Product>` pour stocker votre inventaire.
2. Créez au moins une instance de `Product` (par exemple, un "Livre") et une instance de `FoodProduct` (par exemple,
   une "Pomme").
3. Ajoutez ces produits à votre liste d'inventaire.
4. Parcourez la liste avec une boucle `foreach` et appelez la méthode `DisplayDetails()` pour chaque produit.

### Correction du TP {collapsible='true'}

```c#
using System;
using System.Collections.Generic;

// --- Étape 1 : Classe Product ---
public class Product
{
    private double _price;

    public string Name { get; set; }
    public int ProductId { get; } // get sans set = lecture seule après init.

    public double Price
    {
        get { return _price; }
        set
        {
            if (value > 0)
            {
                _price = value;
            }
            else
            {
                Console.WriteLine("Erreur: Le prix doit être positif.");
            }
        }
    }

    public Product(string name, int productId, double price)
    {
        Name = name;
        ProductId = productId;
        Price = price;
    }

    // --- Étape 3 : Méthode d'affichage ---
    public void DisplayDetails()
    {
        Console.WriteLine(
            $"ID: {ProductId} | Nom: {Name} | Prix: {Price:C}"
        );
        // ':C' est un formateur pour afficher en tant que monnaie
    }
}

// --- Étape 2 : Classe FoodProduct ---
public class FoodProduct : Product
{
    public DateTime ExpirationDate { get; set; }

    // Le constructeur appelle celui de la classe de base 'Product'
    // pour initialiser les propriétés communes.
    public FoodProduct(
        string name,
        int productId,
        double price,
        DateTime expirationDate)
        : base(name, productId, price)
    {
        ExpirationDate = expirationDate;
    }
}

class Program
{
    static void Main(string[] args)
    {
        // --- Étape 4 : Application ---
        var inventory = new List<Product>();

        Product book = new Product("Le Seigneur des Anneaux", 101, 25.50);
        FoodProduct apple = new FoodProduct(
            "Pomme", 202, 0.50, new DateTime(2024, 12, 31)
        );

        inventory.Add(book);
        inventory.Add(apple);

        Console.WriteLine("--- Inventaire du magasin ---");
        foreach (var product in inventory)
        {
            product.DisplayDetails();
        }
    }
}
```

---

## Auto-évaluation

1. **QCM : Quelle est la meilleure définition d'une classe en POO ?**
   - a) Une variable qui stocke beaucoup de données.
   - b) Un plan ou un modèle pour créer des objets.
   - c) Une méthode qui retourne plusieurs valeurs.
   - d) Un objet concret qui existe en mémoire.

2. **Question ouverte :** Expliquez le principe d'encapsulation avec une analogie de votre choix (autre que celle de la
   voiture).

3. **QCM : À quoi sert le mot-clé `base` dans un constructeur de classe dérivée ?**
   - a) À définir la classe comme étant fondamentale et ne pouvant pas avoir d'enfants.
   - b) À appeler le constructeur de la classe parent (de base).
   - c) À accéder à une version privée d'une méthode.
   - d) À retourner une valeur depuis le constructeur.

4. **Question ouverte :** Quelle est la différence entre un champ privé et une propriété publique en C# ? Pourquoi
   préférer utiliser une propriété ?

5. **QCM : Si une classe `Manager` hérite d'une classe `Employee`, quelle affirmation est vraie ?**
   - a) Un `Employee` est un `Manager`.
   - b) Un `Manager` est un `Employee`.
   - c) Les deux classes sont totalement indépendantes.
   - d) Une instance de `Manager` n'a pas accès aux méthodes publiques de `Employee`.

---

## Conclusion de la première partie

Vous venez de franchir une étape majeure ! La Programmation Orientée Objet n'est plus un concept abstrait. Vous savez
maintenant comment penser en termes de **systèmes** plutôt qu'en termes de simples scripts.

Vous avez appris à :

* **Modéliser** le monde en classes et objets, la fondation de la POO.
* **Protéger** vos données et contrôler leur accès grâce à l'encapsulation et aux propriétés C#.
* **Factoriser** votre code et créer des relations logiques entre vos classes grâce à l'héritage.

Ces trois concepts sont le socle sur lequel nous allons bâtir. Dans la partie "Pour aller plus loin", nous explorerons
les deux derniers piliers de la POO, le polymorphisme et l'abstraction, qui décupleront la flexibilité et la puissance
de vos conceptions.

## Suggestions de projets pour pratiquer

1. **Système de gestion de zoo simple (Niveau : Débutant)**
    * **Description** : Créez un petit système pour gérer les animaux d'un zoo.
    * **Piste technique** : Créez une classe de base `Animal` avec des propriétés comme `Species` et `Age`. Créez des
      classes dérivées comme `Mammal`, `Bird`, `Reptile`. `Mammal` pourrait avoir une propriété `FurColor`, et `Bird`
      une propriété `CanFly`. L'application console permettrait d'ajouter des animaux à une liste et de les afficher.

2. **Créateur de personnages de jeu vidéo (Niveau : Intermédiaire)**
    * **Description** : Une application console pour créer des personnages pour un jeu.
    * **Piste technique** : Créez une classe de base `Character` avec des propriétés comme `Health` et `Mana`. Créez des
      classes dérivées pour différentes "classes" de jeu : `Warrior` (hérite de `Character`, a une propriété `Rage`),
      `Mage` (hérite de `Character`, a une propriété `SpellPower`). Chaque classe aurait des méthodes spécifiques comme
      `SwingSword()` ou `CastFireball()`.