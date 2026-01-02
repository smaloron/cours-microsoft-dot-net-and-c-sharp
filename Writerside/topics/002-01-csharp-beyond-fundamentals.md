# Module 2 : Au-delà des Fondamentaux de C# - Pour aller plus loin

## Objectifs pédagogiques

À la fin de cette section, vous serez capable de :

* **Manipuler** des ensembles de données grâce aux collections les plus courantes (`Array`, `List<T>`,
  `Dictionary<TKey, TValue>`).
* **Créer** des méthodes plus flexibles grâce à la surcharge et aux paramètres spéciaux (`ref`, `out`).
* **Comprendre** la différence cruciale entre le passage de paramètres par valeur et par référence.
* **Écrire** du code plus robuste en gérant la possibilité de valeurs `null`.

## Introduction : De la Liste de Courses à la Gestion d'Entrepôt

Dans la première partie, nous avons appris à cuisiner avec des ingrédients individuels. Mais que se passe-t-il quand
vous devez gérer non pas une pomme, mais un cageot entier ? Ou quand vous devez consulter un carnet d'adresses pour
trouver un numéro ? Gérer des ensembles de données est au cœur de presque toutes les applications.

Cette section vous fera passer de la simple manipulation d'ingrédients à la gestion d'un entrepôt complet. Nous allons
découvrir les "rayonnages" et les "systèmes de classement" du code : les **collections**. Nous apprendrons aussi des
techniques avancées pour que nos "recettes" (méthodes) soient plus polyvalentes et plus sûres, capables de manipuler ces
ensembles de données sans risque de "casse" (erreurs). C'est le passage de l'artisanat à la logistique logicielle.

## 1. Gérer des Ensembles : Les Collections

### Du sac de courses au rayonnage intelligent

Quand vous faites vos courses, vous pourriez mettre chaque article dans un sac séparé. Ce n'est pas pratique. Vous
utilisez un seul grand sac ou un caddie. Les collections sont les "caddies" de C#. Elles permettent de stocker et de
manipuler plusieurs éléments ensemble.

Il existe plusieurs types de collections, chacune adaptée à un besoin spécifique, comme différents types de rangements
dans un entrepôt.

<tabs>

<tab title="Array (Tableau)">

<p>
Le tableau est le rayonnage le plus simple : une série de casiers de <b>taille fixe</b>. Une fois que vous avez décidé qu'il y aura 10 casiers, vous ne pouvez ni en ajouter ni en enlever. C'est rapide, mais rigide.
</p>

<code-block lang="c#">
// Un tableau de 4 entiers. La taille est fixée à la création.
int[] scores = new int[4];
scores[0] = 15;
scores[1] = 20;
// scores[4] = 10; // Erreur ! L'index est hors des limites.

// On peut aussi l'initialiser directement.
string[] days = { "Lundi", "Mardi", "Mercredi" };
Console.WriteLine($"Le premier jour est {days[0]}.");
</code-block>
</tab>
<tab title="List<T> (Liste Générique)">
<p>
La <code>List&lt;T&gt;</code> est le "sac de courses magique". C'est la collection la plus utilisée. Sa <b>taille est dynamique</b> : vous pouvez ajouter et retirer des éléments à volonté. Le <code>&lt;T&gt;</code> signifie qu'elle est "générique" : vous précisez le type d'éléments qu'elle contiendra (<code>List&lt;string&gt;</code>, <code>List&lt;int&gt;</code>, etc.), ce qui garantit la sécurité de type.
</p>

```c#
// Une liste qui ne peut contenir que des chaînes de caractères.
List<string> tasks = new List<string>();

// Ajouter des éléments
tasks.Add("Acheter du pain");
tasks.Add("Apprendre C#");
tasks.Add("Faire le TP");

// Accéder à un élément par son index (commence à 0)
Console.WriteLine($"Première tâche : {tasks[0]}");

// Retirer un élément
tasks.Remove("Acheter du pain");

// Parcourir la liste
foreach (var task in tasks)
{
Console.WriteLine($"- {task}");
}
Console.WriteLine($"Nombre de tâches restantes : {tasks.Count}");
```


