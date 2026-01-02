# Module 6 : Gérer son Projet et le Déployer - L'essentiel

## Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Comprendre** le processus de compilation de C# vers un programme exécutable.
* **Distinguer** les configurations de compilation `Debug` et `Release` et savoir quand les utiliser.
* **Utiliser** **NuGet** pour rechercher, installer et gérer des bibliothèques tierces.
* **Créer** et utiliser une **bibliothèque de classes** (`.dll`) pour partager du code entre plusieurs projets.

## Introduction : De l'Atelier à la Chaîne de Production

Jusqu'à présent, nous avons travaillé comme des artisans dans un atelier. Nous avons créé de belles pièces,
fonctionnelles et bien conçues. Mais maintenant, il est temps de penser comme un industriel. Comment transformer notre
prototype artisanal en un produit fini, emballé et prêt à être distribué ?

Ce module vous emmène dans les coulisses de la "chaîne de production" logicielle.

1. **L'Assemblage Final** : Nous allons découvrir comment la machine (le compilateur) prend notre code source C# et le
   transforme en un produit tangible (`.exe` ou `.dll`). C'est le **processus de compilation**.
2. **L'Approvisionnement en Pièces** : Une usine moderne ne fabrique pas ses propres vis ou puces électroniques. Elle
   les commande à des fournisseurs spécialisés. C'est exactement ce que nous ferons avec **NuGet**, notre catalogue de
   composants prêts à l'emploi.
3. **La Production de Composants Internes** : Pour optimiser la production, on peut créer nos propres composants
   standardisés (comme un bloc moteur) qui seront utilisés dans plusieurs modèles de voitures. C'est le rôle des *
   *bibliothèques de classes**.

Maîtriser ces concepts est ce qui fait la différence entre quelqu'un qui sait "coder" et quelqu'un qui sait "produire un
logiciel".

## 1. De la Source à l'Exécutable : Le Processus de Compilation

### La recette, le plat préparé et le plat servi

Imaginez une recette de cuisine (votre code C#). Elle est écrite dans un langage compréhensible par les humains.

1. Un chef spécialisé la traduit en un "plat préparé" standardisé, sous vide (le **code CIL**). Ce plat peut être stocké
   et transporté facilement. Il n'est pas encore comestible, mais il est universel.
2. Quand un client commande ce plat dans un restaurant (quand vous lancez l'application), le cuisinier sur place (le *
   *JIT Compiler** du CLR) prend le plat préparé et le réchauffe/dresse de manière optimale pour ce client précis (il le
   compile en **code machine natif**).

C'est exactement ce qui se passe en .NET :

**Code C#** -> **Compilateur C#** -> **Assembly (.exe ou .dll) contenant du code CIL** -> **CLR (JIT Compiler) à
l'exécution** -> **Code Machine Natif**

* **CIL (Common Intermediate Language)** : C'est le langage intermédiaire de .NET. C'est ce qui rend .NET
  multiplateforme. Le même fichier `.exe` peut être exécuté sur Windows, Linux ou macOS, car chaque système
  d'exploitation a son propre CLR qui sait traduire le CIL en code machine local.
* **Assembly** : C'est l'unité de déploiement en .NET. Un assembly peut être une application (`.exe`) ou une
  bibliothèque (`.dll`). Il contient le code CIL et des métadonnées (informations sur les types, les versions, etc.).

```plantuml
@startuml
!theme plain
skinparam rectangle {
    BackgroundColor White
    BorderColor #333
}
skinparam agent {
    BackgroundColor #D6EAF8
    BorderColor #333
}
skinparam cloud {
    BackgroundColor #D5F5E3
    BorderColor #333
}
skinparam database {
    BackgroundColor #FEF9E7
    BorderColor #333
}

rectangle "Code Source C#\n(.cs)" as Source
agent "Compilateur C#\n(csc.exe)" as Compiler
database "Assembly\n(.exe / .dll)" as Assembly {
    rectangle "Code CIL" as CIL
    rectangle "Métadonnées" as Meta
}
cloud "CLR (Runtime)" as Clr {
    agent "Compilateur JIT" as JIT
}
rectangle "Code Machine Natif" as Native

Source --> Compiler : "est compilé par"
Compiler --> Assembly : "produit un"
Assembly --> Clr : "est chargé par"
Clr --> Native : "traduit en"
@enduml
```

### Les Configurations `Debug` vs `Release`

Dans votre IDE, vous avez un menu déroulant pour choisir entre `Debug` et `Release`. Ce choix influence la manière dont
le compilateur travaille.

* **Debug** :
    * **Objectif** : Aider le développeur.
    * **Action** : Le code est compilé quasiment tel quel, sans optimisation, pour que le débogage pas à pas soit fidèle
      à votre code source. Des fichiers d'informations supplémentaires (`.pdb`) sont générés pour permettre au débogueur
      de faire le lien entre le code compilé et votre code source.
    * **Résultat** : Exécutable plus lent, plus lourd. À utiliser pendant tout le développement.

* **Release** :
    * **Objectif** : Produire la version pour l'utilisateur final.
    * **Action** : Le compilateur applique de nombreuses optimisations (réorganisation du code, suppression de variables
      inutiles...) pour rendre l'application plus rapide et plus légère. Les informations de débogage ne sont pas
      incluses.
    * **Résultat** : Exécutable optimisé. À utiliser pour le déploiement.

### Exercice 1 : Observer la différence

1. Prenez n'importe quel projet console que vous avez créé.
2. Compilez-le d'abord en configuration `Debug`.
3. Allez dans l'explorateur de fichiers de votre projet, dans le dossier `bin/Debug/net8.0` (le numéro de version peut
   changer). Observez les fichiers présents.
