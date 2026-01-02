# Module 4 : Écrire du Code Robuste et Flexible - L'essentiel

## Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Écrire** du code réutilisable et sécurisé au niveau du type grâce aux **Génériques**.
* **Créer** vos propres classes et méthodes génériques.
* **Gérer** les erreurs d'exécution de manière propre et contrôlée avec la gestion des **exceptions**.
* **Comprendre** le fonctionnement du **Garbage Collector** et savoir libérer correctement les ressources non managées
  avec `IDisposable` et le bloc `using`.

## Introduction : Devenir le Bibliothécaire Expert

Imaginez que vous êtes le bibliothécaire en chef d'une immense bibliothèque. Votre travail ne consiste pas seulement à
ranger des livres, mais à concevoir un système qui fonctionne parfaitement.

1. Vous avez besoin d'un système de rayonnage qui peut s'adapter à n'importe quel type de document (romans, BD,
   encyclopédies) sans les mélanger. C'est le rôle des **Génériques**.
2. Vous devez avoir une procédure en cas d'imprévu. Que faire si un lecteur demande un livre qui n'existe pas, ou si une
   page est arrachée ? C'est la **gestion des exceptions**.
3. Enfin, vous devez gérer les ressources. Les journaux du jour peuvent être jetés le soir (gestion automatique par le *
   *Garbage Collector**), mais un manuscrit rare emprunté à un autre musée doit être retourné en suivant une procédure
   stricte (gestion manuelle des ressources avec **`IDisposable`**).

Ce module vous donne les compétences de ce bibliothécaire expert : créer des systèmes organisés, résilients et
efficaces.

## 1. La Boîte à Outils Universelle : Les Génériques (Generics)

### Le problème : une boîte à outils qui mélange tout

Avant les génériques, C# possédait des collections qui stockaient tout sous le type `object`, le parent universel de
tous les autres types. C'était comme jeter tous vos outils — marteaux, vis, scies — dans une seule grande caisse en
vrac.

```c#
// L'ancienne façon de faire (System.Collections)
var mixedBox = new System.Collections.ArrayList();
mixedBox.Add(10); // Un entier
mixedBox.Add("Hello"); // Une chaîne de caractères
mixedBox.Add(new Car("blue")); // Un objet complexe !

// Pour récupérer un outil, il faut deviner son type et le "caster" (convertir).
int myNumber = (int) mixedBox[0]; // Ok.
// int anotherNumber = (int) mixedBox[1]; // Plante à l'exécution ! C'est un string !
```

C'était dangereux : vous pouviez vous tromper de type, et l'erreur n'apparaissait qu'à l'exécution.

### La solution : des conteneurs spécialisés

Les **Génériques** sont comme des boîtes à outils avec des compartiments sur mesure. Vous déclarez le type de contenu
que la boîte peut contenir au moment de sa création. Le `T` dans `List<T>` est un paramètre de type, une sorte de "
variable" qui sera remplacée par un vrai type (`int`, `string`, `Car`...) à l'utilisation.

Le compilateur peut alors vérifier que vous ne mettez que le bon type d'outil dans la bonne boîte. La sécurité est
assurée **à la compilation**, pas à l'exécution.

### Créer ses propres génériques

On peut aussi créer nos propres classes et méthodes génériques. C'est incroyablement puissant pour créer des composants
réutilisables.

```c#
using System;

// Une classe 'Box' qui peut contenir n'importe quel type d'objet <T>.
public class Box<T>
{
    // Le contenu est du type T.
    private T _content;

    public Box(T content)
    {
        _content = content;
    }

    public T OpenBox()
    {
        return _content;
    }
}

class Program
{
    static void Main(string[] args)
    {
        // On crée une boîte spécifiquement pour les entiers.
        var numberBox = new Box<int>(123);
        int numberInBox = numberBox.OpenBox(); // Pas besoin de cast !
        Console.WriteLine($"La boîte à nombres contient : {numberInBox}");

        // On crée une autre boîte pour les chaînes de caractères.
        var stringBox = new Box<string>("Secret message");
        string messageInBox = stringBox.OpenBox();
        Console.WriteLine($"La boîte à messages contient : '{messageInBox}'");
        
        // Le compilateur nous protège ! La ligne suivante ne compilera pas.
        // var wrongBox = new Box<int>("hello"); // Erreur !
    }
}
```

