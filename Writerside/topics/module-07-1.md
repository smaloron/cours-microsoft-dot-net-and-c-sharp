# Module 7 : La Qualité Logicielle par le Test

## Partie 1 : L’essentiel – Garantir la fiabilité avec xUnit et le pattern AAA

### Objectifs pédagogiques
*   Configurer un projet de tests unitaires avec xUnit dans .NET.
*   Comprendre l'importance de l'isolation d'un test.
*   Maîtriser et appliquer la structure de test **Arrange-Act-Assert (AAA)**.
*   Utiliser les assertions de base pour valider le comportement du code.

---

### Pourquoi est-ce utile ?

Imaginez que vous êtes un chef cuisinier. Avant de servir un plat complexe à un client, vous goûtez chaque sauce séparément, vous vérifiez la cuisson de la viande et la fraîcheur des légumes. Vous ne découvrez pas si le plat est trop salé au moment où le client le mange !

En informatique, c'est la même chose. Les tests unitaires sont vos "coups de cuillère" pour vérifier que chaque petite unité de votre code (une méthode, une classe) fonctionne exactement comme prévu, de manière isolée. Cela vous permet de modifier votre code plus tard avec une confiance totale : si vous cassez quelque chose, vos tests "crieront" immédiatement.

---

### 1. Préparer son laboratoire : xUnit

#### L'analogie du banc d'essai
Avant de tester la résistance d'un nouveau modèle de casque de vélo, les ingénieurs fixent le casque sur un mannequin dans un environnement contrôlé, à l'abri du vent et de la pluie imprévue.

#### Le problème
Comment s'assurer que notre code fonctionne sans lancer toute l'application (ce qui est lent et fastidieux) ?

#### La solution
Nous créons un projet spécifique de type **xUnit Test Project**. xUnit est un framework qui va "scanner" votre code à la recherche d'attributs spécifiques pour exécuter vos méthodes de test.

<procedure>
<title>Créer un projet de test</title>
<step>Dans votre solution, faites un clic droit sur la solution.</step>
<step>Ajoutez un nouveau projet : "xUnit Test Project".</step>
<step>Nommez-le généralement [NomDuProjet].Tests.</step>
<step>Ajoutez une référence du projet à tester vers le projet de test.</step>
</procedure>

---

### 2. La structure reine : Le pattern AAA

#### L'histoire
Vous voulez tester une télécommande universelle.
1. Vous posez la télécommande sur la table et insérez les piles (**Arrange**).
2. Vous appuyez sur le bouton "Volume +" (**Act**).
3. Vous vérifiez si le niveau sonore affiché est passé de 10 à 11 (**Assert**).

#### La notion
Le pattern **AAA** est la norme pour écrire des tests clairs et maintenables :
*   **Arrange** (Organiser) : On prépare les objets, on initialise les variables.
*   **Act** (Agir) : On appelle la méthode que l'on souhaite tester.
*   **Assert** (Vérifier) : On compare le résultat obtenu au résultat attendu.

#### Exemple concret

```c#
using Xunit;

public class CalculatorTests
{
    [Fact] // Indique à xUnit que c'est une méthode de test
    public void Add_TwoNumbers_ReturnsSum()
    {
        // Arrange
        var calculator = new Calculator();
        int a = 5;
        int b = 3;
        int expected = 8;

        // Act
        int actual = calculator.Add(a, b);

        // Assert
        Assert.Equal(expected, actual);
    }
}
```

#### Diagramme de séquence d'un test

```plantuml
@startuml
participant "xUnit Runner" as Runner
participant "CalculatorTests" as Test
participant "Calculator" as App

Runner -> Test : Execute Add_TwoNumbers_ReturnsSum()
activate Test
Test -> App : new Calculator()
Test -> App : Add(5, 3)
activate App
App --> Test : 8
deactivate App
Test -> Test : Assert.Equal(8, 8)
Test --> Runner : Test Passed
deactivate Test
@enduml
```

---

### 3. Les Assertions de base

#### L'analogie du contrôle technique
Lors d'un contrôle technique, le technicien utilise différents outils : un banc de freinage pour la force, une sonde pour la pollution, un œil averti pour les fissures. Chaque outil vérifie une condition précise.

#### La notion {id="la-notion_1"}
La classe `Assert` propose plusieurs outils pour valider vos résultats :
*   `Assert.Equal(expected, actual)` : Vérifie l'égalité.
*   `Assert.True(condition)` : Vérifie qu'une condition est vraie.
*   `Assert.NotNull(object)` : Vérifie que l'objet n'est pas nul.
*   `Assert.Contains(substring, string)` : Vérifie la présence d'une chaîne.

#### Exercice 1 : Tester une liste de tâches
Vous avez une classe `TaskManager` avec une méthode `AddTask(string taskName)`. Écrivez un test qui vérifie que lorsqu'on ajoute une tâche, la liste n'est plus vide.