</tab>
<tab title="Dictionary<TKey, TValue> (Dictionnaire)">
<p>
Le dictionnaire est votre "carnet d'adresses" ou "répertoire téléphonique". Il ne stocke pas les éléments dans un ordre précis, mais les associe à une <b>clé unique</b>. C'est extrêmement rapide pour retrouver un élément si vous connaissez sa clé.
</p>


```c#
// Un dictionnaire où la clé est un 'string' (le nom)
// et la valeur est un 'int' (le numéro de téléphone).
var phoneBook = new Dictionary<string, int>();

// Ajouter des entrées
phoneBook["Alice"] = 123456;
phoneBook["Bob"] = 987654;

// Retrouver une valeur grâce à sa clé
Console.WriteLine($"Le numéro de Bob est : {phoneBook["Bob"]}");

// Vérifier si une clé existe avant de l'utiliser
if (phoneBook.ContainsKey("Charlie"))
{
Console.WriteLine(phoneBook["Charlie"]);
}
else
{
Console.WriteLine("Charlie n'est pas dans le répertoire.");
}
```

</tab>
</tabs>

### Exercice 4 : Gestion d'une liste d'invités

1. Créez une `List<string>` pour stocker les noms des invités à une fête.
2. Ajoutez trois invités à la liste : "Alice", "Bob", et "Charlie".
3. Affichez le nombre total d'invités.
4. Vérifiez si un invité nommé "David" est dans la liste. S'il n'y est pas, ajoutez-le.
5. Finalement, "Bob" ne peut pas venir. Retirez-le de la liste.
6. Affichez la liste finale de tous les invités, un par ligne.

### Correction exercice 4 {collapsible='true'}

```c#
using System;
using System.Collections.Generic; // Important pour utiliser List<>

class GuestListManager
{
    static void Main(string[] args)
    {
        // 1. Création de la liste
        List<string> guests = new List<string>();

        // 2. Ajout des invités initiaux
        guests.Add("Alice");
        guests.Add("Bob");
        guests.Add("Charlie");

        // 3. Affichage du nombre d'invités
        Console.WriteLine($"Nombre d'invités : {guests.Count}");

        // 4. Vérification et ajout de David
        if (!guests.Contains("David"))
        {
            Console.WriteLine("David n'était pas sur la liste. Ajoutons-le.");
            guests.Add("David");
        }

        // 5. Retrait de Bob
        guests.Remove("Bob");
        Console.WriteLine("Bob a été retiré de la liste.");

        // 6. Affichage de la liste finale
        Console.WriteLine("\nListe finale des invités :");
        foreach (var guest in guests)
        {
            Console.WriteLine($"- {guest}");
        }
    }
}
```

---

## 2. Maîtriser les Signatures de Méthodes

### Le couteau suisse multifonction

Parfois, une recette doit s'adapter. "Faire une vinaigrette" peut se faire avec juste de l'huile et du vinaigre, ou en
ajoutant de la moutarde, ou en ajoutant moutarde et miel. C'est la même action de base, mais avec des "ingrédients"
différents. En C#, on peut obtenir ce comportement grâce à la **surcharge de méthode**.

### La Surcharge de Méthodes (Overloading)

La surcharge consiste à définir plusieurs méthodes avec le **même nom**, mais avec des **signatures de paramètres
différentes** (soit un nombre de paramètres différent, soit des types différents).

```c#
class Greeter
{
    // Méthode 1: sans paramètre
    public void SayHello()
    {
        Console.WriteLine("Bonjour !");
    }

    // Méthode 2: surchargée avec un paramètre 'string'
    public void SayHello(string name)
    {
        Console.WriteLine($"Bonjour, {name} !");
    }

    // Méthode 3: surchargée avec un 'string' et un 'int'
    public void SayHello(string name, int repeat)
    {
        for (int i = 0; i < repeat; i++)
        {
            Console.WriteLine($"Bonjour, {name} ! ({i + 1})");
        }
    }
}
```

### Passage par Valeur vs. par Référence (`ref` et `out`)

C'est un concept crucial. Imaginez que vous donnez une recette à un ami.

