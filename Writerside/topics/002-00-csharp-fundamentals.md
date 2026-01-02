# Module 2 : Les Fondamentaux du Langage C# - L'essentiel

## Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Déclarer** et manipuler des variables en utilisant les types de données fondamentaux de C#.
* **Utiliser** les opérateurs pour effectuer des calculs et des comparaisons.
* **Maîtriser** les structures de contrôle pour diriger le flux d'exécution de votre programme (conditions et boucles).
* **Créer** des méthodes pour organiser, réutiliser et simplifier votre code.
* **Identifier** les similitudes et les différences clés entre la syntaxe de C# et celle de Java.

## Introduction : De la Cuisine à la Ligne de Code

Imaginez que vous êtes un chef cuisinier. Dans le module 1, vous avez assemblé votre cuisine : le four, les plaques de
cuisson, les couteaux... Maintenant, il est temps d'apprendre les techniques de base. Comment mesurer les ingrédients ?
Ce sont nos **variables**. Comment décider s'il faut ajouter du sel ou du sucre ? Ce sont nos **conditions**. Comment
répéter un geste, comme pétrir une pâte ? Ce sont nos **boucles**. Et comment encapsuler une recette entière, comme "
faire une vinaigrette", pour la réutiliser plus tard ? Ce sont nos **méthodes**.

Ce module vous apprendra ces gestes fondamentaux. Chaque ligne de code que vous écrirez par la suite reposera sur ces
concepts. Préparez-vous à enfiler votre tablier de chef et à créer vos premières recettes logiques !

## 1. Les Ingrédients du Code : Variables, Types et Opérateurs

### Une place pour chaque chose

Dans votre cuisine, vous ne stockez pas la farine dans une bouteille ni l'huile dans un sac en papier. Chaque ingrédient
a un contenant approprié. En programmation, c'est la même idée. Une **variable** est un "contenant" en mémoire,
identifié par un nom, qui stocke une information. Le **type** de la variable définit la nature de cette information (un
nombre, du texte, un état vrai/faux...).

C# est un langage **fortement typé**, ce qui signifie que vous devez préciser le type de contenant avant de l'utiliser.
C'est une sécurité : le langage vous empêchera de mettre de "l'huile" dans le sucrier !

### Les types de données de base

Voici les "contenants" les plus courants que vous utiliserez :

* `int` : pour les nombres entiers (ex: `10`, `-5`, `0`).
* `double` ou `float` : pour les nombres à virgule (ex: `3.14`, `-0.5`). `double` est plus précis et plus courant.
* `string` : pour les chaînes de caractères, c'est-à-dire le texte (ex: `"Bonjour le monde"`).
* `bool` : pour les valeurs booléennes, qui ne peuvent être que `true` (vrai) ou `false` (faux).
* `char` : pour un seul caractère (ex: `'A'`, `'!'`).


```c#
// Déclaration avec un type explicite
int userAge = 30; // Un entier pour l'âge
double productPrice = 19.99; // Un double pour un prix
string userName = "Alice"; // Une chaîne pour un nom
bool isUserLoggedIn = true; // Un booléen pour un état de connexion

// Le mot-clé 'var' : l'inférence de type
// Le compilateur devine le type en fonction de la valeur assignée.
var score = 100; // Devient un 'int'
var welcomeMessage = "Bienvenue !"; // Devient un 'string'

// Affiche les valeurs dans la console
Console.WriteLine($"Utilisateur: {userName}, Age: {userAge}");
Console.WriteLine($"Prix: {productPrice} EUR");
Console.WriteLine($"Connecté: {isUserLoggedIn}");
```

<tip title="Comparaison avec Java">
La syntaxe de déclaration est très similaire à Java. La grande différence est le mot-clé `var`, introduit en Java 10 mais présent en C# depuis bien plus longtemps. Il est très apprécié pour sa concision. Les types de base comme `int` ou `bool` en C# sont en réalité des *structures* (types valeur), alors qu'en Java ce sont de vrais types primitifs. C'est une différence subtile mais importante que nous explorerons plus tard.
</tip>