```c#
public class TaskManager
{
    public List<string> Tasks { get; } = new List<string>();

    public void AddTask(string name)
    {
        if (string.IsNullOrWhiteSpace(name)) return;
        Tasks.Add(name);
    }
}
```

#### Correction exercice 1 {collapsible='true'}
```c#
using Xunit;
using System.Linq;

public class TaskManagerTests
{
    [Fact]
    public void AddTask_ValidName_AddsTaskToList()
    {
        // Arrange
        var manager = new TaskManager();
        string taskName = "Apprendre xUnit";

        // Act
        manager.AddTask(taskName);

        // Assert
        Assert.Single(manager.Tasks); // Vérifie qu'il y a exactement 1 élément
        Assert.Contains(taskName, manager.Tasks);
    }
}
```

---

### TP : Le système de gestion de compte bancaire

#### Énoncé
Vous devez sécuriser la logique métier d'une classe `BankAccount`.
Un compte possède un solde (`Balance`) et un découvert autorisé (`OverdraftLimit`).

**Étapes :**
1.  Créez la classe `BankAccount` (le code à tester).
2.  Créez un test pour vérifier qu'un dépôt augmente bien le solde.
3.  Créez un test pour vérifier qu'un retrait valide diminue le solde.
4.  Créez un test pour vérifier qu'on ne peut pas retirer plus que le solde + découvert (la méthode de retrait doit retourner `false` ou lancer une exception, ici nous choisirons de retourner un booléen pour rester simple).

#### Correction du TP {collapsible='true'}

<tabs>
<tab title="Code Métier">

```c#
public class BankAccount
{
    public decimal Balance { get; private set; }
    public decimal OverdraftLimit { get; set; }

    public BankAccount(decimal initialBalance)
    {
        Balance = initialBalance;
    }

    public void Deposit(decimal amount)
    {
        if (amount <= 0) return;
        Balance += amount;
    }

    public bool Withdraw(decimal amount)
    {
        if (amount <= 0) return false;
        
        if (Balance + OverdraftLimit >= amount)
        {
            Balance -= amount;
            return true;
        }
        
        return false;
    }
}
```

</tab>
<tab title="Tests xUnit">

```c#
using Xunit;

public class BankAccountTests
{
    [Fact]
    public void Deposit_PositiveAmount_IncreasesBalance()
    {
        // Arrange
        var account = new BankAccount(100);
        
        // Act
        account.Deposit(50);
        
        // Assert
        Assert.Equal(150, account.Balance);
    }

    [Fact]
    public void Withdraw_WithinLimits_DecreasesBalanceAndReturnsTrue()
    {
        // Arrange
        var account = new BankAccount(100);
        account.OverdraftLimit = 50;

        // Act
        bool result = account.Withdraw(130);

        // Assert
        Assert.True(result);
        Assert.Equal(-30, account.Balance);
    }

    [Fact]
    public void Withdraw_ExceedingLimit_DoesNotChangeBalanceAndReturnsFalse()
    {
        // Arrange
        var account = new BankAccount(100);
        account.OverdraftLimit = 20;

        // Act
        bool result = account.Withdraw(150);

        // Assert
        Assert.False(result);
        Assert.Equal(100, account.Balance);
    }
}
```

</tab>
</tabs>

---

### Auto-évaluation

**Questions ouvertes :**
1. Quel est l'objectif principal de la phase "Arrange" dans le pattern AAA ?
2. Pourquoi faut-il éviter d'avoir plusieurs "Act" dans un seul test unitaire ?

**QCM :**
1. Quel attribut est utilisé pour marquer une méthode comme un test simple dans xUnit ?
    - a) `[Fact]`
    - b) `[Test]`
    - c) `[Check]`
2. Que vérifie `Assert.NotNull(myObject)` ?
    - a) Que l'objet a été instancié en mémoire.
    - b) Que l'objet est vide.
    - c) Que l'objet contient des données valides.

---

### Conclusion
Vous venez de poser les bases de la qualité logicielle. En utilisant **xUnit** et le pattern **AAA**, vous transformez votre code d'une simple intuition en une certitude mathématique. Vous avez appris à isoler vos tests et à valider vos hypothèses avec des assertions.

**Pistes pour aller plus loin :**
*   Découvrez comment tester si une méthode lève une exception (`Assert.Throws`).
*   Explorez la couverture de code (Code Coverage) pour savoir quelle part de votre application est testée.

---

### Suggestions de projets

*   **Calculatrice de taxes (Débutant) :** Créez une bibliothèque de calcul de TVA et testez tous les taux (5.5%, 20%, etc.).
    *   *Piste technique :* Console Application + xUnit Project.
*   **Moteur de règles de mot de passe (Intermédiaire) :** Créez une classe qui valide la force d'un mot de passe (longueur, caractères spéciaux) et testez tous les cas limites.
    *   *Piste technique :* Utilisation de Regex et Assert.True/False.