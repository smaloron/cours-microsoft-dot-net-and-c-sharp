# Module 4 : Maîtriser le Code Asynchrone et Fonctionnel - Pour aller plus loin

## Objectifs pédagogiques

À la fin de cette section, vous serez capable de :

* **Comprendre** et utiliser les **délégués** pour créer des variables qui pointent vers des méthodes.
* **Mettre en œuvre** le pattern *Observer* de manière simple et élégante grâce aux **événements**.
* **Écrire** du code plus concis et expressif avec les **expressions Lambda**.
* **Appliquer** ces concepts pour créer des systèmes découplés et réactifs.

## Introduction : Mettre en Place un Système d'Alerte Sophistiqué

Imaginez que vous êtes le responsable de la sécurité d'un bâtiment. Vous installez un détecteur de fumée.

* Le détecteur de fumée ne connaît pas les détails de ce qu'il doit faire quand il détecte de la fumée. Son seul travail
  est de **crier "AU FEU !"**.
* Vous, en tant que responsable, vous **connectez** différents systèmes à cette alerte : le système de sprinklers,
  l'alarme sonore, l'appel automatique aux pompiers...

Ce découplage est essentiel. Le détecteur n'a pas besoin de savoir comment fonctionne un sprinkler. Les sprinklers n'ont
pas besoin de connaître le détecteur. Ils communiquent via un **signal** standard.

En C#, ce système de communication se construit avec trois outils :

1. Le **Délégué** : C'est la définition du "type de signal". Il spécifie le format de la communication (par exemple, "
   l'alerte doit fournir l'emplacement de la fumée").
2. L'**Événement** : C'est le "cri" du détecteur, le signal lui-même.
3. L'**Expression Lambda** : C'est une manière très courte et pratique de définir ce que doit faire un système (comme
   les sprinklers) lorsqu'il reçoit le signal.

Maîtriser ces outils vous permettra de créer des applications où les composants communiquent sans être étroitement liés,
ce qui les rend infiniment plus faciles à maintenir et à faire évoluer.

## 1. Les Pointeurs de Fonctions Sécurisés : Les Délégués (Delegates)

### Le problème : passer une action en paramètre

Imaginez que vous créez une méthode qui traite une liste de nombres. Parfois, vous voulez afficher chaque nombre.
D'autres fois, vous voulez le mettre au carré et l'afficher. Comment créer une seule méthode `ProcessNumbers` qui peut
exécuter une **action différente** à chaque fois ?

### La solution : un "porte-méthode"

Un **délégué** est un type spécial qui ne représente pas une donnée, mais la **signature d'une méthode**. C'est comme
une variable qui, au lieu de contenir un `int` ou un `string`, contient une référence vers une méthode. Cette méthode
doit correspondre exactement à la signature définie par le délégué (même type de retour, mêmes types de paramètres).

```c#
using System;
using System.Collections.Generic;

// 1. On définit le type du délégué.
// Il représente toute méthode qui ne retourne rien (void)
// et prend un entier (int) en paramètre.
public delegate void NumberProcessor(int number);

class DelegateExample
{
    // 2. On crée des méthodes qui correspondent à la signature.
    static void PrintNumber(int n)
    {
        Console.WriteLine($"Numéro : {n}");
    }

    static void PrintSquare(int n)
    {
        Console.WriteLine($"Carré : {n * n}");
    }

    // 3. Notre méthode principale accepte un délégué en paramètre.
    static void ProcessNumbers(List<int> numbers, NumberProcessor processor)
    {
        foreach (var num in numbers)
        {
            // On "appelle" le délégué comme si c'était une méthode.
            processor(num);
        }
    }

    static void Main(string[] args)
    {
        var numbers = new List<int> { 1, 2, 3 };

        Console.WriteLine("--- Traitement avec PrintNumber ---");
        // On passe la MÉTHODE PrintNumber comme si c'était une variable.
        ProcessNumbers(numbers, PrintNumber);

        Console.WriteLine("\n--- Traitement avec PrintSquare ---");
        // On peut changer l'action en passant une autre méthode.
        ProcessNumbers(numbers, PrintSquare);
    }
}
```