### Les Opérateurs : Les Couteaux et Fouets du Langage

Une fois que vous avez vos ingrédients, il faut les mélanger, les couper, les combiner. C'est le rôle des **opérateurs
**.

* **Arithmétiques** : `+` (addition), `-` (soustraction), `*` (multiplication), `/` (division), `%` (modulo - le reste
  de la division).
* **Logiques** : `&&` (ET logique), `||` (OU logique), `!` (NON logique).
* **De comparaison** : `==` (égal à), `!=` (différent de), `<` (inférieur à), `>` (supérieur à), `<=` (inférieur ou égal
  à), `>=` (supérieur ou égal à).

<warning title="Attention à la division entière !">
Comme en Java, si vous divisez deux entiers, le résultat est un entier. La partie décimale est perdue !
`int result = 9 / 5;` // result vaudra 1, pas 1.8
Pour obtenir un résultat décimal, il faut qu'au moins un des opérandes soit un nombre à virgule.
`double preciseResult = 9.0 / 5;` // preciseResult vaudra 1.8
</warning>

### Exercice 1 : Le calculateur de pourboire

Écrivez un programme qui :

1. Définit le prix d'un repas dans une variable de type `double`.
2. Définit le pourcentage du pourboire dans une variable de type `int` (par exemple, 15 pour 15%).
3. Calcule le montant du pourboire.
4. Calcule le total (repas + pourboire).
5. Affiche le montant du repas, le montant du pourboire et le total.

**Indice :** Pour calculer le pourboire, il faudra peut-être convertir le pourcentage en `double` pour éviter une
division entière. Pour convertir un `int` en `double`, vous pouvez utiliser un "cast" : `(double)maVariableInt`.

### Correction exercice 1 {collapsible='true'}


```c#
using System;

class TipCalculator
{
static void Main(string[] args)
{
// 1. Définition des variables initiales
double mealPrice = 42.50;
int tipPercent = 15;

        // 2. Calcul du montant du pourboire
        // On doit convertir tipPercent en double pour le calcul
        // (ex: 15 -> 0.15) en divisant par 100.0
        double tipAmount = mealPrice * (tipPercent / 100.0);
        
        // 3. Calcul du total
        double total = mealPrice + tipAmount;

        // 4. Affichage des résultats
        Console.WriteLine($"Prix du repas : {mealPrice} EUR");
        Console.WriteLine($"Pourboire ({tipPercent}%) : {tipAmount} EUR");
        Console.WriteLine($"Total à payer : {total} EUR");
    }

}
```

---

## 2. Les Recettes du Code : Les Structures de Contrôle

Un bon chef ne suit pas seulement une liste d'ingrédients, il suit des instructions qui comportent des choix et des
répétitions. "Si la pâte est trop collante, ajoutez de la farine." "Répétez le pliage 3 fois." C'est le **flux de
contrôle**.

### Faire des choix : `if` et `switch`

L'instruction `if` est le "couteau suisse" de la prise de décision.


```c#
int userAge = 17;

if (userAge >= 18)
{
Console.WriteLine("Vous êtes majeur.");
}
else if (userAge >= 13)
{
Console.WriteLine("Vous êtes un adolescent.");
}
else
{
Console.WriteLine("Vous êtes un enfant.");
}
```

Quand vous avez plusieurs choix basés sur la valeur d'une seule variable, `switch` peut être plus clair.


```c#
int dayOfWeek = 3; // 1 = Lundi, ...
string dayName;

switch (dayOfWeek)
{
case 1:
dayName = "Lundi";
break;
case 2:
dayName = "Mardi";
break;
case 3:
dayName = "Mercredi";
break;
// ... autres jours ...
default:
dayName = "Jour inconnu";
break;
}

Console.WriteLine($"Aujourd'hui, nous sommes {dayName}.");
```

### Répéter des actions : les boucles `for`, `while` et `foreach`

* **`for`** : Idéale quand on sait combien de fois on veut répéter une action. "Faites ceci 10 fois."
* **`while`** : Parfaite quand on veut répéter une action *tant qu'une condition est vraie*. "Continuez à mélanger
  jusqu'à ce que la sauce épaississe."