4. Maintenant, changez la configuration en `Release` et recompilez.
5. Allez dans le dossier `bin/Release/net8.0`. Observez les fichiers.
6. Quelle est la principale différence que vous remarquez en termes de fichiers ?

### Correction exercice 1 {collapsible='true'}

La différence la plus notable est la présence d'un fichier avec l'extension `.pdb` (Program Database) dans le dossier
`Debug`. Ce fichier contient toutes les informations de débogage. Il est absent du dossier `Release`, ce qui rend
l'exécutable plus léger mais impossible à déboguer pas à pas de manière efficace. Vous remarquerez peut-être aussi une
légère différence de taille des fichiers `.dll` ou `.exe` due aux optimisations.

---

## 2. Le Supermarché de Composants : NuGet

### Le problème : ne pas réinventer la roue

Vous avez besoin de manipuler un fichier JSON. Allez-vous passer des jours à écrire un parseur JSON complexe, robuste et
performant ? Bien sûr que non. D'autres l'ont déjà fait, et probablement mieux que vous ne le feriez en quelques jours.

### La solution : le gestionnaire de paquets

**NuGet** est le gestionnaire de paquets officiel pour .NET. C'est un immense catalogue en ligne de bibliothèques (sous
forme de fichiers `.dll` empaquetés) créées par Microsoft et la communauté.