### Exercice 1 : Un utilitaire d'affichage générique

Créez une méthode `static void Display<T>(T value)` qui prend un paramètre de n'importe quel type et l'affiche dans la
console en précisant son type.

Par exemple, `Display(101)` devrait afficher "Valeur: 101, Type: System.Int32".
`Display("test")` devrait afficher "Valeur: test, Type: System.String".

**Indice :** Vous pouvez obtenir le type d'un objet avec la méthode `objet.GetType()`.

### Correction exercice 1 {collapsible='true'}

```c#
using System;

class GenericDisplay
{
    // La méthode est déclarée avec un paramètre de type <T>.
    static void Display<T>(T value)
    {
        // On peut utiliser .GetType() sur n'importe quel objet,
        // même s'il est de type générique T.
        Console.WriteLine($"Valeur: {value}, Type: {value.GetType()}");
    }

    static void Main(string[] args)
    {
        Display(101);
        Display("test");
        Display(3.14);
        Display(true);
    }
}
```

---

## 2. Gérer les Imprévus : La Gestion des Exceptions

### Le plan B du programmeur

Votre code ne se déroulera pas toujours comme prévu. L'utilisateur peut entrer du texte au lieu d'un nombre, un fichier
que vous voulez lire peut ne pas exister, le réseau peut être coupé... Si vous ne prévoyez pas ces cas, votre
application va "planter".

Une **exception** est un signal d'erreur qui interrompt le flux normal du programme. La gestion des exceptions est
votre "plan B" : une procédure pour intercepter ce signal et réagir de manière contrôlée au lieu de tout arrêter
brutalement. C'est le bloc `try-catch-finally`.

* `try` : Vous placez ici le code "à risque", celui qui pourrait lancer une exception.
* `catch` : Si une exception se produit dans le bloc `try`, le programme saute immédiatement au bloc `catch`
  correspondant. C'est votre plan d'urgence.
* `finally` : Ce bloc est **toujours** exécuté, qu'une exception ait eu lieu ou non. C'est parfait pour le nettoyage (
  fermer un fichier, libérer une ressource...).

```c#
using System;

class ExceptionHandling
{
    static void Main(string[] args)
    {
        Console.Write("Entrez un nombre pour le diviser par 100 : ");
        string userInput = Console.ReadLine() ?? "";

        try
        {
            // Code à risque : la conversion peut échouer, la division aussi.
            int number = int.Parse(userInput);
            double result = 100.0 / number;
            Console.WriteLine($"Le résultat est : {result}");
        }
        catch (FormatException)
        {
            // Ce bloc est exécuté si int.Parse échoue.
            Console.WriteLine("Erreur : Ce n'est pas un nombre valide !");
        }
        catch (DivideByZeroException)
        {
            // Ce bloc est exécuté si l'utilisateur entre 0.
            Console.WriteLine("Erreur : Impossible de diviser par zéro !");
        }
        catch (Exception ex) // 'Exception' est le type de base de toutes les erreurs.
        {
            // Ce bloc attrape toutes les autres erreurs imprévues.
            Console.WriteLine($"Une erreur inattendue est survenue : {ex.Message}");
        }
        finally
        {
            // Ce code s'exécute toujours.
            Console.WriteLine("Fin de la tentative de calcul.");
        }
    }
}
```

<tip>
**Bonne pratique :** Soyez aussi spécifique que possible dans vos blocs `catch`. Attraper `Exception` est utile comme filet de sécurité final, mais attraper `FormatException` ou `FileNotFoundException` vous permet de réagir différemment à chaque type d'erreur.
</tip>

### Exercice 2 : Calculateur de moyenne sécurisé

Le code suivant demande une liste de nombres (séparés par des virgules), les additionne et calcule la moyenne. Il est
fragile et plantera si l'utilisateur entre des données incorrectes.
Votre mission : ajoutez la gestion des exceptions pour le rendre robuste. Il doit gérer les cas où l'entrée n'est pas un
nombre valide.