* **Par valeur (défaut)** : Vous lui donnez une *photocopie*. Il peut écrire dessus, la modifier, cela n'affectera
  jamais votre recette originale.
* **Par référence (`ref`)** : Vous lui donnez votre *carnet original*. Toutes les modifications qu'il fera seront
  permanentes.

Par défaut, les types simples (`int`, `double`, `bool`...) sont passés **par valeur**. Pour les forcer à être passés par
référence, on utilise le mot-clé `ref`.

Le mot-clé `out` est similaire à `ref`, mais il est utilisé quand une méthode doit "retourner" plusieurs valeurs. Le
paramètre `out` n'a pas besoin d'être initialisé avant d'être passé à la méthode, mais la méthode *doit* lui assigner
une valeur.

```c#
using System;

class RefAndOutExample
{
    static void Main(string[] args)
    {
        int myValue = 10;
        Console.WriteLine($"Avant : {myValue}");
        
        // On passe une 'photocopie' de myValue.
        TryToModifyValue(myValue);
        Console.WriteLine($"Après (par valeur) : {myValue}"); // Reste 10

        // On passe la référence (l'original). Notez le 'ref'.
        ModifyValueWithRef(ref myValue);
        Console.WriteLine($"Après (par ref) : {myValue}"); // Devient 20

        // Utilisation de 'out' pour obtenir plusieurs résultats.
        string text = "123,456";
        int parsedX, parsedY;
        if (TryParseCoordinates(text, out parsedX, out parsedY))
        {
            Console.WriteLine($"Coordonnées : X={parsedX}, Y={parsedY}");
        }
    }

    static void TryToModifyValue(int number)
    {
        number = 99; // Ne modifie que la copie locale.
    }

    static void ModifyValueWithRef(ref int number)
    {
        number = 20; // Modifie la variable originale.
    }

    // Une méthode qui "retourne" un booléen et deux entiers.
    static bool TryParseCoordinates(string input, out int x, out int y)
    {
        x = 0; // Les paramètres 'out' doivent être initialisés.
        y = 0;
        string[] parts = input.Split(',');
        if (parts.Length == 2)
        {
            return int.TryParse(parts[0], out x) &&
                   int.TryParse(parts[1], out y);
        }

        return false;
    }
}
```

### Exercice 5 : Échanger deux valeurs

Créez une méthode `Swap` qui prend deux variables entières en paramètres et échange leurs valeurs. Par exemple, si
`a = 5` et `b = 10`, après avoir appelé `Swap(a, b)`, `a` doit valoir `10` et `b` doit valoir `5`.
Vous devrez utiliser un des mots-clés que nous venons de voir pour que cela fonctionne. Lequel et pourquoi ?

### Correction exercice 5 {collapsible='true'}

Il faut utiliser le mot-clé `ref`. Sans lui, la méthode `Swap` ne travaillerait que sur des copies des valeurs de `a` et
`b`, et les variables originales dans `Main` ne seraient jamais modifiées.

```c#
using System;

class SwapValues
{
    static void Main(string[] args)
    {
        int a = 5;
        int b = 10;
        Console.WriteLine($"Avant : a = {a}, b = {b}");

        Swap(ref a, ref b);

        Console.WriteLine($"Après : a = {a}, b = {b}");
    }

    // On utilise 'ref' pour modifier les variables originales.
    static void Swap(ref int val1, ref int val2)
    {
        // On a besoin d'une variable temporaire pour stocker
        // une des valeurs pendant l'échange.
        int temp = val1;
        val1 = val2;
        val2 = temp;
    }
}
```

---

## 3. Gérer l'Absence d'Information : `null`

### Le colis vide

Imaginez que vous attendiez un colis. Une variable, c'est comme l'étiquette sur votre boîte aux lettres qui dit "Colis
pour M. Durand".

* Si le colis est là, l'étiquette pointe vers un objet réel.
* Mais si le colis n'est pas encore arrivé, ou a été perdu, vers quoi pointe l'étiquette ? Elle pointe vers "rien". En
  C#, ce "rien" s'appelle `null`.

