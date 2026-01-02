# Module 3 : La Puissance de la POO : Polymorphisme et Abstraction - Pour aller plus loin

## Objectifs pédagogiques

À la fin de cette section, vous serez capable de :

* **Mettre en œuvre** le **polymorphisme** pour créer du code flexible et générique.
* **Redéfinir** le comportement des classes de base dans les classes dérivées avec `virtual` et `override`.
* **Concevoir** des hiérarchies de classes incomplètes mais contractuelles à l'aide de **classes abstraites**.
* **Définir** des contrats de comportement purs et applicables à n'importe quelle classe avec les **interfaces**.
* **Distinguer** quand utiliser l'héritage, une classe abstraite ou une interface.

## Introduction : La Télécommande Universelle

Dans la première partie, nous avons construit des objets bien définis : une `Voiture` est une `Voiture`, un `Chien` est
un `Chien`. 

Mais Imaginez un bouton générique "Démarrer" que vous trouvez dans différentes applications sur votre
ordinateur ou smartphone.

- Si vous êtes dans une application de musique et que vous appuyez sur "Démarrer", la lecture de la chanson
  sélectionnée commence.
- Si vous êtes dans un jeu vidéo et que vous appuyez sur "Démarrer", la partie commence ou le niveau se lance.
- Si vous êtes dans une application de navigation GPS et que vous appuyez sur "Démarrer", l'itinéraire est lancé et
  les indications vocales commencent.
- Si vous êtes dans un logiciel de traitement de texte et que vous appuyez sur "Démarrer" (ou un bouton similaire
  comme "Exécuter la macro"), une action préprogrammée ou un script est exécuté.

- Le même concept de "Démarrer" (la même méthode/instruction) est interprété et exécuté différemment par chaque
  application (chaque objet/classe), résultant en un comportement adapté à son contexte spécifique.

C'est l'essence même du **polymorphisme** (du grec, "plusieurs formes"). C'est le super-pouvoir qui va rendre votre code
incroyablement adaptable. Nous allons aussi découvrir comment créer des "plans de plans" (classes abstraites) et des "
contrats de conformité" (interfaces) pour construire des systèmes logiciels robustes et évolutifs.

## 1. Le Super-Pouvoir de la POO : Le Polymorphisme

### Le problème : une ménagerie difficile à gérer

Reprenons notre exemple des animaux. Nous avons des classes `Dog` et `Cat`. Imaginez que vous ayez une liste d'animaux
dans un refuge.

```c#
List<Animal> animals = new List<Animal>();
animals.Add(new Dog("Médor"));
animals.Add(new Cat("Félix"));
```

Comment faire crier chaque animal ? Vous ne pouvez pas faire `animal.Bark()` ou `animal.Meow()` dans une boucle, car la
variable `animal` est de type `Animal`, et la classe `Animal` ne connaît pas ces méthodes spécifiques. C'est là que le
polymorphisme entre en jeu.

### La solution : `virtual` et `override`

L'idée est de définir une méthode commune dans la classe de base, mais de permettre aux classes enfants de la *
*redéfinir** avec leur propre comportement.

1. On déclare la méthode dans la classe de base comme `virtual`. Cela signifie : "Hé les enfants, vous avez le droit de
   proposer votre propre version de cette méthode si vous le souhaitez."
2. On déclare la méthode dans la classe enfant comme `override`. Cela signifie : "Ok papa, j'utilise mon droit et je
   fournis ma propre implémentation."

Le "miracle" se produit à l'exécution : lorsque vous appelez la méthode sur un objet, le système regarde le **type réel
de l'objet** (est-ce vraiment un `Dog` ou un `Cat` ?) et non le type de la variable qui le contient (`Animal`) pour
décider quelle version de la méthode appeler.

