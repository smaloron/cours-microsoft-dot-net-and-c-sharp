# Module 1 : Vers une Maîtrise de l'Écosystème .NET - Pour aller plus loin

## Objectifs pédagogiques

À la fin de cette section, vous saurez :

* **Distinguer** une solution (`.sln`) d'un projet (`.csproj`) et structurer une application multi-projets.
* **Créer** une bibliothèque de classes (`.dll`) pour encapsuler et réutiliser du code.
* **Ajouter** une référence à une bibliothèque et utiliser ses fonctionnalités dans votre application principale.
* **Intégrer** des bibliothèques tierces à l'aide du gestionnaire de paquets NuGet.
* **Comprendre** la différence fondamentale entre une compilation en mode `Debug` et en mode `Release`.

## Introduction : De l'Atelier à la Ligne d'Assemblage

Dans la première partie, nous avons agi comme un artisan dans son atelier, créant une pièce unique. C'est formidable
pour commencer, mais les applications modernes ressemblent plus à une voiture qu'à une sculpture. Une voiture n'est pas
un seul bloc de métal ; c'est un assemblage de milliers de composants spécialisés : un moteur, un châssis, des roues, un
système électronique... Certains de ces composants sont fabriqués sur mesure, d'autres sont des pièces standard achetées
à des fournisseurs experts.

Cette section vous apprend à devenir l'ingénieur en chef de votre propre ligne d'assemblage de logiciels. Vous
apprendrez à organiser votre travail en **projets** distincts, à créer vos propres **composants réutilisables** (les
bibliothèques de classes) et à intégrer des **pièces de haute technologie** conçues par d'autres (les paquets NuGet).
C'est le passage du simple "codeur" à l'architecte logiciel.

## 1. Organiser son Code : Solutions et Projets

### Le plan d'architecte et les plans de corps de métier

Avez-vous déjà vu un chantier de construction ? L'architecte ne donne pas un seul plan géant à tout le monde. Il y a un
**plan d'ensemble (la Solution)** qui montre le bâtiment fini. Puis, il y a des plans détaillés pour chaque corps de
métier : le plan électrique, le plan de plomberie, le plan de la structure... **Chacun de ces plans est un Projet**. Ils
sont indépendants mais conçus pour s'assembler parfaitement.

En .NET, c'est pareil :

* Une **Solution (`.sln`)** est le conteneur global. Elle ne contient pas de code, mais elle organise un ou plusieurs
  projets qui, ensemble, forment une application complète.
* Un **Projet (`.csproj`)** est une unité de compilation. Il contient du code source, des références et des instructions
  pour construire un seul assemblage : une application exécutable (`.exe`) ou une bibliothèque réutilisable (`.dll`).

```plantuml

@startuml
!theme plain
skinparam rectangle {
    BackgroundColor White
    BorderColor #333
}
skinparam folder {
    BackgroundColor #FEF9E7
    BorderColor #333
}

folder "MaSuperApplication (Solution .sln)" {
    rectangle "AppConsole (.csproj)" as App
    note right of App : Contains C# code\nProduces .exe

    rectangle "LogiqueMetier (.csproj)" as Lib
    note right of Lib : Contains C# code\nProduces .dll
}

App ..> Lib : "dépend de"
note on link: Le projet App a une référence\nvers le projet LogiqueMetier
@enduml
```

Cette structure est essentielle pour la maintenabilité. Si vous devez modifier la logique de facturation, vous
travaillez dans le projet "Facturation" sans toucher au projet "InterfaceUtilisateur".

### Exercice 5 : Créer une structure multi-projets

L'objectif est de créer la structure décrite dans le diagramme ci-dessus.

1. Ouvrez Visual Studio ou Rider.
2. Créez une **solution vide** (Blank Solution). Nommez-la `MaSuperApplication`.
3. Dans l'Explorateur de solutions (Solution Explorer), faites un clic droit sur la solution et ajoutez un **nouveau
   projet**.
4. Choisissez le modèle **Application console** et nommez-le `AppConsole`.
5. Refaites un clic droit sur la solution et ajoutez un second **nouveau projet**.
6. Cette fois, choisissez le modèle **Bibliothèque de classes** (Class Library) et nommez-le `LogiqueMetier`.
7. Observez la hiérarchie dans l'Explorateur de solutions. Vous devriez avoir une solution contenant deux projets.

### Correction exercice 5 {collapsible='true'}

Si vous avez suivi les étapes, votre Explorateur de solutions devrait ressembler à ceci :

```text
Solution 'MaSuperApplication' (2 projets)
├─── AppConsole
│    └── Program.cs
└─── LogiqueMetier
     └── Class1.cs
```