Tenter d'utiliser un objet qui est `null` (par exemple, essayer d'ouvrir le colis vide) provoque l'erreur la plus
célèbre et la plus frustrante : la `NullReferenceException`.

Les versions modernes de C# nous aident à éviter cela. On peut déclarer qu'une variable a le droit d'être `null` en
ajoutant un `?` à son type (`string?`).

### Outils pour manipuler `null` en toute sécurité

C# fournit des opérateurs très pratiques pour gérer `null` de manière concise.

* **Opérateur de navigation sécurisée (`?.`)** : Tente d'accéder à un membre uniquement si l'objet n'est pas `null`.
  Sinon, il retourne `null` sans planter.
* **Opérateur de coalescence des nuls (`??`)** : Fournit une valeur par défaut si une variable est `null`.

<code-block lang="c#">
// On indique que 'middleName' a le droit d'être null.
string? middleName = null; 
string firstName = "John";

// Ancien style (verbeux)
int length = 0;
if (middleName != null)
{
length = middleName.Length;
}

// Avec l'opérateur ?. (moderne et concis)
// Si middleName est null, middleName?.Length retourne null
// au lieu de planter.
int? lengthOrNull = middleName?.Length;

// Avec l'opérateur ?? pour fournir une valeur par défaut.
// "Si middleName est null, utilise 'N/A' à la place."
string displayName = middleName ?? "N/A";
Console.WriteLine($"Nom à afficher : {displayName}");

// On peut les combiner !
// "Donne-moi la longueur de middleName. Si middleName est null,
// considère la longueur comme étant 0."
int safeLength = middleName?.Length ?? 0;
Console.WriteLine($"La longueur du deuxième prénom est : {safeLength}");
</code-block>

### Exercice 6 : Affichage sécurisé d'un utilisateur

Le code ci-dessous simule la récupération d'un utilisateur qui peut avoir ou non un nom de famille.
Votre mission : modifiez la ligne du `Console.WriteLine` pour qu'elle affiche le nom de famille en majuscules s'il
existe, mais qu'elle n'entraîne **pas** de `NullReferenceException` si `LastName` est `null`. À la place, elle ne
devrait rien afficher pour le nom de famille.

```c#
class User
{
    public string FirstName { get; set; } = "John";
    public string? LastName { get; set; } = null; // Peut être null
}

class Program
{
    static void Main(string[] args)
    {
        User user = new User();
        // Cette ligne va planter ! Corrigez-la.
        Console.WriteLine(
            $"Bonjour, {user.FirstName} {user.LastName.ToUpper()}"
        );
    }
}
```

### Correction exercice 6 {collapsible='true'}

La solution est d'utiliser l'opérateur de navigation sécurisée `?.` sur la propriété `LastName` avant d'appeler la
méthode `ToUpper()`.

```c#
class User
{
    public string FirstName { get; set; } = "John";
    public string? LastName { get; set; } = null; // Peut être null
}

class Program
{
    static void Main(string[] args)
    {
        User user = new User();
        
        // Solution: user.LastName?.ToUpper()
        // Si LastName est null, toute l'expression retourne null,
        // et WriteLine l'affiche comme une chaîne vide.
        Console.WriteLine(
            $"Bonjour, {user.FirstName} {user.LastName?.ToUpper()}"
        );

        // On pourrait aussi utiliser ?? pour un affichage plus explicite
        Console.WriteLine(
            $"Bonjour, {user.FirstName} {user.LastName?.ToUpper() ?? ""}"
        );
    }
}
```

---

## Travaux Pratiques : Mini-système de gestion de bibliothèque

Combinons tout ce que nous avons appris pour créer un petit gestionnaire de bibliothèque en console.

### Étape 1 : Le modèle de données

Créez une nouvelle application console. Juste au-dessus de votre classe `Program`, ajoutez une nouvelle classe `Book`
avec les propriétés suivantes : `Title` (string), `Author` (string), et `ISBN` (string).

### Étape 2 : Le "catalogue" de la bibliothèque