```c#
using System;
using System.Collections.Generic;

public class Animal
{
    public string Name { get; set; }

    public Animal(string name) { Name = name; }

    // On définit une méthode que les enfants pourront redéfinir.
    public virtual void MakeSound()
    {
        Console.WriteLine("L'animal fait un son indéfini.");
    }
}

public class Dog : Animal
{
    public Dog(string name) : base(name) { }

    // On redéfinit la méthode de base avec un comportement spécifique.
    public override void MakeSound()
    {
        Console.WriteLine($"{Name} dit : Woof!");
    }
}

public class Cat : Animal
{
    public Cat(string name) : base(name) { }

    // Chaque enfant a sa propre implémentation.
    public override void MakeSound()
    {
        Console.WriteLine($"{Name} dit : Meow!");
    }
}

class Program
{
    static void Main(string[] args)
    {
        var animals = new List<Animal>
        {
            new Dog("Médor"),
            new Cat("Félix"),
            new Dog("Rex")
        };

        // La magie du polymorphisme !
        // Le même appel de méthode produit des résultats différents.
        foreach (var animal in animals)
        {
            animal.MakeSound();
        }
    }
}
```

### Exercice 4 : Dessiner différentes formes

1. Créez une classe de base `Shape`.
2. Donnez-lui une méthode `public virtual void Draw()` qui affiche "Dessin d'une forme générique.".
3. Créez deux classes dérivées, `Circle` et `Rectangle`, qui héritent de `Shape`.
4. Dans chacune de ces classes, redéfinissez (`override`) la méthode `Draw()` pour qu'elle affiche un message
   spécifique ("Dessin d'un cercle.", "Dessin d'un rectangle.").
5. Dans `Main`, créez une `List<Shape>` et ajoutez-y une instance de `Circle` et une de `Rectangle`.
6. Parcourez la liste et appelez la méthode `Draw()` sur chaque élément.

### Correction exercice 4 {collapsible='true'}

```c#
using System;
using System.Collections.Generic;

public class Shape
{
    public virtual void Draw()
    {
        Console.WriteLine("Dessin d'une forme générique.");
    }
}

public class Circle : Shape
{
    public override void Draw()
    {
        Console.WriteLine("Dessin d'un cercle.");
    }
}

public class Rectangle : Shape
{
    public override void Draw()
    {
        Console.WriteLine("Dessin d'un rectangle.");
    }
}

class Program
{
    static void Main(string[] args)
    {
        var shapes = new List<Shape>
        {
            new Circle(),
            new Rectangle(),
            new Shape() // On peut aussi ajouter une forme de base
        };

        foreach (var shape in shapes)
        {
            shape.Draw();
        }
    }
}
```

---

## 2. Le Contrat d'Héritage : Les Classes Abstraites

### Le problème : un concept trop vague pour exister

Parfois, une classe de base est si générale qu'elle n'a pas de sens en tant qu'objet concret. Dans notre exemple
précédent, qu'est-ce qu'un "Animal" générique ? Quel son fait-il ? Il n'y en a pas. Le concept est purement... *
*abstrait**.

Une **classe abstraite** est une classe dont on ne peut **pas** créer d'instance (`new Animal()` deviendra interdit).
Elle sert uniquement de modèle de base pour d'autres classes.

De plus, on peut y définir des **méthodes abstraites**. Une méthode abstraite n'a pas de corps (pas d'accolades `{}`).
Elle agit comme un contrat : elle **force** toutes les classes enfants non-abstraites à fournir une implémentation (
`override`).

```c#
// Une classe abstraite ne peut pas être instanciée.
public abstract class Shape
{
    // Une propriété normale, utilisable par les enfants.
    public string Color { get; set; }

    // Une méthode abstraite. Pas de corps, juste une signature.
    // Elle force les enfants à définir comment ils calculent leur aire.
    public abstract double CalculateArea();

    // On peut aussi avoir des méthodes non abstraites.
    public void DisplayInfo()
    {
        Console.WriteLine($"Je suis une forme de couleur {Color}.");
    }
}

public class Circle : Shape
{
    public double Radius { get; set; }

    // On est OBLIGÉ de fournir une implémentation pour CalculateArea.
    public override double CalculateArea()
    {
        return Math.PI * Radius * Radius;
    }
}
```