* **`foreach`** : La meilleure pour parcourir tous les éléments d'une collection (comme une liste ou un tableau). "Pour
  chaque pomme dans le panier, épluchez-la."

<tabs>
    
<tab title="Boucle for">

```c#
        // Affiche les nombres de 1 à 5
        for (int i = 1; i <= 5; i++)
        {
            Console.WriteLine($"Itération numéro {i}");
        }
```
    
</tab>
    <tab title="Boucle while">

```c#
        int counter = 1;
        while (counter <= 5)
        {
            Console.WriteLine($"Compteur : {counter}");
            counter++; // Ne pas oublier d'incrémenter !
        }
```
    
</tab>
    <tab title="Boucle foreach">

```c#
        // Un tableau est une collection d'éléments de même type
        string[] fruits = { "Pomme", "Banane", "Cerise" };

        foreach (var fruit in fruits)
        {
            Console.WriteLine($"J'aime le fruit : {fruit}");
        }
```
    
</tab>

</tabs>

### Exercice 2 : Le jeu du "FizzBuzz"

C'est un exercice de programmation classique. Écrivez un programme qui affiche les nombres de 1 à 100, mais avec les
règles suivantes :

* Pour les multiples de 3, affichez "Fizz" à la place du nombre.
* Pour les multiples de 5, affichez "Buzz" à la place du nombre.
* Pour les nombres qui sont des multiples de 3 **et** de 5, affichez "FizzBuzz".

**Indice :** L'opérateur modulo (`%`) est votre meilleur ami ici. `nombre % 3 == 0` est vrai si `nombre` est un multiple
de 3. Pensez à l'ordre de vos conditions `if` !

### Correction exercice 2 {collapsible='true'}


```c#
using System;

class FizzBuzzGame
{
    static void Main(string[] args)
    {
        for (int i = 1; i <= 100; i++)
        {
            // La condition la plus spécifique (multiple de 3 ET 5)
            // doit être vérifiée en premier.
            if (i % 3 == 0 && i % 5 == 0)
            {
                Console.WriteLine("FizzBuzz");
            }
            else if (i % 3 == 0)
            {
                Console.WriteLine("Fizz");
            }
            else if (i % 5 == 0)
            {
                Console.WriteLine("Buzz");
            }
            else
            {
                Console.WriteLine(i);
            }
        }
    }
}
```

---

## 3. Organiser son Code : Les Méthodes

### La recette réutilisable

Imaginez que votre livre de cuisine répète les instructions pour "faire une sauce béchamel" dans chaque recette qui
l'utilise. Le livre serait énorme et difficile à maintenir ! À la place, il y a une seule recette pour la béchamel, et
les autres recettes disent simplement : "Préparez une sauce béchamel (voir page 52)".

Une **méthode** (ou fonction) est une "recette" de code : un bloc d'instructions nommé que l'on peut "appeler" quand on
en a besoin. Cela rend le code plus lisible, plus facile à déboguer et évite la duplication.

Une méthode est définie par :

