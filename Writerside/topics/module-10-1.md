# Module 10 : Architecture Logicielle et Design Patterns

## Partie 1 : L’essentiel – Découplage avec le Repository et l'Injection de Dépendances

### Objectifs pédagogiques
*   Comprendre le concept de couplage fort et ses dangers.
*   Implémenter le pattern **Repository** pour isoler l'accès aux données.
*   Maîtriser l'**Injection de Dépendances (DI)** par constructeur.
*   Utiliser des interfaces pour rendre le code testable et évolutif.

---

### Pourquoi est-ce utile ?

Imaginez que vous achetez une lampe dont l'ampoule est soudée directement aux fils électriques. Si l'ampoule grille, vous devez jeter toute la lampe ! C'est ce qu'on appelle un **couplage fort**.

Dans une application bien conçue, la lampe possède une douille standard. Vous pouvez visser une ampoule LED, halogène ou connectée sans rien changer à la lampe. En programmation, le pattern Repository et l'Injection de Dépendances sont la "douille" de votre application. Ils permettent de changer de base de données ou de moteur de calcul sans jamais toucher à votre logique métier.

---

### 1. Le Pattern Repository : Le bibliothécaire

#### L'analogie du bibliothécaire
Dans une bibliothèque, vous ne fouillez pas vous-même dans les réserves. Vous demandez au bibliothécaire : "Donnez-moi le livre *Le Petit Prince*". Vous ne savez pas s'il est rangé sur une étagère en bois, dans un coffre-fort ou sur un serveur numérique. Le bibliothécaire masque la complexité du stockage.

#### Le problème
Si votre logique métier contient des requêtes SQL ou des accès directs aux fichiers JSON, vous ne pourrez jamais changer de mode de stockage sans tout réécrire.