<warning>
**Classe abstraite vs. méthode virtuelle**
- Une méthode `virtual` a une implémentation par défaut. Les enfants *peuvent* la redéfinir, mais n'y sont pas obligés.
- Une méthode `abstract` n'a pas d'implémentation. Les enfants *doivent* la redéfinir (sauf s'ils sont eux-mêmes abstraits).
</warning>

### Exercice 5 : Forcer les animaux à faire du bruit

Reprenez l'exemple des animaux.

1. Rendez la classe `Animal` `abstract`.
2. Rendez la méthode `MakeSound()` `abstract`.
3. Vérifiez dans `Main` que vous ne pouvez plus faire `new Animal("une créature")`.
4. Le reste du code (qui utilise `Dog` et `Cat`) devrait continuer à fonctionner parfaitement.

### Correction exercice 5 {collapsible='true'}

```c#
using System;
using System.Collections.Generic;

// 1. La classe de base est maintenant abstraite.
public abstract class Animal
{
    public string Name { get; set; }
    public Animal(string name) { Name = name; }

    // 2. La méthode est abstraite, forçant les enfants à l'implémenter.
    public abstract void MakeSound();
}

public class Dog : Animal
{
    public Dog(string name) : base(name) { }
    
    // L'implémentation est maintenant obligatoire.
    public override void MakeSound()
    {
        Console.WriteLine($"{Name} dit : Woof!");
    }
}

public class Cat : Animal
{
    public Cat(string name) : base(name) { }

    public override void MakeSound()
    {
        Console.WriteLine($"{Name} dit : Meow!");
    }
}

class Program
{
    static void Main(string[] args)
    {
        var animals = new List<Animal>
        {
            new Dog("Médor"),
            new Cat("Félix")
            // new Animal("créature"); // 3. Erreur de compilation !
        };

        foreach (var animal in animals)
        {
            animal.MakeSound();
        }
    }
}
```

---

## 3. Le Contrat Ultime : Les Interfaces

### Le problème : des capacités partagées par des choses différentes

Un robot, un soldat et une tourelle de défense peuvent tous subir des dégâts. Mais un `Soldat` est une `Personne`,
tandis qu'une `Tourelle` est un `ObjetMécanique`. Ils n'ont aucun lien d'héritage commun ! Comment peut-on écrire une
méthode `Shoot()` qui peut cibler n'importe laquelle de ces choses ?

La solution est l'**interface**. Une interface est un contrat pur. Elle ne contient que des signatures de méthodes et de
propriétés, **sans aucune implémentation**. Elle définit une **capacité** ou un **comportement** (par ex., "peut être
endommagé", "peut être activé").

Une classe peut **hériter** d'une seule classe de base, mais elle peut **implémenter** plusieurs interfaces.

Par convention, les noms d'interface en C# commencent par un `I`.

```c#
using System;
using System.Collections.Generic;

// L'interface définit le contrat "peut être endommagé".
public interface IDamageable
{
    int Health { get; set; }
    void TakeDamage(int amount);
}

// Player hérite de GameObject et implémente IDamageable.
public class Player : IDamageable
{
    public int Health { get; set; } = 100;
    public void TakeDamage(int amount)
    {
        Health -= amount;
        Console.WriteLine($"Le joueur subit {amount} dégâts. Santé: {Health}");
    }
}

// DestructibleBarrel n'a aucun lien avec Player, mais il implémente
// la même interface.
public class DestructibleBarrel : IDamageable
{
    public int Health { get; set; } = 20;
    public void TakeDamage(int amount)
    {
        Health -= amount;
        Console.WriteLine($"Le tonneau subit {amount} dégâts. Solidité: {Health}");
    }
}

class Program
{
    static void Main(string[] args)
    {
        // On peut créer une liste d'objets qui partagent la même capacité.
        var targets = new List<IDamageable>
        {
            new Player(),
            new DestructibleBarrel()
        };

        // Grâce à l'interface, on peut tous les traiter de la même manière.
        foreach (var target in targets)
        {
            target.TakeDamage(10);
        }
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

interface IDamageable {
    + Health: int { get; set; }
    + TakeDamage(amount: int): void
}

class Player {
    + Health: int
    + TakeDamage(amount: int): void
}

class DestructibleBarrel {
    + Health: int
    + TakeDamage(amount: int): void
}

IDamageable <|.. Player
IDamageable <|.. DestructibleBarrel
@enduml
```

### Exercice 6 : Rendre les choses exportables

1. Créez une interface `IExportable` avec une seule méthode : `string ExportToString()`.
2. Créez une classe `Customer` avec des propriétés `Name` et `Email`. Faites-la implémenter `IExportable`. La méthode
   doit retourner une chaîne au format CSV : `"Name,Email"`.
3. Créez une classe `Invoice` avec des propriétés `Id` et `Amount`. Faites-la aussi implémenter `IExportable`. La
   méthode doit retourner une chaîne au format JSON : `"{'id': Id, 'amount': Amount}"`.
4. Dans `Main`, créez une `List<IExportable>` et ajoutez-y un `Customer` et une `Invoice`.
5. Parcourez la liste et appelez `ExportToString()` sur chaque élément pour afficher le résultat.

### Correction exercice 6 {collapsible='true'}

```c#
using System;
using System.Collections.Generic;

// 1. L'interface
public interface IExportable
{
    string ExportToString();
}

// 2. Implémentation par Customer
public class Customer : IExportable
{
    public string Name { get; set; }
    public string Email { get; set; }
    
    public string ExportToString()
    {
        return $"{Name},{Email}";
    }
}

// 3. Implémentation par Invoice
public class Invoice : IExportable
{
    public int Id { get; set; }
    public double Amount { get; set; }

    public string ExportToString()
    {
        // Remplace les guillemets simples par des doubles pour un JSON valide.
        return $"{{\"id\": {Id}, \"amount\": {Amount}}}";
    }
}

class Program
{
    static void Main(string[] args)
    {
        // 4. Utilisation polymorphique via l'interface
        var itemsToExport = new List<IExportable>
        {
            new Customer { Name = "Alice", Email = "alice@test.com" },
            new Invoice { Id = 101, Amount = 199.99 }
        };

        // 5. Export
        Console.WriteLine("--- Export des données ---");
        foreach (var item in itemsToExport)
        {
            Console.WriteLine(item.ExportToString());
        }
    }
}
```

---

## Travaux Pratiques : Système de notifications

Créons un petit système qui peut envoyer différents types de notifications (Email, SMS) via un processeur central.

### Étape 1 : Le contrat de notification (Interface)

Créez une interface `INotificationService` qui définit une seule méthode : `void Send(string message)`.

### Étape 2 : Les implémentations concrètes

Créez deux classes qui implémentent cette interface :

1. `EmailService` : La méthode `Send` doit afficher `"Email envoyé : [message]"`.
2. `SmsService` : La méthode `Send` doit afficher `"SMS envoyé : [message]"`.

### Étape 3 : Le processeur de notifications

Créez une classe `NotificationProcessor`.

* Elle doit avoir un constructeur qui accepte un `INotificationService` en paramètre et le stocke dans un champ privé.
  C'est ce qu'on appelle l'**injection de dépendance**.
* Elle doit avoir une méthode `ProcessNotifications()` qui prend une `List<string>` de messages et, pour chaque message,
  appelle la méthode `Send()` du service de notification qu'elle détient.

### Étape 4 : Assembler le tout

Dans votre `Main` :

1. Créez une liste de messages à envoyer.
2. Créez une instance de `EmailService`.
3. Créez une instance de `NotificationProcessor` en lui passant le `EmailService`.
4. Appelez `ProcessNotifications()` sur le processeur.
5. **Bonus :** Répétez les étapes 2 à 4, mais cette fois en créant et en utilisant une instance de `SmsService` pour
   montrer la flexibilité du système.

### Correction du TP {collapsible='true'}

```c#
using System;
using System.Collections.Generic;

// --- Étape 1 : Interface ---
public interface INotificationService
{
    void Send(string message);
}

// --- Étape 2 : Implémentations ---
public class EmailService : INotificationService
{
    public void Send(string message)
    {
        Console.WriteLine($"Email envoyé : {message}");
    }
}

public class SmsService : INotificationService
{
    public void Send(string message)
    {
        Console.WriteLine($"SMS envoyé : {message}");
    }
}

// --- Étape 3 : Processeur ---
public class NotificationProcessor
{
    private readonly INotificationService _service;

    // Le processeur dépend d'une ABSTRACTION (l'interface),
    // pas d'une implémentation concrète. C'est la clé !
    public NotificationProcessor(INotificationService service)
    {
        _service = service;
    }

    public void ProcessNotifications(List<string> messages)
    {
        foreach (var message in messages)
        {
            _service.Send(message);
        }
    }
}

class Program
{
    static void Main(string[] args)
    {
        // --- Étape 4 : Assemblage ---
        var messages = new List<string>
        {
            "Votre commande a été expédiée.",
            "Réunion d'équipe à 15h."
        };

        Console.WriteLine("--- Envoi via le service Email ---");
        var emailService = new EmailService();
        var emailProcessor = new NotificationProcessor(emailService);
        emailProcessor.ProcessNotifications(messages);

        Console.WriteLine("\n--- Envoi via le service SMS ---");
        var smsService = new SmsService();
        var smsProcessor = new NotificationProcessor(smsService);
        smsProcessor.ProcessNotifications(messages);
    }
}
```

---

## Auto-évaluation

1. **QCM : Quel est le principal avantage du polymorphisme ?**
   - a) Rendre le code plus rapide à l'exécution.
   - b) Permettre de traiter des objets de types différents de manière uniforme.
   - c) Forcer les classes à avoir des constructeurs.
   - d) Réduire la quantité de mémoire utilisée par les objets.