* Un **nom** (en `PascalCase` en C#, comme `CalculateArea`).
* Des **paramètres** (les "ingrédients" dont elle a besoin, entre parenthèses).
* Un **type de retour** (le "plat" qu'elle produit). Si elle ne retourne rien (elle fait juste une action), on utilise
  `void`.
* Un **corps** (les "instructions" de la recette, entre accolades `{}`).


```c#
using System;

class MethodExample
{
// Point d'entrée de l'application
static void Main(string[] args)
{
// Appel de la méthode sans retour
DisplayWelcomeMessage();

        // Appel de la méthode avec retour et stockage du résultat
        double area = CalculateRectangleArea(10.5, 5.2);

        Console.WriteLine($"L'aire du rectangle est : {area}");
    }

    // Définition d'une méthode qui ne retourne rien (void)
    // et ne prend aucun paramètre.
    static void DisplayWelcomeMessage()
    {
        Console.WriteLine("==============================");
        Console.WriteLine("Bienvenue dans mon application");
        Console.WriteLine("==============================");
    }

    // Définition d'une méthode qui prend deux 'double' en paramètres
    // et retourne un 'double'.
    static double CalculateRectangleArea(double width, double length)
    {
        // L'instruction 'return' spécifie la valeur de sortie.
        return width * length;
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

class MethodExample {
    + {static} void Main(string[] args)
    + {static} void DisplayWelcomeMessage()
    + {static} double CalculateRectangleArea(double width, double length)
}

MethodExample ..> MethodExample : Appelle
@enduml
```

<tip title="Comparaison avec Java">
La syntaxe est presque identique, à une exception majeure près : la convention de nommage. En C#, les noms de méthodes commencent par une majuscule (`PascalCase`), tandis qu'en Java, ils commencent par une minuscule (`camelCase`). C'est une distinction importante pour écrire du code qui respecte les standards de chaque écosystème.
</tip>

### Exercice 3 : Une méthode pour saluer

1. Créez une nouvelle méthode nommée `GetGreeting`.
2. Cette méthode doit prendre un paramètre de type `string` appelé `name`.
3. Elle doit retourner une `string` qui contient le message "Bonjour, [name]!".
4. Dans votre méthode `Main`, appelez `GetGreeting` avec votre propre nom et affichez le résultat dans la console.

### Correction exercice 3 {collapsible='true'}


```c#
using System;

class GreetingMethod
{
static void Main(string[] args)
{
// Appel de la méthode avec l'argument "formateur"
string message = GetGreeting("formateur");

        // Affichage du résultat retourné par la méthode
        Console.WriteLine(message);

        // On peut aussi l'appeler directement dans le WriteLine
        Console.WriteLine(GetGreeting("développeur"));
    }

    // 1. Définition de la méthode
    static string GetGreeting(string name) // 2. Paramètre 'name'
    {
        // 3. Retourne la chaîne de caractères formatée
        return $"Bonjour, {name}!";
    }

}
```

---

## Travaux Pratiques : Le Jeu du "Plus ou Moins"

Mettons tout cela en pratique en créant un jeu simple mais complet. L'ordinateur choisit un nombre secret entre 1 et
100, et le joueur doit le deviner. Après chaque tentative, l'ordinateur indique si le nombre secret est plus grand ou
plus petit.

### Étape 1 : Initialisation du jeu

1. Créez une nouvelle application console.
2. Dans la méthode `Main`, générez un nombre aléatoire entre 1 et 100 et stockez-le dans une variable `secretNumber`.
    * **Indice :** `Random random = new Random(); int secretNumber = random.Next(1, 101);` (la limite supérieure est
      exclusive).
3. Affichez les règles du jeu.

### Étape 2 : La boucle de jeu

1. Utilisez une boucle `while` (ou `do-while`) pour permettre au joueur de faire plusieurs tentatives. La boucle doit
   continuer tant que le joueur n'a pas trouvé le bon nombre.
2. À l'intérieur de la boucle, demandez au joueur de saisir un nombre.
3. Lisez la saisie et convertissez-la en `int`.
    * **Indice :** `int userGuess = int.Parse(Console.ReadLine());`

### Étape 3 : La logique de comparaison

1. Toujours à l'intérieur de la boucle, utilisez des instructions `if-else if-else` pour comparer la tentative du
   joueur (`userGuess`) avec le nombre secret (`secretNumber`).
2. Affichez "C'est plus !" si le nombre secret est plus grand.
3. Affichez "C'est moins !" si le nombre secret est plus petit.
4. Si le joueur trouve le bon nombre, affichez un message de félicitations et sortez de la boucle.

### Étape 4 (Bonus) : Transformer en méthode

Pour améliorer la structure, déplacez la logique principale du jeu dans une nouvelle méthode `static void PlayGame()`.
Votre méthode `Main` se contentera alors d'appeler `PlayGame()`.

### Correction du TP {collapsible='true'}


```c#
using System;

class GuessTheNumber
{
// Le Main est maintenant très simple, il délègue le travail.
static void Main(string[] args)
{
PlayGame();
}

    // Toute la logique du jeu est encapsulée ici.
    static void PlayGame()
    {
        // --- Étape 1 : Initialisation ---
        Random random = new Random();
        int secretNumber = random.Next(1, 101);
        int userGuess = 0; // On initialise la variable du joueur

        Console.WriteLine("--- Jeu du Plus ou Moins ---");
        Console.WriteLine("J'ai choisi un nombre entre 1 et 100.");
        Console.WriteLine("Essayez de le deviner !");

        // --- Étape 2 : Boucle de jeu ---
        // La boucle continue tant que le joueur n'a pas trouvé le nombre.
        while (userGuess != secretNumber)
        {
            Console.Write("Votre proposition : ");
            string input = Console.ReadLine();
            
            // Une petite vérification pour éviter que le programme ne plante
            // si l'utilisateur ne rentre pas un nombre.
            if (!int.TryParse(input, out userGuess))
            {
                Console.WriteLine("Veuillez entrer un nombre valide.");
                continue; // Passe à l'itération suivante de la boucle
            }

            // --- Étape 3 : Logique de comparaison ---
            if (userGuess < secretNumber)
            {
                Console.WriteLine("C'est plus !");
            }
            else if (userGuess > secretNumber)
            {
                Console.WriteLine("C'est moins !");
            }
            else
            {
                Console.WriteLine("Bravo ! Vous avez trouvé le nombre secret !");
            }
        }
    }

}
```

---

## Auto-évaluation

1. **QCM : Quelle déclaration de variable est incorrecte en C# ?**
   - a) `string name = "Bob";`
   - b) `var age = 25;`
   - c) `double price = 10;`
   - d) `int value = "hello";`