Vous avez maintenant une structure de projet professionnelle prête à être utilisée. Pour l'instant, les deux projets
sont indépendants. Nous allons les lier dans la section suivante.

---

## 2. Créer des Briques Réutilisables : les Bibliothèques de Classes (.dll)

### La magie des briques LEGO®

Pourquoi les LEGO® sont-ils si géniaux ? Parce qu'avec un ensemble de briques standard, vous pouvez construire un
château, un vaisseau spatial ou une voiture. Chaque brique est une unité réutilisable.

Une **bibliothèque de classes** (Class Library) est une brique LEGO® de code. C'est un projet qui regroupe des classes
et des méthodes avec un objectif précis (par exemple, des calculs mathématiques, la gestion de clients, etc.). Il ne
peut pas être exécuté tout seul. À la compilation, il produit un fichier `.dll` (Dynamic-Link Library) que d'autres
projets peuvent ensuite référencer et utiliser.

L'immense avantage ? Vous écrivez le code une seule fois, vous le testez, et ensuite, n'importe quelle application (
console, web, mobile...) peut l'utiliser. C'est le principe de la **réutilisabilité**.

<procedure title="Créer et utiliser une bibliothèque">

1. **Reprenez la solution de l'exercice 5.** Nous avons déjà un projet de bibliothèque `LogiqueMetier`.
2. **Renommez le fichier `Class1.cs`** en `Greeter.cs` pour qu'il soit plus descriptif.
3. **Ajoutez du code à la bibliothèque**. Dans `Greeter.cs`, placez le code suivant :

```c#
   namespace LogiqueMetier
   {
       // Une classe publique est visible depuis d'autres projets.
       public class Greeter
       {
           // Une méthode publique peut être appelée depuis l'extérieur.
           public string GetGreetingMessage(string name)
           {
               return $"Bonjour depuis la bibliothèque, {name} !";
           }
       }
   }
```

4. **Ajoutez une référence**. Le projet `AppConsole` ne connaît pas encore l'existence de `LogiqueMetier`. Il faut les
   lier.
    * Dans l'Explorateur de solutions, faites un clic droit sur `AppConsole` -> `Dépendances` (ou `References`).
    * Choisissez `Ajouter une référence de projet...`.
    * Cochez `LogiqueMetier` et validez.

5. **Utilisez la bibliothèque**. Maintenant, `AppConsole` peut utiliser les classes de `LogiqueMetier`. Modifiez
   `Program.cs` :

```c#
   using System;
   // On doit importer le namespace de notre bibliothèque !
   using LogiqueMetier;

   namespace AppConsole
   {
   class Program
   {
   static void Main(string[] args)
   {
   // On crée une instance de la classe de notre bibliothèque.
   Greeter greeter = new Greeter();
   string message = greeter.GetGreetingMessage("Développeur");

               Console.WriteLine(message);
           }
       }
   }
   ```

6. **Exécutez le projet**. Assurez-vous que `AppConsole` est le projet de démarrage (clic droit ->
   `Définir comme projet de démarrage`), puis lancez-le. Vous devriez voir le message de la bibliothèque s'afficher !

</procedure>

### Exercice 6 : Étendre la bibliothèque

1. Ajoutez une nouvelle classe `Calculator` dans le projet `LogiqueMetier`.
2. Dans cette classe `Calculator`, créez une méthode publique nommée `Add` qui prend deux entiers (`int`) en paramètres
   et retourne leur somme.
3. Dans le `Program.cs` de `AppConsole`, utilisez cette nouvelle classe pour calculer `5 + 7` et afficher le résultat
   dans la console.

### Correction exercice 6 {collapsible='true'}

**1. Nouveau code dans `LogiqueMetier`**

```c#
namespace LogiqueMetier
{
    public class Calculator
    {
        public int Add(int a, int b)
        {
            return a + b;
        }
    }
}
```

**2. Modifications dans `AppConsole`**

```c#
using System;
using LogiqueMetier; // Déjà présent

namespace AppConsole
{
class Program
{
static void Main(string[] args)
{
            // ... code du Greeter ...
            Console.WriteLine("--- Test de la calculatrice ---");

            // On instancie notre nouvelle classe.
            Calculator calculator = new Calculator();
            int sum = calculator.Add(5, 7);

            Console.WriteLine($"Le résultat de 5 + 7 est : {sum}");
        }
    }

}
```

---

## 3. Ne Réinventez pas la Roue : NuGet, le Supermarché du Code

### Le problème de la pâte feuilletée