Lorsque vous ajoutez un paquet NuGet à votre projet, Visual Studio (ou l'outil en ligne de commande `dotnet`) se charge
de :

1. Télécharger le paquet et ses dépendances.
2. L'ajouter aux références de votre projet.
3. Modifier votre fichier `.csproj` pour enregistrer cette dépendance.

Le paquet le plus célèbre et quasi-indispensable est `Newtonsoft.Json` (aussi connu sous le nom de Json.NET), pour la
manipulation de JSON.

```c#
using System;
using Newtonsoft.Json; // Ce 'using' est disponible après l'installation du paquet.

public class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}

class NugetExample
{
    static void Main(string[] args)
    {
        var person = new Person { Name = "Alice", Age = 30 };

        // Sérialisation : transformer un objet C# en chaîne JSON.
        string json = JsonConvert.SerializeObject(person, Formatting.Indented);
        Console.WriteLine("--- Objet sérialisé en JSON ---");
        Console.WriteLine(json);

        // Désérialisation : transformer une chaîne JSON en objet C#.
        string jsonFromServer = "{'Name':'Bob','Age':25}";
        Person? bob = JsonConvert.DeserializeObject<Person>(jsonFromServer);
        
        if (bob != null)
        {
            Console.WriteLine("\n--- JSON désérialisé en Objet ---");
            Console.WriteLine($"Nom: {bob.Name}, Age: {bob.Age}");
        }
    }
}
```

### Exercice 2 : Utiliser un paquet pour les couleurs

1. Créez une nouvelle application console.
2. Utilisez le gestionnaire de paquets NuGet pour trouver et installer le paquet `Spectre.Console` (si vous ne l'avez
   pas déjà utilisé).
3. Écrivez un programme qui utilise `Spectre.Console` pour afficher un texte en couleur. Par exemple, "Bonjour en
   rouge !" en rouge.
   **Indice :** La syntaxe de `Spectre.Console` pour la couleur est `AnsiConsole.MarkupLine("[red]Votre texte[/]");`.

### Correction exercice 2 {collapsible='true'}

```c#
using System;
using Spectre.Console; // Disponible grâce au paquet NuGet.

class SpectreConsoleExercise
{
    static void Main(string[] args)
    {
        AnsiConsole.MarkupLine("[bold red]Bonjour en rouge ![/]");
        AnsiConsole.MarkupLine("[green]Ce texte est en vert.[/]");
        AnsiConsole.MarkupLine(
            "[underline yellow on blue]Jaune souligné sur fond bleu.[/]"
        );
    }
}
```

---

## 3. Vos Propres Composants : Les Bibliothèques de Classes

### Le problème : la duplication de code

Vous développez une application console et une application web. Les deux ont besoin de la même logique pour valider une
adresse e-mail ou calculer une taxe. Allez-vous copier-coller le code ? C'est une très mauvaise idée ! Si vous trouvez
un bug, vous devrez le corriger à deux endroits.

### La solution : factoriser le code commun

Une **bibliothèque de classes (Class Library)** est un projet dont le but n'est pas de créer un exécutable (`.exe`),
mais de produire un assembly réutilisable (`.dll`).

Vous placez votre code commun (la logique métier, les modèles de données, les utilitaires...) dans cette bibliothèque.
Ensuite, vos autres projets (application console, web, etc.) peuvent simplement **ajouter une référence** à cette
bibliothèque pour utiliser ses classes et méthodes.

Cette approche, appelée **architecture en couches**, est fondamentale pour construire des applications maintenables.

<procedure title="Créer et utiliser une bibliothèque">

1. **Créez une nouvelle solution.**
2. Ajoutez un projet de type **Bibliothèque de classes**. Nommez-le `MyUtilities`.
3. Dans ce projet, créez une classe `StringUtils`.

   ```c#
   // Dans le projet MyUtilities
   namespace MyUtilities
   {
       public static class StringUtils
       {
           public static bool IsNullOrEmpty(string? value)
           {
               return string.IsNullOrEmpty(value);
           }
       }
   }
   ```

4. Ajoutez à la même solution un projet de type **Application console**. Nommez-le `MyApp`.
5. **Ajoutez la référence** : Dans l'Explorateur de solutions, faites un clic droit sur les `Dépendances` du projet
   `MyApp` -> `Ajouter une référence de projet...` -> Cochez `MyUtilities`.
6. **Utilisez la bibliothèque** dans `MyApp`.

   ```c#
   // Dans le projet MyApp
   using System;
   using MyUtilities; // Important !

   class Program
   {
       static void Main(string[] args)
       {
           Console.WriteLine(StringUtils.IsNullOrEmpty("test"));  // False
           Console.WriteLine(StringUtils.IsNullOrEmpty(null));   // True
       }
   }
   ```

</procedure>

### Exercice 3 : Une bibliothèque de calcul

1. Créez une solution avec une bibliothèque de classes `MathLibrary` et une application console `CalculatorApp`.
2. Dans `MathLibrary`, créez une classe `SimpleCalculator` avec des méthodes statiques `Add(double a, double b)` et
   `Subtract(double a, double b)`.
3. Référencez `MathLibrary` depuis `CalculatorApp`.
4. Dans `CalculatorApp`, utilisez les méthodes de votre bibliothèque pour calculer `15 + 7` et `100 - 42` et afficher
   les résultats.

### Correction exercice 3 {collapsible='true'}

**Code de `MathLibrary/SimpleCalculator.cs`**

```c#
namespace MathLibrary
{
    public static class SimpleCalculator
    {
        public static double Add(double a, double b)
        {
            return a + b;
        }

        public static double Subtract(double a, double b)
        {
            return a - b;
        }
    }
}
```

**Code de `CalculatorApp/Program.cs`**

```c#
using System;
using MathLibrary; // On importe le namespace de notre DLL.

class Program
{
    static void Main(string[] args)
    {
        double sum = SimpleCalculator.Add(15, 7);
        Console.WriteLine($"15 + 7 = {sum}");

        double difference = SimpleCalculator.Subtract(100, 42);
        Console.WriteLine($"100 - 42 = {difference}");
    }
}
```

---

## Travaux Pratiques : Créateur de Modèles de Données

Nous allons créer une solution qui sépare clairement les modèles de données de l'application qui les utilise, une
pratique architecturale essentielle.

### Étape 1 : Structurer la solution

Créez une solution avec deux projets :

1. Une bibliothèque de classes nommée `MyApp.Models`.
2. Une application console nommée `MyApp.Console`.

### Étape 2 : Créer les modèles

Dans le projet `MyApp.Models`, créez deux classes :

1. `User` : avec des propriétés `Id` (int), `Username` (string), `Email` (string).
2. `Product` : avec des propriétés `Id` (int), `Name` (string), `Price` (decimal).

### Étape 3 : Ajouter une dépendance NuGet

Dans le projet `MyApp.Models`, ajoutez une dépendance au paquet NuGet `Newtonsoft.Json`.
Ajoutez à chaque classe une méthode `ToJson()` qui utilise `Newtonsoft.Json` pour sérialiser l'instance actuelle de l'
objet en une chaîne JSON.

### Étape 4 : Utiliser les modèles

1. Dans `MyApp.Console`, ajoutez une référence de projet à `MyApp.Models`.
2. Dans votre `Main`, créez une instance de `User` et une de `Product`.
3. Appelez leur méthode `ToJson()` et affichez le résultat dans la console.

### Correction du TP {collapsible='true'}

**Code de `MyApp.Models/User.cs`**

```c#
using Newtonsoft.Json;

namespace MyApp.Models
{
    public class User
    {
        public int Id { get; set; }
        public string Username { get; set; }
        public string Email { get; set; }

        public string ToJson()
        {
            return JsonConvert.SerializeObject(this, Formatting.Indented);
        }
    }
}
```

**Code de `MyApp.Models/Product.cs`**

```c#
using Newtonsoft.Json;

namespace MyApp.Models
{
    public class Product
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public decimal Price { get; set; }

        public string ToJson()
        {
            return JsonConvert.SerializeObject(this, Formatting.Indented);
        }
    }
}
```

**Code de `MyApp.Console/Program.cs`**

```c#
using System;
using MyApp.Models; // Indispensable pour utiliser les classes User et Product

class Program
{
    static void Main(string[] args)
    {
        var user = new User
        {
            Id = 1,
            Username = "testuser",
            Email = "test@example.com"
        };

        var product = new Product
        {
            Id = 101,
            Name = "Super Widget",
            Price = 29.99m
        };

        Console.WriteLine("--- Objet User en JSON ---");
        Console.WriteLine(user.ToJson());

        Console.WriteLine("\n--- Objet Product en JSON ---");
        Console.WriteLine(product.ToJson());
    }
}
```

---

## Auto-évaluation

1. **QCM : Quel est le rôle du compilateur JIT (Just-In-Time) ?**
   - a) Convertir le code C# en code CIL.
   - b) Télécharger les paquets NuGet.
   - c) Convertir le code CIL en code machine natif à l'exécution.
   - d) Optimiser le code source C# avant la compilation.

