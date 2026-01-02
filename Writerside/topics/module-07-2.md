# Module 7 : La Qualité Logicielle par le Test 2

## Partie 2 : Pour aller plus loin – Tests pilotés par les données et introduction au Mocking

### Objectifs pédagogiques
*   Optimiser les tests en utilisant des jeux de données avec `[Theory]`.
*   Comprendre le concept de "doublure de test" (Mocks) pour isoler les dépendances.
*   Découvrir la méthodologie TDD (Test Driven Development).
*   Apprendre à tester des cas aux limites de manière exhaustive.

---

### Pourquoi est-ce utile ?

Avez-vous déjà remarqué qu'un artisan ne teste pas sa colle sur un seul morceau de bois ? Il l'essaie sur du chêne, du pin, du contreplaqué, par temps sec et par temps humide. Si nous devions écrire un test complet pour chaque situation, notre fichier de test ferait des milliers de lignes !

De plus, comment tester une alarme incendie sans mettre le feu au bâtiment ? On utilise un simulateur. En programmation, c'est le **Mocking**. Cette partie va vous apprendre à devenir un expert en simulation pour tester l'impossible sans casser votre environnement de production.

---

### 1. Les Tests Pilotés par les Données (Theory)

#### L'analogie du trieur de pièces
Imaginez une machine qui doit valider si une pièce de monnaie est authentique. Au lieu de construire une machine différente pour chaque pièce, vous utilisez la même machine et vous y faites passer un sac contenant des pièces de 1€, 2€ et 50cts.

#### Le problème
Comment tester une méthode avec 10 valeurs différentes sans copier-coller 10 fois la structure AAA ?

#### La solution
xUnit propose l'attribut `[Theory]`. Il permet d'exécuter la même logique de test plusieurs fois en injectant des paramètres différents grâce à l'attribut `[InlineData]`.

#### Exemple concret

```c#
using Xunit;

public class AgeValidator
{
    // Vérifie si l'utilisateur est majeur (18 ans ou plus)
    public bool IsAdult(int age) => age >= 18;
}

public class AgeValidatorTests
{
    [Theory]
    [InlineData(18, true)]
    [InlineData(25, true)]
    [InlineData(17, false)]
    [InlineData(0, false)]
    public void IsAdult_VariousAges_ReturnsExpectedResult(
        int age, 
        bool expected)
    {
        // Arrange
        var validator = new AgeValidator();

        // Act
        bool actual = validator.IsAdult(age);

        // Assert
        Assert.Equal(expected, actual);
    }
}
```

#### Exercice 2 : Validation de mot de passe
Créez un test piloté par les données pour une méthode `IsPasswordStrong(string pwd)`. Le mot de passe est considéré fort s'il fait au moins 8 caractères. Testez les cas : "123" (false), "12345678" (true), "" (false), "monSuperMotDePasse" (true).

#### Correction exercice 2 {collapsible='true'}
```c#
using Xunit;

public class PasswordValidatorTests
{
    [Theory]
    [InlineData("123", false)]
    [InlineData("12345678", true)]
    [InlineData("", false)]
    [InlineData("monSuperMotDePasse", true)]
    public void IsPasswordStrong_CheckLength_ReturnsCorrectValidation(
        string password, 
        bool expectedValue)
    {
        // Arrange
        var validator = new PasswordValidator();

        // Act
        bool result = validator.IsPasswordStrong(password);

        // Assert
        Assert.Equal(expectedValue, result);
    }
}

public class PasswordValidator 
{
    public bool IsPasswordStrong(string password) 
    {
        return !string.IsNullOrEmpty(password) && password.Length >= 8;
    }
}
```

---

### 2. Introduction au Mocking (Les Doublures)

#### L'analogie du cascadeur
Dans un film d'action, si une scène demande à l'acteur principal de sauter d'un hélicoptère, on utilise un cascadeur (une doublure). Le cascadeur ressemble à l'acteur, réagit comme lui, mais il est formé pour cette situation spécifique afin de ne pas blesser la star du film.

#### La notion
En C#, votre "star", c'est la **Logique Métier**. Ses dépendances (une base de données, une API météo, un service d'envoi d'emails) sont les scènes dangereuses. Un **Mock** est un objet factice qui remplace une dépendance réelle. Il implémente la même interface mais renvoie des réponses prédéfinies.

#### Pourquoi mocker ?
1. **Vitesse** : Pas besoin d'attendre une réponse réseau.
2. **Fiabilité** : Le test ne dépend pas de l'état du serveur externe.
3. **Isolation** : On ne teste que le code actuel, pas le code du voisin.

```plantuml
@startuml
package "Système en Test" {
    class "OrderProcessor" as OP
}

interface "IEmailService" as IES

class "EmailServiceMock" as Mock

OP .down.> IES : Utilise
Mock .up.|> IES : Implémente (Fake)

note right of Mock
  Simule l'envoi d'email 
  sans envoyer de vrai message
end note
@enduml
```