Imaginez que vous vouliez faire un croissant. Allez-vous passer 8 heures à faire votre propre pâte feuilletée, avec
toutes les étapes de pliage et de repos ? Ou allez-vous au supermarché en acheter un rouleau de qualité, fait par des
experts, pour vous concentrer sur la garniture ?

**NuGet** est le supermarché des développeurs .NET. C'est un immense dépôt en ligne qui contient des centaines de
milliers de "paquets" (des bibliothèques `.dll` prêtes à l'emploi) créés par Microsoft et la communauté mondiale.

Besoin de manipuler des fichiers JSON ? De créer des PDF ? D'afficher de jolis graphiques dans la console ? Il y a un
paquet NuGet pour ça. L'utiliser vous fait gagner un temps fou et vous assure d'utiliser du code robuste et testé par
des milliers d'autres développeurs.

<procedure title="Utiliser un paquet NuGet">

Nous allons utiliser un paquet très populaire et amusant, `Spectre.Console`, qui permet d'améliorer l'apparence de nos
applications console.

1. **Ouvrez le gestionnaire de paquets NuGet**.
    * Dans l'Explorateur de solutions, faites un clic droit sur le projet `AppConsole` (celui qui a besoin du paquet).
    * Sélectionnez `Gérer les paquets NuGet...`.

2. **Recherchez le paquet**.
    * Allez dans l'onglet "Parcourir".
    * Dans la barre de recherche, tapez `Spectre.Console`.
    * Sélectionnez-le dans la liste des résultats.

3. **Installez le paquet**.
    * Cliquez sur le bouton "Installer".
    * Acceptez les licences si nécessaire.

4. **Utilisez le paquet dans votre code**.
    * Modifiez votre `Program.cs` pour utiliser une des fonctionnalités de `Spectre.Console`, comme un affichage de
      texte coloré.

```c#
   using System;
   using LogiqueMetier;
   // On importe le namespace du paquet NuGet !
   using Spectre.Console;

   namespace AppConsole
   {
   class Program
   {
   static void Main(string[] args)
   {
                // ... ancien code ...

               // Utilisation de Spectre.Console pour un affichage plus riche.
               AnsiConsole.MarkupLine(
                   "[bold yellow]Utilisation d'un paquet NuGet ![/]"
               );

               var table = new Table();
               table.AddColumn("[blue]Calcul[/]");
               table.AddColumn("[green]Résultat[/]");

               Calculator calculator = new Calculator();
               table.AddRow("5 + 7", calculator.Add(5, 7).ToString());
               table.AddRow("12 + 8", calculator.Add(12, 8).ToString());

               AnsiConsole.Write(table);
           }
       }
   }
   ```

5. **Exécutez**. Admirez le résultat ! Votre console est maintenant beaucoup plus élégante.

</procedure>

### Exercice 7 : Afficher un titre en ASCII Art

1. Trouvez et installez le paquet NuGet `Figgle`. Ce paquet permet de générer du texte en grand format ASCII Art.
2. Au tout début de votre application `AppConsole`, utilisez `Figgle` pour afficher le titre "Ma Super App" en ASCII
   Art.
3. **Indice :** La documentation de `Figgle` (ou une simple recherche) vous montrera que la classe principale à utiliser
   est `FiggleFonts` et sa méthode `Render`. Par exemple : `Figgle.FiggleFonts.Standard.Render("Mon Titre")`.

### Correction exercice 7 {collapsible='true'}

Après avoir installé le paquet `Figgle` via le gestionnaire NuGet :

```c#
// ... autres using ...
using Spectre.Console;
// On importe le namespace de Figgle.
using Figgle;

namespace AppConsole
{
    class Program
    {
        static void Main(string[] args)
        {
            // Affiche le titre en ASCII Art.
            AnsiConsole.MarkupLine(
                "[cyan]" +
                FiggleFonts.Standard.Render("Ma Super App") +
                "[/]"
            );

            // ... reste du code ...
        }
    }

}
```

---

## 4. Peaufiner pour la Production : Debug vs Release

### La voiture de test et la voiture de série

Quand un constructeur automobile développe une nouvelle voiture, il crée des prototypes. Ces prototypes sont couverts de
capteurs, avec des fils apparents et des ordinateurs pour tout analyser. Ils sont conçus pour être **débogués**. Ils
sont lourds et pas très rapides. C'est notre mode **Debug**.

Une fois que tout est validé, le constructeur lance la production des voitures de série. Elles sont épurées, optimisées
pour la performance et la consommation, et sans aucun capteur visible. C'est notre mode **Release**.

Dans votre IDE, vous avez un menu déroulant qui vous permet de choisir entre ces deux modes :

* **Debug** :
    * **Objectif** : Aider le développeur à trouver les erreurs.
    * N'optimise pas le code pour que le débogage pas à pas corresponde exactement à votre code source.
    * Génère des fichiers d'informations de débogage (`.pdb`) qui font le lien entre le code compilé et votre code
      source. C'est ce qui permet au débogueur de fonctionner.
    * Résultat : plus lent, plus lourd.

* **Release** :
    * **Objectif** : Produire la meilleure version possible pour l'utilisateur final.
    * Applique de nombreuses optimisations au code (par exemple, en réorganisant les instructions pour aller plus vite).
    * Ne génère pas les fichiers de débogage.
    * Résultat : plus rapide, plus léger.

<warning>
**Bonne pratique :** Développez et testez toujours en mode `Debug`. Lorsque vous êtes prêt à livrer votre application à un client ou à la mettre en production, compilez-la en mode `Release`.
</warning>

Vous pouvez voir la différence concrètement. Compilez votre projet en Debug, puis en Release, et allez voir les fichiers
générés dans les dossiers `bin/Debug` et `bin/Release` de votre projet. Vous verrez que le dossier `Debug` contient des
fichiers `.pdb` absents du dossier `Release`.

---

## Travaux Pratiques : Créateur de Fiches de Personnage de Jeu de Rôle

Nous allons combiner toutes les notions vues dans ce module avancé pour créer une petite application qui génère une
fiche de personnage simple pour un jeu de rôle.

### Étape 1 : Structurer la solution

1. Créez une nouvelle solution vide nommée `RolePlayingGame`.
2. Ajoutez-y deux projets :
    * Une **bibliothèque de classes** nommée `GameLogic`.
    * Une **application console** nommée `CharacterSheetGenerator`.
3. Ajoutez une référence de `CharacterSheetGenerator` vers `GameLogic`.

### Étape 2 : Créer la logique du personnage dans la bibliothèque

1. Dans `GameLogic`, créez une classe `Character`.
2. Cette classe doit avoir les propriétés publiques suivantes : `Name` (string), `CharacterClass` (string), `Strength` (
   int), `Dexterity` (int), `Intelligence` (int).
3. Ajoutez un constructeur à la classe `Character` qui accepte un nom et une classe de personnage. Dans ce constructeur,
   initialisez les statistiques (`Strength`, etc.) avec des valeurs aléatoires.
    * **Indice :** Pour générer un nombre aléatoire, utilisez la classe `Random`.
     
   ```c#
     Random random = new Random();
     Strength = random.Next(3, 19); // Génère un nombre entre 3 et 18
     ```

### Étape 3 : Utiliser la logique dans l'application console

1. Dans `CharacterSheetGenerator`, modifiez `Program.cs`.
2. Demandez à l'utilisateur de saisir le nom du personnage et sa classe (Guerrier, Mage, Voleur...).
3. Créez une instance de la classe `Character` de votre bibliothèque `GameLogic` en utilisant les informations saisies.

### Étape 4 : Améliorer l'affichage avec NuGet

1. Ajoutez le paquet NuGet `Spectre.Console` au projet `CharacterSheetGenerator`.
2. Utilisez les composants de `Spectre.Console` (comme `Table` ou `Panel`) pour afficher la fiche de personnage de
   manière élégante, avec ses statistiques.

### Correction du TP {collapsible='true'}

**Étape 2 : Code de la bibliothèque `GameLogic`**

```c#
using System;

namespace GameLogic
{
public class Character
{
public string Name { get; set; }
public string CharacterClass { get; set; }
public int Strength { get; set; }
public int Dexterity { get; set; }
public int Intelligence { get; set; }

        public Character(string name, string characterClass)
        {
            Name = name;
            CharacterClass = characterClass;

            // Génère des statistiques aléatoires pour le personnage.
            Random random = new Random();
            Strength = random.Next(3, 19); // Simule 3d6
            Dexterity = random.Next(3, 19);
            Intelligence = random.Next(3, 19);
        }
    }

}
```

**Étape 3 & 4 : Code de l'application `CharacterSheetGenerator`**

```c#
using System;
using GameLogic; // Notre bibliothèque
using Spectre.Console; // Notre paquet NuGet

namespace CharacterSheetGenerator
{
class Program
{
static void Main(string[] args)
{
AnsiConsole.MarkupLine(
"[bold yellow]Générateur de Fiche de Personnage[/]\n"
);

            // Demande les informations à l'utilisateur
            string name = AnsiConsole.Ask<string>("Quel est le nom du personnage ?");
            string charClass = AnsiConsole.Prompt(
                new SelectionPrompt<string>()
                    .Title("Quelle est sa classe ?")
                    .PageSize(3)
                    .AddChoices(new[] { "Guerrier", "Mage", "Voleur" })
            );

            // Crée le personnage en utilisant notre bibliothèque
            Character newCharacter = new Character(name, charClass);

            // Affiche la fiche de personnage
            var panel = new Panel(
                $"[bold]Force[/]: {newCharacter.Strength}\n" +
                $"[bold]Dextérité[/]: {newCharacter.Dexterity}\n" +
                $"[bold]Intelligence[/]: {newCharacter.Intelligence}"
            )
            {
                Header = new PanelHeader(
                    $"[white]{newCharacter.Name}, le {newCharacter.CharacterClass}[/]"
                ),
                Border = BoxBorder.Rounded,
                BorderColor = Color.Green
            };

            AnsiConsole.Write(panel);
        }
    }

}
```

---

## Auto-évaluation

1. **QCM : Quel type de fichier est produit par la compilation d'un projet de type "Bibliothèque de classes" ?**
   - a) `.exe`
   - b) `.sln`
   - c) `.dll`
   - d) `.csproj`