2. **Question ouverte :** Pourquoi est-il recommandé d'utiliser la configuration `Release` pour distribuer une
   application à un utilisateur final ?

3. **QCM : Quel est le but principal d'une bibliothèque de classes (`.dll`) ?**
   - a) Créer un programme que l'utilisateur peut lancer directement.
   - b) Contenir des images et des ressources pour l'application.
   - c) Partager et réutiliser du code entre plusieurs projets exécutables.
   - d) Stocker les informations de débogage.

4. **Question ouverte :** Qu'est-ce que NuGet et quel problème principal résout-il ?

5. **QCM : Si un projet A référence un projet B, qu'est-ce que cela signifie ?**
   - a) Le code du projet B peut utiliser les classes publiques du projet A.
   - b) Le code du projet A peut utiliser les classes publiques du projet B.
   - c) Les deux projets peuvent s'utiliser mutuellement.
   - d) Le projet B sera compilé avant le projet A.

---

## Conclusion de la première partie

Vous avez maintenant les compétences d'un véritable intégrateur de logiciels. Vous ne vous contentez plus d'écrire du
code dans un seul fichier, vous comprenez comment l'organiser, comment l'assembler et comment l'enrichir avec le travail
de toute une communauté de développeurs.

Vous savez désormais :

* **Comment** votre code devient un programme fonctionnel.
* **Comment** structurer une application en couches logiques et réutilisables.
* **Comment** accélérer votre développement en intégrant des bibliothèques externes via NuGet.

C'est la base de la construction de toute application d'envergure en .NET. Dans la partie "Pour aller plus loin", nous
verrons les différentes stratégies pour "empaqueter" et livrer votre application afin que n'importe qui puisse l'
utiliser, même sans avoir .NET installé sur sa machine.

## Suggestions de projets pour pratiquer

1. **Bibliothèque de Validation (Niveau : Débutant)**
    * **Description** : Créez une bibliothèque de classes `ValidationUtils`. Elle contiendra des méthodes statiques
      comme `IsValidEmail(string email)` ou `IsPasswordStrong(string password)`. Créez une application console qui
      utilise cette bibliothèque pour valider les entrées d'un utilisateur.
    * **Piste technique** : Pour la validation de l'email, une simple vérification de la présence d'un `@` suffit pour
      commencer. Pour le mot de passe, vous pouvez vérifier la longueur, la présence de chiffres, etc.

2. **Consommateur d'API Météo (Niveau : Intermédiaire)**
    * **Description** : Créez une application console qui récupère et affiche la météo d'une ville.
    * **Piste technique** : Utilisez le paquet NuGet `HttpClient` (ou le `System.Net.Http.HttpClient` intégré) pour
      faire un appel à une API météo gratuite (comme OpenWeatherMap). Utilisez `Newtonsoft.Json` pour désérialiser la
      réponse JSON dans des objets C#. Mettez vos classes de modèle (ex: `WeatherForecast`) dans une bibliothèque de
      classes séparée.