```c#
// Code de départ à sécuriser
string input = "10,20,abc,40";
string[] numberStrings = input.Split(',');
double sum = 0;
foreach (var s in numberStrings)
{
    sum += double.Parse(s.Trim());
}
Console.WriteLine($"La moyenne est : {sum / numberStrings.Length}");
```

### Correction exercice 2 {collapsible='true'}

```c#
using System;
using System.Collections.Generic;

class SafeAverageCalculator
{
    static void Main(string[] args)
    {
        string input = "10,20,abc,40";
        string[] numberStrings = input.Split(',');
        
        var validNumbers = new List<double>();
        double sum = 0;

        foreach (var s in numberStrings)
        {
            try
            {
                // On essaie de convertir chaque morceau.
                double number = double.Parse(s.Trim());
                validNumbers.Add(number);
                sum += number;
            }
            catch (FormatException)
            {
                // Si la conversion échoue, on affiche un avertissement
                // et on continue la boucle.
                Console.WriteLine($"Avertissement: '{s}' n'est pas un nombre valide et sera ignoré.");
            }
        }

        if (validNumbers.Count > 0)
        {
            Console.WriteLine($"La moyenne des nombres valides est : {sum / validNumbers.Count}");
        }
        else
        {
            Console.WriteLine("Aucun nombre valide n'a été fourni.");
        }
    }
}
```

---

## 3. Le Nettoyage Automatique et Manuel : GC et `IDisposable`

### La magie de la mémoire managée

En C# et .NET, vous n'avez quasiment jamais à vous soucier de libérer la mémoire. Le **Garbage Collector (GC)** est un
processus qui s'exécute en arrière-plan. Il identifie les objets en mémoire qui ne sont plus utilisés (plus aucune
variable ne pointe vers eux) et libère automatiquement l'espace qu'ils occupaient. C'est pour cela qu'il n'y a pas de
`delete` ou `free` en C#.

### Le problème : les ressources "hors de portée" du GC

Le GC est excellent pour la mémoire, mais il ne sait pas comment gérer les ressources externes, dites **non managées** :

* Les fichiers ouverts (`FileStream`)
* Les connexions réseau (`Socket`)
* Les connexions à une base de données (`SqlConnection`)
* Les handles de fenêtres, etc.

Si vous ouvrez un fichier et que vous oubliez de le fermer, il peut rester verrouillé, même si l'objet qui le gérait a
été "nettoyé" par le GC.

### La solution : le contrat `IDisposable` et le bloc `using`

La solution est un contrat standard : l'interface `IDisposable`. Une classe qui gère une ressource non managée doit
implémenter cette interface, qui ne contient qu'une seule méthode : `Dispose()`. Cette méthode est l'endroit où l'on
place le code de nettoyage (fermer le fichier, la connexion, etc.).

Cependant, appeler `Dispose()` manuellement est risqué. Que se passe-t-il si une exception se produit avant l'appel ? La
ressource ne sera jamais libérée.

C'est pourquoi C# offre une syntaxe bien plus sûre et élégante : le bloc `using`.

```c#
// La syntaxe 'using' garantit que la méthode .Dispose() de l'objet
// sera appelée à la fin du bloc, quoi qu'il arrive (même si une
// exception est levée).
using (var reader = new StreamReader("mon_fichier.txt"))
{
    string line = reader.ReadLine();
    // ... travail avec le fichier ...
} 
// Ici, reader.Dispose() a été appelé automatiquement,
// et le fichier est fermé.
```

Le bloc `using` est essentiellement un sucre syntaxique pour un bloc `try...finally` où le `finally` appelle
`Dispose()`.

<warning>
**Règle d'or :** Si une classe implémente `IDisposable`, vous devriez presque toujours l'utiliser à l'intérieur d'un bloc `using`.
</warning>

### Exercice 3 : Écriture sécurisée dans un fichier