2. **Question ouverte :** Expliquez la différence fondamentale entre une classe abstraite et une interface. Dans quel
   cas choisiriez-vous l'une plutôt que l'autre ?

3. **QCM : Que se passe-t-il si une classe hérite d'une classe abstraite qui a une méthode abstraite, mais n'implémente
   pas cette méthode ?**
   - a) La méthode de la classe de base est utilisée par défaut.
   - b) Une erreur de compilation se produit.
   - c) Une erreur se produit uniquement à l'exécution.
   - d) La classe enfant devient automatiquement `sealed` (ne peut plus avoir d'enfants).

4. **Question ouverte :** Qu'est-ce que le mot-clé `virtual` permet de faire, et en quoi est-il différent du mot-clé
   `abstract` ?

5. **QCM : Une classe `MyClass` peut-elle faire ce qui
   suit ? `class MyClass : MyBaseClass, IMyInterface1, IMyInterface2`**
   - a) Non, une classe ne peut hériter que d'une seule chose.
   - b) Oui, c'est une syntaxe valide en C#.
   - c) Non, car on ne peut implémenter qu'une seule interface.
   - d) Oui, mais seulement si `MyBaseClass` est abstraite.

---

## Conclusion : Vous êtes un Architecte Logiciel

Félicitations ! Vous avez maintenant exploré les quatre piliers de la Programmation Orientée Objet : Encapsulation,
Héritage, Polymorphisme et Abstraction. Ces concepts ne sont pas que des outils techniques ; ils représentent une
manière de penser, de concevoir des systèmes qui sont à la fois robustes, flexibles et faciles à maintenir.