Dans votre méthode `Main`, créez un dictionnaire pour stocker les livres. La clé sera l'ISBN (`string`) et la valeur
sera l'objet `Book`.
`Dictionary<string, Book> libraryCatalog = new Dictionary<string, Book>();`
Ajoutez 2 ou 3 livres manuellement au catalogue pour commencer.

### Étape 3 : Des méthodes pour interagir avec le catalogue

Créez les méthodes statiques suivantes dans votre classe `Program` :

1. `static void AddOrUpdateBook(Dictionary<string, Book> catalog, Book book)` : Cette méthode ajoute un livre au
   catalogue. Si un livre avec le même ISBN existe déjà, elle met à jour ses informations.
2. `static Book? FindBookByIsbn(Dictionary<string, Book> catalog, string isbn)` : Cette méthode cherche un livre par son
   ISBN. Elle retourne l'objet `Book` s'il est trouvé, et `null` sinon. Notez le type de retour `Book?`.
3. `static void DisplayAllBooks(Dictionary<string, Book> catalog)` : Affiche tous les livres du catalogue de manière
   formatée.

### Étape 4 : Le menu utilisateur

Dans `Main`, créez une boucle `while` qui affiche un menu simple :

1. Ajouter/Mettre à jour un livre
2. Chercher un livre par ISBN
3. Afficher tous les livres
4. Quitter

Utilisez un `switch` pour gérer le choix de l'utilisateur. Appelez les méthodes que vous avez créées à l'étape 3.
N'oubliez pas de gérer le cas où `FindBookByIsbn` retourne `null` !

### Correction du TP {collapsible='true'}

```c#
using System;
using System.Collections.Generic;

// --- Étape 1 : Modèle de données ---
public class Book
{
    public string Title { get; set; }
    public string Author { get; set; }
    public string ISBN { get; set; }

    public Book(string title, string author, string isbn)
    {
        Title = title;
        Author = author;
        ISBN = isbn;
    }
}

class Program
{
    // --- Étape 3 : Méthodes de gestion ---
    static void AddOrUpdateBook(Dictionary<string, Book> catalog, Book book)
    {
        // La notation indexée du dictionnaire gère à la fois
        // l'ajout (si la clé n'existe pas) et la mise à jour.
        catalog[book.ISBN] = book;
        Console.WriteLine("Livre ajouté/mis à jour avec succès !");
    }

    static Book? FindBookByIsbn(Dictionary<string, Book> catalog, string isbn)
    {
        if (catalog.ContainsKey(isbn))
        {
            return catalog[isbn];
        }
        return null;
    }

    static void DisplayAllBooks(Dictionary<string, Book> catalog)
    {
        Console.WriteLine("\n--- Catalogue de la bibliothèque ---");
        if (catalog.Count == 0)
        {
            Console.WriteLine("Le catalogue est vide.");
            return;
        }

        foreach (var book in catalog.Values)
        {
            Console.WriteLine(
                $" - '{book.Title}' par {book.Author} (ISBN: {book.ISBN})"
            );
        }
    }

    static void Main(string[] args)
    {
        // --- Étape 2 : Catalogue ---
        var libraryCatalog = new Dictionary<string, Book>();
        AddOrUpdateBook(libraryCatalog, new Book("Dune", "Frank Herbert", "1"));
        AddOrUpdateBook(libraryCatalog, new Book("1984", "George Orwell", "2"));
        
        // --- Étape 4 : Menu utilisateur ---
        bool exit = false;
        while (!exit)
        {
            Console.WriteLine("\nMenu:");
            Console.WriteLine("1. Ajouter/Mettre à jour un livre");
            Console.WriteLine("2. Chercher un livre par ISBN");
            Console.WriteLine("3. Afficher tous les livres");
            Console.WriteLine("4. Quitter");
            Console.Write("Votre choix : ");
            
            switch (Console.ReadLine())
            {
                case "1":
                    Console.Write("Titre: ");
                    string title = Console.ReadLine() ?? "";
                    Console.Write("Auteur: ");
                    string author = Console.ReadLine() ?? "";
                    Console.Write("ISBN: ");
                    string isbn = Console.ReadLine() ?? "";
                    AddOrUpdateBook(libraryCatalog, new Book(title, author, isbn));
                    break;
                case "2":
                    Console.Write("Entrez l'ISBN à chercher: ");
                    string searchIsbn = Console.ReadLine() ?? "";
                    Book? foundBook = FindBookByIsbn(libraryCatalog, searchIsbn);
                    if (foundBook != null)
                    {
                        Console.WriteLine(
                            $"Livre trouvé: '{foundBook.Title}' de {foundBook.Author}"
                        );
                    }
                    else
                    {
                        Console.WriteLine("Aucun livre trouvé avec cet ISBN.");
                    }
                    break;
                case "3":
                    DisplayAllBooks(libraryCatalog);
                    break;
                case "4":
                    exit = true;
                    break;
                default:
                    Console.WriteLine("Choix invalide.");
                    break;
            }
        }
    }
}
```