Écrivez un programme qui demande à l'utilisateur son nom et l'écrit dans un fichier `user.txt`. Votre code doit garantir
que le fichier est correctement fermé à la fin de l'opération, en utilisant la bonne pratique que nous venons de voir.

**Indice :** La classe `StreamWriter` permet d'écrire dans un fichier et implémente `IDisposable`.

### Correction exercice 3 {collapsible='true'}

```c#
using System;
using System.IO; // Nécessaire pour les classes de fichiers

class SafeFileWriter
{
    static void Main(string[] args)
    {
        Console.Write("Veuillez entrer votre nom : ");
        string userName = Console.ReadLine() ?? "Utilisateur inconnu";

        try
        {
            // On crée le StreamWriter à l'intérieur d'un bloc 'using'.
            using (var writer = new StreamWriter("user.txt"))
            {
                writer.WriteLine($"Nom de l'utilisateur : {userName}");
                Console.WriteLine("Nom écrit dans user.txt avec succès.");
            } 
            // A la sortie de ce bloc, writer.Dispose() est appelé et le
            // fichier est fermé et sauvegardé.
        }
        catch (Exception ex)
        {
            // On gère les erreurs potentielles (ex: droits d'écriture)
            Console.WriteLine($"Impossible d'écrire dans le fichier : {ex.Message}");
        }
    }
}
```

---

## Travaux Pratiques : Un Mini-Logger de Fichiers Générique

Combinons les trois concepts pour créer un logger simple, robuste et réutilisable.

### Étape 1 : Le Logger générique

Créez une classe générique `FileLogger<T>` qui sera responsable de logger des messages dans un fichier.

* Elle aura un champ privé `_filePath` de type `string`.
* Son constructeur acceptera le chemin du fichier de log.

### Étape 2 : La méthode de log

Dans `FileLogger<T>`, créez une méthode `Log(T message)`. Cette méthode doit :

1. Ouvrir le fichier de log en mode "ajout" (`append`). Pour cela, le constructeur de `StreamWriter` a une surcharge :
   `new StreamWriter(path, append: true)`.
2. Écrire une ligne formatée dans le fichier, par exemple :
   `"[Date et Heure] - [Type du message] - Message: [message]"`.
3. Toute l'opération d'écriture doit être **sécurisée** :
    * Utilisez un bloc `using` pour garantir la fermeture du `StreamWriter`.
    * Encadrez le tout dans un bloc `try-catch` pour gérer les `IOExceptions` (par exemple, si le disque est plein ou le
      chemin est invalide).

### Étape 3 : Utilisation du logger

Dans votre méthode `Main` :

1. Créez une instance de `FileLogger<string>` pour logger des messages textuels. Appelez sa méthode `Log` plusieurs
   fois.
2. Créez une instance de `FileLogger<int>` pour logger des codes d'erreur numériques. Appelez sa méthode `Log`.
3. Vérifiez le contenu du fichier de log pour voir si tout a bien été écrit.

### Correction du TP {collapsible='true'}

```c#
using System;
using System.IO;

// --- Étape 1: Le Logger Générique ---
public class FileLogger<T>
{
    private readonly string _filePath;

    public FileLogger(string filePath)
    {
        _filePath = filePath;
    }

    // --- Étape 2: La Méthode de Log Robuste ---
    public void Log(T message)
    {
        try
        {
            // Le 'using' garantit que le fichier sera fermé.
            using (var writer = new StreamWriter(_filePath, append: true))
            {
                string logEntry = 
                    $"[{DateTime.Now}] - [{typeof(T).Name}] - Message: {message}";
                writer.WriteLine(logEntry);
            }
        }
        catch (IOException ex)
        {
            // Le 'try-catch' gère les erreurs d'écriture.
            Console.WriteLine($"Erreur critique du logger: {ex.Message}");
        }
    }
}

class Program
{
    static void Main(string[] args)
    {
        string logFilePath = "application.log";

        // --- Étape 3: Utilisation avec différents types ---
        Console.WriteLine($"Les logs sont écrits dans {Path.GetFullPath(logFilePath)}");

        var infoLogger = new FileLogger<string>(logFilePath);
        infoLogger.Log("Démarrage de l'application.");
        infoLogger.Log("Traitement des données en cours...");
        
        var errorLogger = new FileLogger<int>(logFilePath);
        errorLogger.Log(404); // Log d'un code d'erreur

        infoLogger.Log("Arrêt de l'application.");
    }
}
```