#### La solution
On crée une **Interface** (le contrat) et une classe **Repository** (l'implémentation) qui gère techniquement les données.

#### Exemple concret

```c#
// Le contrat : ce qu'on peut faire, sans dire COMMENT
public interface IProductRepository
{
    Product GetById(int id);
    void Save(Product product);
}

// L'implémentation concrète (ici en JSON)
public class JsonProductRepository : IProductRepository
{
    public Product GetById(int id) 
    {
        // Logique de lecture du fichier JSON...
        return new Product(); 
    }

    public void Save(Product product)
    {
        // Logique d'écriture du fichier JSON...
    }
}
```

---

### 2. L'Injection de Dépendances (DI)

#### L'analogie du menu de restaurant
Au lieu de forcer le cuisinier à fabriquer lui-même ses poêles et ses couteaux avant de cuisiner (`new Knife()`), on lui fournit (on lui "injecte") ses outils dès qu'il commence sa journée. Il peut ainsi se concentrer sur sa seule mission : cuisiner.

#### La notion
Plutôt que de créer une instance d'une classe à l'intérieur d'une autre avec le mot-clé `new`, on demande la dépendance via le **constructeur**.

#### Pourquoi ?
Cela permet de passer un "faux" Repository (un Mock) pendant les tests unitaires, ou de changer d'implémentation sans modifier la classe qui l'utilise.

#### Exemple concret {id="exemple-concret_1"}

```c#
public class ProductService
{
    private readonly IProductRepository _repository;

    // On injecte l'interface, pas la classe concrète !
    public ProductService(IProductRepository repository)
    {
        _repository = repository;
    }

    public void UpdatePrice(int productId, decimal newPrice)
    {
        var product = _repository.GetById(productId);
        product.Price = newPrice;
        _repository.Save(product);
    }
}
```

#### Diagramme de classe (Découplage)

```plantuml
@startuml
interface IProductRepository {
    +GetById(id: int): Product
    +Save(p: Product)
}

class JsonProductRepository {
    +GetById(id: int): Product
    +Save(p: Product)
}

class ProductService {
    -repository: IProductRepository
    +UpdatePrice(id, price)
}

IProductRepository <|.. JsonProductRepository
ProductService o-> IProductRepository : utilise via injection
@enduml
```

---

### Exercice 1 : Créer un Repository d'utilisateurs
1. Créez une interface `IUserRepository` avec une méthode `GetByEmail(string email)`.
2. Créez une classe `InMemoryUserRepository` qui stocke les utilisateurs dans une `List<User>` pour simuler une base de données.

#### Correction exercice 1 {collapsible='true'}
```c#
public class User { public string Email { get; set; } }

public interface IUserRepository
{
    User GetByEmail(string email);
}

public class InMemoryUserRepository : IUserRepository
{
    private List<User> _users = new List<User>();

    public User GetByEmail(string email)
    {
        return _users.FirstOrDefault(u => u.Email == email);
    }
}
```

---

### TP : Le Système de Notification Découplé

#### Énoncé
Vous devez concevoir un système qui envoie des messages de bienvenue. Le système doit être capable de changer de mode d'envoi (Email ou SMS) sans modifier la logique principale.

**Étapes :**
1. Créez une interface `IMessageService` avec une méthode `SendMessage(string target, string content)`.
2. Créez deux implémentations : `EmailService` et `SmsService` (qui affichent juste un message en console).
3. Créez une classe `WelcomeManager` qui utilise l'injection de dépendances pour recevoir un `IMessageService`.
4. Dans le `Main`, montrez comment vous pouvez passer d'un service à l'autre simplement en changeant l'objet injecté.

#### Correction du TP {collapsible='true'}

<tabs>
<tab title="Interfaces et Services">

```c#
public interface IMessageService
{
    void SendMessage(string target, string content);
}

public class EmailService : IMessageService
{
    public void SendMessage(string target, string content)
    {
        Console.WriteLine($"[EMAIL] To {target}: {content}");
    }
}

public class SmsService : IMessageService
{
    public void SendMessage(string target, string content)
    {
        Console.WriteLine($"[SMS] To {target}: {content}");
    }
}
```

</tab>
<tab title="Logique Métier (Le Manager)">

```c#
public class WelcomeManager
{
    private readonly IMessageService _messageService;

    // Le manager ne sait pas s'il envoie un SMS ou un Email
    public WelcomeManager(IMessageService messageService)
    {
        _messageService = messageService;
    }

    public void GreetUser(string userName, string contact)
    {
        string text = $"Bienvenue sur notre plateforme, {userName} !";
        _messageService.SendMessage(contact, text);
    }
}
```

</tab>
<tab title="Exécution (Le Main)">

```c#
class Program
{
    static void Main()
    {
        // On choisit la stratégie ici (souvent fait par un conteneur DI)
        IMessageService myService = new EmailService();
        
        // On injecte la dépendance
        var manager = new WelcomeManager(myService);
        manager.GreetUser("Alice", "alice@email.com");

        // Si on veut changer pour les SMS, on ne touche pas à WelcomeManager !
        var managerSms = new WelcomeManager(new SmsService());
        managerSms.GreetUser("Bob", "0601020304");
    }
}
```

</tab>
</tabs>

---

### Auto-évaluation

**Questions ouvertes :**
1. Quel est l'inconvénient majeur d'utiliser le mot-clé `new` pour créer une dépendance à l'intérieur d'une classe ?
2. En quoi l'utilisation d'une interface facilite-t-elle les tests unitaires ?

**QCM :**
1. Qu'est-ce qu'un Repository ?
    - a) Un dossier où on range le code.
    - b) Un pattern qui isole la logique d'accès aux données.
    - c) Un type de base de données.
2. Où se fait généralement l'injection de dépendances ?
    - a) Dans le constructeur de la classe.
    - b) Dans le fichier de configuration JSON.
    - c) Directement dans la base de données.
3. Pourquoi utilise-t-on le mot-clé `readonly` pour le champ de la dépendance injectée ?
    - a) Pour empêcher de modifier la dépendance après l'initialisation.
    - b) Pour que le code soit plus rapide.
    - c) Pour crypter les données.

---

### Conclusion
Vous avez fait un pas de géant vers le développement professionnel ! En séparant vos responsabilités avec le **Repository** et en découplant vos classes avec l'**Injection de Dépendances**, vous créez des systèmes robustes, faciles à tester et prêts pour le changement. C'est la base de toute architecture logicielle moderne.

**Pistes pour aller plus loin :**
*   Découvrez les conteneurs de services automatiques (comme `Microsoft.Extensions.DependencyInjection`).
*   Apprenez les cycles de vie des services (Transient, Scoped, Singleton).

---

### Suggestions de projets

*   **Gestionnaire de Stock multi-support (Intermédiaire) :** Créez une application de stock qui peut sauvegarder soit en JSON, soit en CSV en changeant simplement le Repository injecté.
    *   *Piste technique :* Une interface `IStockRepository` et deux implémentations concrètes.
*   **Système de Log flexible (Intermédiaire) :** Un service qui peut écrire des logs soit dans la console, soit dans un fichier, selon ce qui lui est injecté au démarrage.
    *   *Piste technique :* Injection d'une interface `ILogger`.