---

### 3. Le cycle TDD (Test Driven Development)

#### L'analogie du plan d'architecte
On ne construit pas les murs d'une maison pour ensuite dessiner le plan. L'architecte dessine d'abord (le test), puis les ouvriers construisent exactement ce qui est dessiné (le code).

#### La notion {id="la-notion_1"}
Le TDD est une discipline où l'on écrit le test **AVANT** le code. Le cycle est :
1.  **RED** : Écrire un test qui échoue (car la fonctionnalité n'existe pas encore).
2.  **GREEN** : Écrire le code minimal pour faire passer le test.
3.  **REFACTOR** : Améliorer le code sans changer son comportement.

---

### TP : Calculateur de remises complexe

#### Énoncé
Vous travaillez sur un site e-commerce. Vous devez coder un `DiscountCalculator`.
La règle est la suivante :
*   Si le client est "VIP", il a 20% de remise.
*   Si le client n'est pas VIP mais que sa commande dépasse 100€, il a 10% de remise.
*   Sinon, aucune remise.

**Étapes :**
1.  Identifiez les données d'entrée : `isVip` (bool) et `amount` (decimal).
2.  Utilisez `[Theory]` pour tester tous les scénarios en une seule méthode.
3.  Appliquez la démarche TDD : écrivez les `InlineData` et le test, lancez-le (il échouera/ne compilera pas), puis créez la classe `DiscountCalculator`.

#### Correction du TP {collapsible='true'}

```c#
using Xunit;

// 1. Le test (écrit en premier dans une approche TDD)
public class DiscountCalculatorTests
{
    [Theory]
    [InlineData(true, 50, 40)]   // VIP : 20% de 50 = 10 -> reste 40
    [InlineData(true, 200, 160)] // VIP : 20% de 200 = 40 -> reste 160
    [InlineData(false, 150, 135)]// Non-VIP > 100€ : 10% de 150 = 15 -> 135
    [InlineData(false, 50, 50)]  // Non-VIP < 100€ : 0% -> 50
    public void CalculateFinalPrice_ShouldApplyCorrectDiscount(
        bool isVip, 
        decimal originalAmount, 
        decimal expectedAmount)
    {
        // Arrange
        var calculator = new DiscountCalculator();

        // Act
        decimal actual = calculator.CalculateFinalPrice(originalAmount, isVip);

        // Assert
        Assert.Equal(expectedAmount, actual);
    }
}

// 2. Le code métier (implémenté pour satisfaire les tests)
public class DiscountCalculator
{
    public decimal CalculateFinalPrice(decimal amount, bool isVip)
    {
        if (isVip)
        {
            return amount * 0.8m;
        }

        if (amount > 100)
        {
            return amount * 0.9m;
        }

        return amount;
    }
}
```

---

### Auto-évaluation

**Questions ouvertes :**
1. Quel est l'avantage principal de `[Theory]` par rapport à `[Fact]` ?
2. Dans quel cas est-il indispensable d'utiliser un Mock plutôt qu'un objet réel ?
3. Expliquez l'étape "Refactor" du cycle TDD.

**QCM :**
1. L'attribut `[InlineData]` sert à :
    - a) Passer des arguments à une méthode de test `[Theory]`.
    - b) Définir le nom du test.
    - c) Sauvegarder les résultats du test dans une base de données.
2. Qu'est-ce qu'une "doublure" (Mock) ?
    - a) Une copie exacte du code de production.
    - b) Un deuxième développeur qui vérifie votre code.
    - c) Un objet simplifié qui simule le comportement d'une dépendance.
3. En TDD, que signifie la phase "Red" ?
    - a) Le test échoue.
    - b) Le code est trop complexe.
    - c) L'ordinateur a surchauffé

---

### Conclusion
Bravo ! Vous avez franchi une étape cruciale vers le professionnalisme. En maîtrisant les tests pilotés par les données et le concept de Mocking, vous savez maintenant comment tester des scénarios complexes de manière élégante et isolée. Le TDD, bien que demandant de la pratique, est votre meilleur allié pour concevoir des architectures propres dès le premier jour.

**Pistes pour aller plus loin :**
*   Apprenez à utiliser une bibliothèque de Mocking comme **Moq** ou **NSubstitute**.
*   Étudiez les tests d'intégration, qui vérifient que plusieurs composants fonctionnent bien ensemble.

---

### Suggestions de projets

*   **Validateur de plaque d'immatriculation (Débutant) :** Créez des tests pilotés par les données pour vérifier différents formats de plaques (FR, BE, etc.).
    *   *Piste technique :* `[Theory]` avec des chaînes de caractères complexes.
*   **Simulateur de météo (Intermédiaire) :** Créez un service qui donne des conseils vestimentaires en fonction de la météo. Utilisez une interface pour le service météo et testez votre logique avec des données simulées.
    *   *Piste technique :* Création d'une interface `IWeatherProvider` et d'une classe `AdviceService`.