```plantuml
@startuml
skinparam classAttributeIconSize 0

' Définition du délégué
interface NumberProcessor <<delegate>> {
    + Invoke(number: int) : void
}

' Définition de la classe principale
class DelegateExample {
    - {static} PrintNumber(n: int) : void
    - {static} PrintSquare(n: int) : void
    - {static} ProcessNumbers(numbers: List<int>, processor: NumberProcessor) : void
    + {static} Main(args: string[]) : void
}

' Relation de dépendance
' DelegateExample utilise le type NumberProcessor dans sa méthode ProcessNumbers
DelegateExample ..> NumberProcessor : "utilise"

' Notes pour expliquer le fonctionnement
note bottom of DelegateExample
  Les méthodes PrintNumber et PrintSquare 
  sont passées en paramètre à ProcessNumbers 
  car elles respectent la signature de NumberProcessor.
end note

@enduml
```

<tip>

**Func<> et Action<> : les délégués prêts à l'emploi**
Définir ses propres délégués est rare. .NET fournit des délégués génériques pour presque tous les cas :
- `Action<T>`: Pour une méthode `void` avec des paramètres de type `T`. (`Action<int>`, `Action<string, bool>`, etc.)
- `Func<T, TResult>`: Pour une méthode qui retourne une valeur de type `TResult`. Le dernier type générique est toujours le type de retour. (`Func<int, bool>`, `Func<string, int, double>`, etc.)

</tip>

### Exercice 7 : Un calculateur flexible

Créez une méthode `static int Calculate(int a, int b, Func<int, int, int> operation)`.
Cette méthode doit prendre deux entiers et un délégué `Func` qui représente une opération (comme une addition ou une
multiplication). Elle doit appliquer l'opération aux deux nombres et retourner le résultat.
Dans `Main`, appelez cette méthode une fois pour calculer `5 + 10` et une autre fois pour calculer `5 * 10`.

### Correction exercice 7 {collapsible='true'}

```c#
using System;

class FlexibleCalculator
{
    // Méthodes correspondant à la signature Func<int, int, int>
    static int Add(int x, int y)
    {
        return x + y;
    }

    static int Multiply(int x, int y)
    {
        return x * y;
    }

    static int Calculate(int a, int b, Func<int, int, int> operation)
    {
        return operation(a, b);
    }

    static void Main(string[] args)
    {
        int sum = Calculate(5, 10, Add);
        Console.WriteLine($"Somme : {sum}"); // Affiche 15

        int product = Calculate(5, 10, Multiply);
        Console.WriteLine($"Produit : {product}"); // Affiche 50
    }
}
```

---

## 2. Le Système de Diffusion : Les Événements (Events)

### Le problème : comment un objet notifie-t-il les autres de ses changements ?