2. **Question ouverte :** Expliquez avec vos propres mots pourquoi il est utile de séparer une application en plusieurs
   projets au sein d'une même solution.

3. **QCM : Qu'est-ce que NuGet ?**
   - a) Un débogueur pour le code .NET.
   - b) Le nom du compilateur C#.
   - c) Un éditeur de code concurrent de Visual Studio.
   - d) Un gestionnaire de paquets pour ajouter des bibliothèques tierces à un projet.

4. **Question ouverte :** Quand devriez-vous compiler votre projet en mode `Release` plutôt qu'en mode `Debug`, et
   pourquoi ?

5. **QCM : Pour utiliser une classe `MaClasse` définie dans un projet `MaBibliotheque` depuis un projet `MonApp`, quelle
   est la première étape indispensable ?**
   - a) Copier le code de `MaClasse` dans le projet `MonApp`.
   - b) Ajouter une référence de projet de `MonApp` vers `MaBibliotheque`.
   - c) Compiler `MonApp` en mode Release.
   - d) Renommer `MonApp` en `MaBibliotheque`.

---

## Conclusion : Vous êtes maintenant un Architecte !

Au cours de ce module avancé, vous avez dépassé le stade de simple maçon pour endosser le rôle d'architecte et de chef
de chantier. Vous ne vous contentez plus d'écrire du code, vous le structurez, l'organisez et l'assemblez de manière
professionnelle.