Vous savez désormais comment :

* Créer des comportements adaptables avec le **polymorphisme**.
* Forger des hiérarchies solides et cohérentes avec les **classes abstraites**.
* Définir des capacités transversales et découpler vos composants avec les **interfaces**.

Vous avez en main les outils des architectes logiciels. Vous êtes prêt à concevoir des applications complexes, non plus
comme une simple succession d'instructions, mais comme un écosystème d'objets collaborant de manière harmonieuse.

## Suggestions de projets pour pratiquer

1. **Système de Sauvegarde de Fichiers (Niveau : Intermédiaire)**
    * **Description** : Créez une application qui peut "sauvegarder" des données vers différentes destinations (un
      fichier local, la console, etc.).
    * **Piste technique** : Créez une interface `IDataStorage` avec une méthode `Save(string data)`. Créez des classes
      `FileStorage` et `ConsoleStorage` qui implémentent l'interface. L'application principale prendra un `IDataStorage`
      et l'utilisera pour sauvegarder des informations sans savoir où elles vont réellement.

2. **Simulation de Combat de Jeu de Rôle (Niveau : Avancé)**
    * **Description** : Modélisez un système de combat simple.
    * **Piste technique** : Créez une classe abstraite `Character` avec des propriétés `Health` et une méthode abstraite
      `Attack(Character target)`. Créez des classes dérivées `Warrior` et `Mage` qui implémentent `Attack` différemment.
      Créez une interface `ISpell` avec une méthode `Cast(Character caster, Character target)`. Le `Mage` pourrait avoir
      une liste de `ISpell`. Cela combine tous les concepts de la POO.