Un objet (l'éditeur, le "publisher") doit pouvoir notifier d'autres objets (les abonnés, "subscribers") quand quelque
chose d'important se produit, sans savoir qui ils sont ni combien ils sont. C'est le **pattern Observer**.

### La solution : `event`

Le mot-clé `event` en C# est une implémentation sécurisée de ce pattern. Un `event` est basé sur un délégué. Il expose
une fonctionnalité d'abonnement (`+=`) et de désabonnement (`-=`), mais empêche les objets externes de déclencher
l'événement eux-mêmes. Seule la classe qui déclare l'événement peut le déclencher.

```c#
using System;
using System.Threading;

// L'éditeur : un compte à rebours.
public class Countdown
{
    // 1. Définir le délégué pour l'événement.
    // EventHandler est un délégué standard de .NET.
    public delegate void CountdownFinishedHandler(object sender, EventArgs e);

    // 2. Déclarer l'événement basé sur ce délégué.
    public event CountdownFinishedHandler CountdownFinished;

    public void Start(int seconds)
    {
        for (int i = seconds; i > 0; i--)
        {
            Console.WriteLine(i);
            Thread.Sleep(1000); // Pause d'1 seconde
        }

        // 3. Déclencher l'événement pour notifier les abonnés.
        OnCountdownFinished();
    }

    protected virtual void OnCountdownFinished()
    {
        // On vérifie qu'il y a des abonnés avant de déclencher.
        CountdownFinished?.Invoke(this, EventArgs.Empty);
    }
}

// L'abonné : un gestionnaire d'alarme.
public class Alarm
{
    public void Register(Countdown countdown)
    {
        // 4. S'abonner à l'événement.
        // On "branche" la méthode OnCountdownFinished de l'alarme
        // sur l'événement du compte à rebours.
        countdown.CountdownFinished += OnCountdownFinished;
    }

    // 5. La méthode qui sera appelée quand l'événement se produit.
    private void OnCountdownFinished(object sender, EventArgs e)
    {
        Console.WriteLine("BIP BIP BIP ! Le temps est écoulé !");
    }
}

class Program
{
    static void Main(string[] args)
    {
        var countdown = new Countdown();
        var alarm = new Alarm();
        
        // On connecte les deux objets.
        alarm.Register(countdown);

        // L'alarme est maintenant à l'écoute.
        countdown.Start(3);
    }
}
```


```plantuml
@startuml
skinparam classAttributeIconSize 0

class Countdown {
    + event CountdownFinished : CountdownFinishedHandler
    + Start(seconds: int) : void
    # OnCountdownFinished() : void
}

class Alarm {
    + Register(countdown : Countdown) : void
    - OnCountdownFinished(sender : object, e : EventArgs) : void
}

class Program {
    {static} + Main(args : string[]) : void
}

' Définition du délégué comme un type lié à Countdown
interface CountdownFinishedHandler <<delegate>> {
    + Invoke(sender : object, e : EventArgs) : void
}

' Relations
Countdown +-- CountdownFinishedHandler : définit >
Alarm ..> Countdown : "s'abonne à"
Program ..> Countdown : "instancie"
Program ..> Alarm : "instancie"

note right of Alarm::OnCountdownFinished
  Méthode de rappel (callback)
  exécutée lors de l'événement
end note

@enduml
```
---

## 3. Les Fonctions sur le Vif : Les Expressions Lambda

### Le problème : des méthodes simples qui encombrent

Dans notre exercice sur le calculateur, nous avons dû créer deux méthodes `Add` et `Multiply` juste pour les passer à
notre méthode `Calculate`. C'est lourd pour des opérations aussi simples.

### La solution : des méthodes anonymes concises

Une **expression Lambda** est une manière de définir une méthode "anonyme" directement là où vous en avez besoin. C'est
une syntaxe extrêmement concise qui a révolutionné C#.

La syntaxe est `(paramètres) => { corps de la méthode }`.

Reprenons notre calculateur avec des lambdas :

```c#
using System;

class LambdaCalculator
{
    static int Calculate(int a, int b, Func<int, int, int> operation)
    {
        return operation(a, b);
    }

    static void Main(string[] args)
    {
        // On passe une expression lambda directement en paramètre.
        // (x, y) sont les paramètres.
        // x + y est le corps de la méthode (return est implicite).
        int sum = Calculate(5, 10, (x, y) => x + y);
        Console.WriteLine($"Somme : {sum}");

        int product = Calculate(5, 10, (x, y) => x * y);
        Console.WriteLine($"Produit : {product}");

        // Si le corps est plus complexe, on peut utiliser des accolades.
        int complexCalc = Calculate(5, 10, (x, y) =>
        {
            Console.WriteLine("Calcul complexe en cours...");
            return (x + y) * 2;
        });
        Console.WriteLine($"Calcul complexe : {complexCalc}");
    }
}
```

Les lambdas sont omniprésentes en C# moderne, notamment avec LINQ, que nous verrons au prochain module.

### Exercice 8 : Filtrer une liste avec une Lambda

Soit la liste de nombres `List<int> numbers = new List<int> { 1, 2, 3, 4, 5, 6 };`.
Utilisez la méthode `FindAll` de la liste, qui accepte un délégué (`Predicate<T>`, qui est équivalent à
`Func<T, bool>`), pour créer une nouvelle liste contenant uniquement les nombres pairs.
Vous devez passer une expression lambda à `FindAll`.

### Correction exercice 8 {collapsible='true'}

```c#
using System;
using System.Collections.Generic;

class LambdaFilter
{
    static void Main(string[] args)
    {
        var numbers = new List<int> { 1, 2, 3, 4, 5, 6 };

        // La méthode FindAll attend une fonction qui prend un entier
        // et retourne 'true' si l'élément doit être gardé.
        // Notre lambda 'n => n % 2 == 0' fait exactement cela.
        List<int> evenNumbers = numbers.FindAll(n => n % 2 == 0);

        Console.WriteLine("Nombres pairs :");
        foreach (var num in evenNumbers)
        {
            Console.Write($"{num} ");
        }
    }
}
```

---

## Travaux Pratiques : Un Bouton d'Interface Utilisateur Simplifié

Simulons le fonctionnement d'un bouton dans une interface graphique. Le bouton ne sait pas ce qu'il doit faire quand on
clique dessus ; il se contente de déclencher un événement "Clicked".

### Étape 1 : Le bouton

Créez une classe `Button`.

1. Elle doit avoir une propriété `Text` (string).
2. Déclarez un événement public `Clicked` de type `Action`. (`Action` est un délégué `void` sans paramètre, parfait pour
   un simple clic).
3. Créez une méthode `SimulateClick()`. Cette méthode doit afficher un message comme
   `"Le bouton '[Text]' a été cliqué."`, puis déclencher l'événement `Clicked`.

### Étape 2 : L'application

Dans votre `Main` :

1. Créez une instance de `Button` avec le texte "Sauvegarder".
2. Abonnez-vous à l'événement `Clicked` de ce bouton en utilisant une **expression Lambda**. La lambda doit afficher "
   Sauvegarde des données en cours...".
3. Créez un second bouton "Quitter".
4. Abonnez-vous à son événement `Clicked` avec une lambda qui affiche "Fermeture de l'application.".
5. Appelez `SimulateClick()` sur les deux boutons pour tester.

### Étape 3 (Bonus) : Passer des arguments

Modifiez l'événement pour qu'il soit de type `Action<string>` et que `SimulateClick` passe le `Text` du bouton en
paramètre à l'événement. Adaptez vos lambdas pour qu'elles puissent recevoir et afficher ce texte.

### Correction du TP {collapsible='true'}

```c#
using System;

// --- Étape 1 : Le bouton ---
public class Button
{
    public string Text { get; set; }

    // Version Bonus avec Action<string>
    public event Action<string> Clicked;

    public void SimulateClick()
    {
        Console.WriteLine($"Le bouton '{Text}' a été cliqué.");
        
        // On déclenche l'événement en passant le texte du bouton.
        Clicked?.Invoke(Text);
    }
}

class Program
{
    static void Main(string[] args)
    {
        // --- Étape 2 : L'application ---
        var saveButton = new Button { Text = "Sauvegarder" };
        var quitButton = new Button { Text = "Quitter" };

        // Abonnement avec une lambda qui ignore le paramètre (version de base)
        // saveButton.Clicked += () => Console.WriteLine("Sauvegarde en cours...");

        // Abonnement avec une lambda qui utilise le paramètre (version bonus)
        saveButton.Clicked += (buttonText) => 
        {
            Console.WriteLine($"Action pour '{buttonText}': Sauvegarde des données...");
        };

        quitButton.Clicked += (buttonText) => 
        {
            Console.WriteLine($"Action pour '{buttonText}': Fermeture de l'app...");
        };
        
        Console.WriteLine("--- Simulation des clics ---");
        saveButton.SimulateClick();
        Console.WriteLine();
        quitButton.SimulateClick();
    }
}
```

---

## Auto-évaluation

1. **QCM : Qu'est-ce qu'un délégué en C# ?**
   - a) Une classe qui ne peut pas être instanciée.
   - b) Un type qui représente une référence à une méthode avec une signature spécifique.
   - c) Une méthode qui ne retourne aucune valeur.
   - d) Un mot-clé pour gérer les erreurs.