2. **Question ouverte :** Expliquez la différence entre une boucle `for` et une boucle `while`. Dans quel cas
   préféreriez-vous utiliser l'une plutôt que l'autre ?

3. **QCM : Quel sera le résultat de l'expression `10 % 3` ?**
   - a) `3`
   - b) `3.33`
   - c) `1`
   - d) Le code produira une erreur.

4. **Question ouverte :** Qu'est-ce qu'une méthode ? Citez au moins deux avantages à utiliser des méthodes dans un
   programme.

5. **QCM : Une méthode déclarée avec le type de retour `void`...**
   - a) ... doit retourner la valeur `0`.
   - b) ... ne peut pas avoir de paramètres.
   - c) ... exécute une action mais ne retourne aucune valeur.
   - d) ... est une méthode spéciale qui ne peut être appelée qu'une fois.

---

## Conclusion de la première partie

Félicitations ! Vous venez de maîtriser les "gestes" fondamentaux de la programmation en C#. Vous êtes maintenant
capable de stocker des informations, de prendre des décisions logiques, de répéter des tâches et d'organiser votre code
de manière propre et réutilisable. Ce sont les briques essentielles avec lesquelles sont construites toutes les
applications, des plus simples aux plus complexes.

Vous avez appris à parler le langage de base de la machine. Dans la prochaine partie "Pour aller plus loin", nous allons
enrichir notre vocabulaire avec des concepts plus avancés comme les collections de données et la gestion des erreurs.
Vous êtes prêt à construire des "recettes" de plus en plus élaborées !

## Suggestions de projets pour pratiquer

1. **Mini-calculatrice améliorée (Niveau : Débutant)**
    * **Description** : Créez une application qui demande à l'utilisateur un premier nombre, un opérateur (+, -, \*, /),
      puis un second nombre. Utilisez une méthode distincte pour chaque opération (`Add`, `Subtract`, etc.). Affichez le
      résultat.
    * **Piste technique** : Utilisez un `switch` sur l'opérateur pour appeler la bonne méthode. Pensez à gérer la
      division par zéro.

2. **Compteur de Mots (Niveau : Débutant)**
    * **Description** : L'application demande à l'utilisateur de saisir une phrase. Votre programme doit compter et
      afficher le nombre de mots dans cette phrase.
    * **Piste technique** : La méthode `Split()` de la classe `string` est très utile ici. `maPhrase.Split(' ')`
      retournera un tableau de mots. Vous n'avez plus qu'à compter le nombre d'éléments dans le tableau.