---

## Auto-évaluation

1. **QCM : Quelle collection est la plus appropriée pour stocker les scores d'une partie, sachant que le nombre de
   scores n'est pas connu à l'avance et qu'ils doivent être conservés dans l'ordre où ils ont été ajoutés ?**
   - a) `int[]` (Array)
   - b) `Dictionary<int, int>`
   - c) `List<int>`
   - d) `string`

2. **Question ouverte :** Expliquez la différence entre un paramètre de méthode `ref` et un paramètre `out`. Quand
   utiliseriez-vous l'un plutôt que l'autre ?

3. **QCM : Quel est le but de l'opérateur `??` (coalescence des nuls) ?**
   - a) Vérifier si une variable est `null` et retourner `true` ou `false`.
   - b) Lancer une `NullReferenceException` si la variable est `null`.
   - c) Accéder à un membre d'un objet uniquement s'il n'est pas `null`.
   - d) Fournir une valeur par défaut si une expression est `null`.

4. **Question ouverte :** Qu'est-ce que la surcharge de méthode (method overloading) ? Donnez un exemple concret où cela
   pourrait être utile.

5. **QCM : Que va afficher le code suivant ?**
   ```c#
   string? name = null;
   Console.WriteLine(name?.Length);
   ```
   - a) `0`
   - b) Une ligne vide
   - c) Le programme plantera avec une `NullReferenceException`.
   - d) `null`

---

## Conclusion : Vous êtes désormais un Développeur Agile et Robuste

Ce module avancé vous a équipé d'outils et de concepts qui distinguent un développeur débutant d'un professionnel. Vous
ne vous contentez plus d'écrire du code qui "marche" ; vous écrivez du code **structuré, flexible et résistant aux
erreurs**.

Vous savez maintenant :

* **Choisir** la bonne structure de données pour le bon problème avec les collections.
* **Concevoir** des API internes plus claires et plus puissantes avec la surcharge et les paramètres de référence.
* **Anticiper** et gérer l'absence de données, une des sources d'erreurs les plus communes, de manière élégante et
  sécurisée.

Ces compétences sont transversales et vous serviront dans absolument tous les domaines du développement .NET. Vous êtes
maintenant prêt à aborder le pilier central de C# : la Programmation Orientée Objet, avec une base technique solide pour
construire des systèmes complexes.

## Suggestions de projets pour pratiquer

1. **Gestionnaire de liste de contacts (Niveau : Débutant)**
    * **Description** : Créez une application console qui gère une liste de contacts. Chaque contact a un nom, un email
      et un numéro de téléphone.
    * **Piste technique** : Utilisez un `Dictionary<string, Contact>` où la clé est l'email du contact. Créez une classe
      `Contact` pour stocker les informations. Proposez des options pour ajouter, supprimer et rechercher un contact.

2. **Analyseur de texte simple (Niveau : Intermédiaire)**
    * **Description** : Une application qui demande à l'utilisateur une phrase et fournit des statistiques : nombre de
      mots, mot le plus long, et fréquence de chaque mot.
    * **Piste technique** : Utilisez `string.Split()` pour obtenir un tableau de mots. Utilisez une `List<string>` ou un
      `Array` pour trouver le mot le plus long. Le défi principal est la fréquence : un `Dictionary<string, int>` est
      parfait pour stocker chaque mot et son nombre d'occurrences.