2. **Question ouverte :** Expliquez la relation entre un délégué et un événement. Pourquoi utiliser un `event` plutôt
   qu'un `public delegate` ?

3. **QCM : Quelle est la syntaxe correcte pour une expression lambda qui prend un entier `x` et retourne son carré ?**
   - a) `x => x * x;`
   - b) `func(x) { return x * x; }`
   - c) `x -> x * x`
   - d) `(int x) => { x * x }`

4. **Question ouverte :** Donnez un exemple concret où l'utilisation d'événements permet de créer un code plus "
   découplé".

5. **QCM : Soit le délégué `Action<string, int> myAction;`. Quelle méthode peut être assignée à `myAction` ?**
   - a) `void Method(string s)`
   - b) `int Method(string s, int i)`
   - c) `void Method(string message, int code)`
   - d) `void Method(int i, string s)`

---

## Conclusion : Vous Parlez Couramment le C# Moderne

Félicitations ! Vous avez exploré certains des concepts les plus puissants et les plus expressifs de C#. Ces outils ne
sont pas seulement des fonctionnalités avancées, ils sont au cœur de la philosophie de C# pour créer des applications
réactives, flexibles et maintenables.

Vous savez désormais comment :

* Traiter les méthodes comme des données avec les **délégués**.
* Construire des systèmes de notification robustes et découplés avec les **événements**.
* Simplifier radicalement votre code et adopter une approche plus fonctionnelle avec les **expressions Lambda**.