---

## Auto-évaluation

1. **QCM : Quel est le principal avantage des génériques (`List<T>`) par rapport aux anciennes
   collections (`ArrayList`) ?**
   - a) Elles sont plus rapides à l'exécution.
   - b) Elles permettent de stocker des types de données différents dans la même collection.
   - c) Elles offrent la sécurité de type à la compilation.
   - d) Elles utilisent moins de mémoire.

2. **Question ouverte :** Expliquez le rôle des blocs `try`, `catch` et `finally`. Dans quel ordre sont-ils exécutés en
   cas d'erreur ? Et sans erreur ?

3. **QCM : Le bloc `using` peut être utilisé avec n'importe quelle classe. Vrai ou Faux ?**
   - a) Vrai, c'est une fonctionnalité universelle du langage.
   - b) Faux, la classe doit implémenter l'interface `IDisposable`.
   - c) Vrai, mais seulement si la classe a un constructeur public.
   - d) Faux, il ne fonctionne qu'avec les classes du `namespace System.IO`.

4. **Question ouverte :** Qu'est-ce que le Garbage Collector (GC) ? Citez un exemple de ressource qu'il ne peut pas
   gérer automatiquement.

5. **QCM : Que se passe-t-il si une exception est levée à l'intérieur d'un bloc `try` et qu'aucun bloc `catch`
   correspondant n'est trouvé ?**
   - a) Le programme ignore l'erreur et continue.
   - b) Le bloc `finally` n'est pas exécuté.
   - c) L'exception "remonte" dans la pile d'appels jusqu'à ce qu'un `catch` soit trouvé, ou le programme plante.
   - d) Le compilateur génère une erreur.

---

## Conclusion de la première partie

Vous venez d'acquérir trois compétences fondamentales pour écrire du code de qualité professionnelle. Votre code n'est
plus seulement fonctionnel, il est maintenant :

* **Adaptable et Sûr** grâce aux génériques, qui vous permettent de créer des composants réutilisables sans sacrifier la
  sécurité de type.
* **Résilient** grâce à la gestion des exceptions, qui vous donne le contrôle sur les erreurs et empêche vos
  applications de planter de manière inattendue.
* **Efficace** grâce à votre compréhension du GC et à votre maîtrise de la gestion des ressources, assurant que vos
  applications ne monopolisent pas les ressources système.

Dans la partie "Pour aller plus loin", nous explorerons des fonctionnalités de C# encore plus avancées comme les
délégués, les événements et les expressions lambda, qui sont les clés de la programmation événementielle et
fonctionnelle en C#.

## Suggestions de projets pour pratiquer

1. **Utilitaire de Copie de Fichiers Robuste (Niveau : Débutant)**
    * **Description** : Créez une application console qui demande un fichier source et un fichier de destination et
      copie le contenu.
    * **Piste technique** : Utilisez `File.ReadAllText` et `File.WriteAllText` (ou `StreamReader`/`StreamWriter` pour de
      gros fichiers). Encadrez toute l'opération dans un `try-catch` pour gérer les `FileNotFoundException`,
      `IOException`, et autres erreurs potentielles.

2. **Convertisseur de Données CSV Générique (Niveau : Intermédiaire)**
    * **Description** : Créez une classe générique `CsvConverter<T>` qui peut prendre une `List<T>` et la convertir en
      une chaîne de caractères au format CSV.
    * **Piste technique** : C'est un défi intéressant qui utilise la "réflexion" (une technique avancée) pour obtenir
      les noms des propriétés de `T` et en faire les en-têtes du CSV. Pour une version plus simple, vous pourriez passer
      une fonction (lambda) en paramètre qui sait comment convertir un objet `T` en ligne de CSV. Utilisez la gestion
      d'exceptions pour les erreurs d'écriture de fichier.