Vous savez désormais :

* **Organiser** vos applications en solutions et projets, une pratique essentielle pour la maintenabilité.
* **Construire** vos propres briques de code réutilisables avec les bibliothèques de classes.
* **Gagner en productivité** en intégrant des composants externes via NuGet, vous appuyant sur le travail de la
  communauté.
* **Préparer** votre code pour sa diffusion en choisissant le mode de compilation approprié.

Ces compétences sont le socle sur lequel reposent toutes les applications .NET d'envergure. Vous êtes fin prêt à plonger
dans les profondeurs du langage C# lui-même, en sachant que vous saurez structurer vos futures créations de manière
robuste et évolutive.

## Suggestions de projets pour pratiquer

1. **Validateur de Formulaire Simple (Niveau : Débutant)**
    * **Description** : Créez une solution avec une bibliothèque de classes `Validators` et une application console
      `ValidatorApp`. La bibliothèque contiendra des méthodes pour valider des entrées (ex:
      `IsEmailValid(string email)`, `IsPasswordStrong(string password)`). L'application console demandera à l'
      utilisateur un email et un mot de passe et utilisera la bibliothèque pour lui dire s'ils sont valides.
    * **Piste technique** : La validation peut être simple au début (ex: un email doit contenir un '@', un mot de passe
      doit faire plus de 8 caractères). La complexité peut augmenter par la suite.

2. **Petit Moteur de Blog en Console (Niveau : Intermédiaire)**
    * **Description** : Créez une solution avec une bibliothèque `Blog.Core` et une application console
      `Blog.ConsoleApp`. `Blog.Core` définira les classes `Post` (Titre, Contenu, Auteur, Date) et `BlogEngine` (qui
      gère une liste de `Post`). L'application console permettra d'ajouter un nouvel article ou de lister tous les
      articles existants.
    * **Piste technique** : Utilisez une `List<Post>` statique dans `BlogEngine` pour stocker les articles en mémoire.
      Utilisez `Spectre.Console` pour afficher joliment la liste des articles dans un tableau.