Ces compétences sont la porte d'entrée vers la maîtrise de technologies .NET de haut niveau. Vous êtes maintenant prêt à
aborder LINQ, où les lambdas sont reines, et à comprendre l'architecture des applications modernes.

## Suggestions de projets pour pratiquer

1. **Système de Tâches de Fond Simple (Niveau : Intermédiaire)**
    * **Description** : Créez une classe `BackgroundTask` qui exécute une tâche (simulée par un `Thread.Sleep`) et
      déclenche des événements `Started`, `ProgressChanged` et `Completed`.
    * **Piste technique** : La classe `BackgroundTask` aura une méthode `Run` qui prend une `Action` en paramètre (le
      travail à faire). Dans la méthode `Run`, déclenchez l'événement `Started` au début, `ProgressChanged` dans une
      boucle, et `Completed` à la fin. L'application console s'abonnera à ces événements pour afficher l'état de la
      tâche.

2. **Tri de Liste Personnalisé (Niveau : Avancé)**
    * **Description** : La méthode `List<T>.Sort()` a une surcharge qui accepte un `Comparison<T>`, qui est un délégué (
      `Func<T, T, int>`). Créez une liste d'objets `Person` (avec `Name` et `Age`) et utilisez `Sort()` avec des
      expressions lambda pour trier la liste d'abord par nom, puis par âge.
    * **Piste technique** : La lambda doit retourner `-1` si le premier élément vient avant le second, `1` s'il vient
      après, et `0` s'ils sont égaux. `person1.Name.CompareTo(person2.Name)` fait exactement cela pour les chaînes.