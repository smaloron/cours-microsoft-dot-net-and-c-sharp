# Module 5 : Maîtriser les Données et Introduction aux ORM - Pour aller plus loin

## Objectifs pédagogiques

À la fin de cette section, vous serez capable de :

* **Exécuter** des commandes de modification de données (**INSERT**, **UPDATE**, **DELETE**) avec ADO.NET.
* **Récupérer** des valeurs scalaires (un seul résultat) et les ID auto-générés.
* **Comprendre** le concept de **ORM** (Object-Relational Mapping) et ses avantages.
* **Avoir un aperçu** d'**Entity Framework Core**, l'ORM de référence de l'écosystème .NET.

## Introduction : Devenir le Gestionnaire de l'Entrepôt

Dans la première partie, vous étiez un analyste : vous saviez trouver et extraire des informations de l'entrepôt de
données. Maintenant, vous allez obtenir les clés de l'entrepôt et devenir le gestionnaire. Votre rôle s'étend : vous
allez non seulement consulter les stocks, mais aussi **ajouter** de nouvelles marchandises, **mettre à jour** les
étiquettes et **retirer** les articles obsolètes.

Cela implique plus de responsabilités. Une mauvaise manipulation peut corrompre les données. Nous allons donc voir
comment effectuer ces opérations de manière sûre avec ADO.NET. Puis, nous découvrirons une technologie révolutionnaire
qui vous donne un "assistant robotisé" pour gérer l'entrepôt : les **ORM**. Cet assistant comprend directement vos
objets C# et se charge de les traduire en opérations complexes sur la base de données, vous évitant un travail
fastidieux et répétitif.

## 1. Modifier les Données avec ADO.NET (CRUD)

Les opérations de modification (**C**reate, **U**pdate, **D**elete) sont similaires à la lecture, mais avec une
différence clé : au lieu d'utiliser `ExecuteReader()`, on utilise `ExecuteNonQuery()`. Cette méthode exécute la commande
et retourne simplement le **nombre de lignes affectées** par l'opération.

### Insérer des données (`INSERT`)

L'insertion est simple, mais un défi courant est de récupérer l'ID auto-généré par la base de données (la clé primaire)
pour l'enregistrement que l'on vient de créer. La plupart des SGBD proposent un moyen de le faire en une seule requête.

```c#
using System;
using Microsoft.Data.SqlClient;

class AdoNetInsert
{
    static void Main(string[] args)
    {
        string connectionString = "Server=localhost;Database=MaBD;Trusted_Connection=True;TrustServerCertificate=True;";
        string newProductName = "Casque Audio";
        decimal newProductPrice = 99.99m; // 'm' pour le type decimal

        try
        {
            using (var connection = new SqlConnection(connectionString))
            {
                connection.Open();
                
                // La requête SQL pour insérer ET récupérer le nouvel ID.
                // SCOPE_IDENTITY() est spécifique à SQL Server.
                string sql = "INSERT INTO Products (Name, Price) VALUES (@name, @price);" +
                             "SELECT CAST(SCOPE_IDENTITY() as int);";
                
                using (var command = new SqlCommand(sql, connection))
                {
                    command.Parameters.AddWithValue("@name", newProductName);
                    command.Parameters.AddWithValue("@price", newProductPrice);

                    // ExecuteScalar() est parfait pour récupérer une seule valeur.
                    int newProductId = (int)command.ExecuteScalar();
                    
                    Console.WriteLine(
                        $"Produit '{newProductName}' créé avec l'ID : {newProductId}"
                    );
                }
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Erreur : {ex.Message}");
        }
    }
}
```

* `ExecuteScalar()` : Exécute une requête et retourne la première valeur de la première ligne du résultat. Idéal pour
  les `COUNT(*)`, les `MAX(Price)` ou, comme ici, pour récupérer un ID.

### Mettre à jour et Supprimer des données (`UPDATE`, `DELETE`)

Ces deux opérations sont très similaires. Elles utilisent `ExecuteNonQuery()`. La partie la plus importante est la
clause `WHERE`, qui doit être paramétrée pour cibler précisément la ou les lignes à modifier ou supprimer.

```c#
class AdoNetUpdateDelete
{
    // Méthode pour mettre à jour le prix d'un produit
    public void UpdateProductPrice(int productId, decimal newPrice)
    {
        string sql = "UPDATE Products SET Price = @price WHERE ProductId = @id";
        // ... (créer connexion, commande, ajouter paramètres @price et @id)
        // int rowsAffected = command.ExecuteNonQuery();
        // Console.WriteLine($"{rowsAffected} ligne(s) mise(s) à jour.");
    }

    // Méthode pour supprimer un produit
    public void DeleteProduct(int productId)
    {
        string sql = "DELETE FROM Products WHERE ProductId = @id";
        // ... (créer connexion, commande, ajouter paramètre @id)
        // int rowsAffected = command.ExecuteNonQuery();
        // Console.WriteLine($"{rowsAffected} ligne(s) supprimée(s).");
    }
}
```

<warning>
**La prudence est de mise !**
Une commande `UPDATE` ou `DELETE` sans clause `WHERE` affectera **toutes les lignes de la table**. C'est une erreur catastrophique. Assurez-vous toujours que votre clause `WHERE` est correcte et paramétrée.
</warning>

### Exercice 3 : Augmenter le prix d'une catégorie

Créez une méthode qui prend un ID de catégorie et un pourcentage d'augmentation. Cette méthode doit augmenter le prix de
tous les produits de cette catégorie de ce pourcentage.
Par exemple, `IncreaseCategoryPrice(2, 10.0)` augmenterait de 10% le prix de tous les produits de la catégorie 2.
Affichez le nombre de produits dont le prix a été mis à jour.

### Correction exercice 3 {collapsible='true'}

```c#
using System;
using Microsoft.Data.SqlClient;

class PriceUpdater
{
    private static string _cs = "Server=localhost;Database=MaBD;Trusted_Connection=True;TrustServerCertificate=True;";

    public static void IncreaseCategoryPrice(int categoryId, double percentage)
    {
        // On calcule le multiplicateur. Ex: +10% => 1.10
        decimal multiplier = 1 + (decimal)(percentage / 100.0);

        string sql = "UPDATE Products SET Price = Price * @multiplier " +
                     "WHERE CategoryId = @categoryId";
        
        try
        {
            using (var conn = new SqlConnection(_cs))
            {
                conn.Open();
                using (var cmd = new SqlCommand(sql, conn))
                {
                    cmd.Parameters.AddWithValue("@multiplier", multiplier);
                    cmd.Parameters.AddWithValue("@categoryId", categoryId);

                    int rowsAffected = cmd.ExecuteNonQuery();

                    Console.WriteLine(
                        $"{rowsAffected} produit(s) de la catégorie {categoryId} " +
                        $"ont été mis à jour."
                    );
                }
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Erreur : {ex.Message}");
        }
    }

    static void Main(string[] args)
    {
        // Augmente de 10% le prix des produits de la catégorie 1
        IncreaseCategoryPrice(1, 10.0);
    }
}
```

---

## 2. L'Assistant Robotisé : Introduction aux ORM et à Entity Framework Core

### Le problème : la "plomberie" d'ADO.NET

Vous l'avez remarqué, même pour des opérations simples, ADO.NET est verbeux :

* Ouvrir/fermer les connexions.
* Créer les commandes, ajouter les paramètres un par un.
* Boucler sur un `DataReader` et mapper manuellement chaque colonne à une propriété d'objet.
* Écrire des chaînes de caractères SQL, sans aide de l'IDE ni vérification à la compilation.

Ce travail de "plomberie" est répétitif et source d'erreurs. Et si on pouvait simplement manipuler nos objets C# et
laisser un outil intelligent générer tout ce code ADO.NET pour nous ?

### La solution : le Mapping Objet-Relationnel (ORM)

Un **ORM (Object-Relational Mapper)** est une bibliothèque qui fait le pont entre le monde orienté objet de votre
application et le monde relationnel de votre base de données.
Son travail est de **mapper** une classe C# (`Product`) à une table SQL (`Products`), et les propriétés de la classe aux
colonnes de la table.

**Entity Framework Core (EF Core)** est l'ORM officiel, moderne et multiplateforme de Microsoft.

Avec EF Core, notre code de lecture devient :

```c#
// Avant (ADO.NET)
// (Tout le code du repository...)

// Après (EF Core)
using (var dbContext = new MyDbContext())
{
    var products = dbContext.Products.ToList();
}
```

Et le code d'insertion :

```c#
// Avant (ADO.NET)
// (INSERT INTO... ExecuteScalar...)

// Après (EF Core)
using (var dbContext = new MyDbContext())
{
    var newProduct = new Product { Name = "Stylo", Price = 1.99m };
    dbContext.Products.Add(newProduct);
    dbContext.SaveChanges(); // C'est ici que la magie opère !
}
```

C'est tout ! EF Core se charge de :

* Gérer la connexion.
* Générer la requête SQL paramétrée.
* Exécuter la commande.
* Mapper les résultats dans des objets.

### Comment ça marche ? (Vue d'ensemble)

1. **Le DbContext** : C'est la classe centrale de EF Core. Elle représente votre session avec la base de données. Vous y
   déclarez les tables que vous voulez manipuler sous forme de `DbSet<T>`.
2. **Les Entités** : Ce sont vos classes de modèle (POCO - Plain Old C# Object) comme `Product` ou `Employee`.
3. **LINQ to Entities** : La beauté d'EF Core est qu'il intègre un fournisseur LINQ. Vous écrivez une requête LINQ, et
   EF Core la **traduit** en une requête SQL optimisée !

```c#
// Code EF Core
var expensiveProducts = dbContext.Products
    .Where(p => p.Price > 100)
    .OrderBy(p => p.Name)
    .ToList();

// SQL généré par EF Core (approximativement)
// SELECT * FROM [Products] AS [p]
// WHERE [p].[Price] > 100
// ORDER BY [p].[Name]
```

<tip>
**Pourquoi apprendre ADO.NET alors ?**
1.  **Compréhension** : Savoir ce que fait un ORM "sous le capot" est essentiel pour le débogage et l'optimisation.
2.  **Performance** : Pour des scénarios très spécifiques et critiques en performance (bulk insert, requêtes ultra-complexes), ADO.NET (ou un micro-ORM comme Dapper) peut être plus rapide.
3.  **Projets existants** : Vous travaillerez certainement sur des projets qui utilisent ADO.NET directement.
</tip>

### Mise en oeuvre d'Entity Framework

#### Installation

Il faut tout d'abord installer quelques packages avec Nuget :

- Microsoft.EntityFrameworkCore
- Npgsql.EntityFrameworkCore.PostgreSQL (pour utiliser Postgre)
- Microsoft.EntityFrameworkCore.Tools

#### Création de l'entité et mapping ORM

C'est une classe C# simple (POCO). Elle est la **représentation logique** d'une donnée.

- **Rôle :** Transporter les données dans votre application.
- **Analogie :** C'est une fiche cartonnée remplie d'informations sur un produit spécifique.

```c#
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

[Table("products")]
public class Product
{
    [Key]
    public int Id { get; set; }

    [Required]
    [Column("name")]
    [MaxLength(200)]
    public string Name { get; set; }

    [Column("price", TypeName = "numeric(10,2)")]
    public decimal Price { get; set; }
}

```

#### Création dun contexte

C'est l'élément le plus important d'EF Core. Il fait le lien entre les deux mondes.

- **Le Mapping :** Grâce aux attributs (comme `[Table]` ou `[Column]`), le DbContext sait que la propriété C# `Price`
  correspond à la colonne SQL `price`.
- **Le Suivi des modifications (Change Tracking) :** Quand vous modifiez une propriété d'un objet `Product`, le
  DbContext le remarque. Lorsque vous appelez `SaveChanges()`, il génère automatiquement la commande SQL `UPDATE`
  correspondante.
- **La Traduction LINQ :** Lorsque vous écrivez `Products.Where(p => p.Price > 10)`, le DbContext traduit cela en
  `SELECT * FROM products WHERE price > 10`.

**Schéma du flux de données :**

```text
[ Application C# ]  <-- (Objets/Entités) -->  [ DbContext ]  <-- (SQL/Requêtes) -->  [ Base de Données PostgreSQL ]
```

```c#
using Microsoft.EntityFrameworkCore;

public class StoreContext : DbContext
{
    // Cette propriété représente la table "products"
    public DbSet<Product> Products { get; set; }

    // Configuration de la connexion à PostgreSQL
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseNpgsql("Host=localhost;Database=MaBD;Username=postgres;Password=mon_mot_de_passe");
    }
}
```


### Exercice 4 : Réécrire une requête en "mode EF Core"

Traduisez la requête LINQ et ADO.NET de l'exercice 1 (trouver les prénoms des personnes majeures, triés) en une seule
requête LINQ to Entities, comme si vous utilisiez EF Core. Vous n'avez pas besoin de mettre en place EF Core, juste
d'écrire le code C# correspondant.

### Correction exercice 4 {collapsible='true'}

Le code est remarquablement similaire, mais le contexte est différent. Au lieu d'opérer sur une `List<Person>` en
mémoire, il opère sur un `DbSet<Person>` qui représente la table en base de données.

```c#
// dbContext est une instance de votre classe DbContext
// qui a une propriété DbSet<Person> nommée People.

var adultNames = dbContext.People
    .Where(person => person.Age >= 18)
    .OrderBy(person => person.FirstName)
    .Select(person => person.FirstName)
    .ToList(); // .ToList() exécute la requête sur la BDD.

// À ce stade, 'adultNames' est une List<string> en mémoire.
foreach (var name in adultNames)
{
    Console.WriteLine(name);
}
```

La différence cruciale est que le filtrage et le tri sont effectués **par la base de données**, ce qui est beaucoup plus
efficace que de charger toute la table en mémoire pour la filtrer ensuite.

---

## Travaux Pratiques : Un Mini-Repository avec EF Core

Ce TP est plus théorique, car la mise en place d'EF Core demande plusieurs étapes (installation de paquets, création du
DbContext, etc.). L'objectif est de vous familiariser avec la **syntaxe** et la **philosophie** d'EF Core.

### Contexte

Imaginez que vous avez déjà configuré EF Core avec :

* Une classe `Product`.
* Un `DbContext` nommé `StoreContext` qui contient `public DbSet<Product> Products { get; set; }`.

### Étape 1 : Créer un produit

Écrivez le code d'une méthode `void CreateProduct(Product product)` qui ajoute un nouveau produit à la base de données.

### Étape 2 : Lire un produit par son ID

Écrivez le code d'une méthode `Product GetProductById(int id)` qui retourne un produit en fonction de son ID.

### Étape 3 : Mettre à jour un produit

Écrivez le code d'une méthode `void UpdateProduct(Product productToUpdate)` qui met à jour un produit existant.

### Étape 4 : Supprimer un produit

Écrivez le code d'une méthode `void DeleteProduct(int id)` qui supprime un produit par son ID.

### Correction du TP {collapsible='true'}

```c#
using System.Linq;

// On suppose que ces classes existent déjà.
public class Product { public int Id { get; set; } /* ... autres props */ }
public class StoreContext : Microsoft.EntityFrameworkCore.DbContext { public Microsoft.EntityFrameworkCore.DbSet<Product> Products { get; set; } }

public class ProductRepositoryEfCore
{
    // Étape 1 : Créer
    public void CreateProduct(Product product)
    {
        using (var context = new StoreContext())
        {
            context.Products.Add(product);
            context.SaveChanges();
        }
    }

    // Étape 2 : Lire
    public Product GetProductById(int id)
    {
        using (var context = new StoreContext())
        {
            // Find est optimisé pour la recherche par clé primaire.
            return context.Products.Find(id);
        }
    }

    // Étape 3 : Mettre à jour
    public void UpdateProduct(Product productToUpdate)
    {
        using (var context = new StoreContext())
        {
            context.Products.Update(productToUpdate);
            context.SaveChanges();
        }
    }

    // Étape 4 : Supprimer
    public void DeleteProduct(int id)
    {
        using (var context = new StoreContext())
        {
            // On doit d'abord trouver l'entité pour la supprimer.
            var productToDelete = context.Products.Find(id);
            if (productToDelete != null)
            {
                context.Products.Remove(productToDelete);
                context.SaveChanges();
            }
        }
    }
}
```

---

## Auto-évaluation

1. **QCM : Quelle méthode de `DbCommand` est utilisée pour exécuter une requête `INSERT` ou `UPDATE` ?**
   - a) `ExecuteReader()`
   - b) `ExecuteScalar()`
   - c) `ExecuteNonQuery()`
   - d) `ExecuteUpdate()`

2. **Question ouverte :** Qu'est-ce qu'un ORM ? Citez au moins deux avantages à utiliser un ORM comme Entity Framework
   Core par rapport à ADO.NET.

3. **QCM : Dans Entity Framework Core, quelle méthode déclenche l'envoi des modifications (ajouts, mises à jour,
   suppressions) à la base de données ?**
   - a) `Commit()`
   - b) `SaveChanges()`
   - c) `Execute()`
   - d) `UpdateDatabase()`

4. **Question ouverte :** Pourquoi la récupération d'un ID auto-généré après une insertion est-elle une opération
   importante ?

5. **QCM : Que fait la requête LINQ suivante avec EF Core ? `dbContext.Users.Where(u => u.IsActive).ToList()`**
   - a) Elle charge toute la table `Users` en mémoire, puis la filtre en C#.
   - b) Elle génère une requête SQL `SELECT * FROM Users WHERE IsActive = 1` et ne charge que les résultats.
   - c) Elle met à jour tous les utilisateurs pour qu'ils deviennent actifs.
   - d) Elle ne compile pas.

---

## Conclusion : Vous êtes Prêt pour les Applications de Données Modernes

Ce module vous a fait traverser le spectre de l'accès aux données en .NET, du niveau le plus bas au plus haut niveau
d'abstraction. Vous avez acquis une compréhension complète et nuancée de la manière dont les applications .NET "parlent"
aux bases de données.

Vous savez désormais :

* Effectuer **toutes les opérations CRUD** de manière sécurisée avec ADO.NET.
* **Comprendre** la philosophie et les immenses gains de productivité apportés par les **ORM**.
* **Reconnaître** la syntaxe et le mode de fonctionnement d'**Entity Framework Core**, vous préparant à l'utiliser dans
  de futurs projets.

Vous avez les compétences nécessaires pour construire le "backend" de presque n'importe quelle application, de la plus
simple à la plus complexe. Le prochain module portera sur l'assemblage final : comment structurer, compiler et déployer
votre application pour qu'elle soit utilisée par d'autres.

## Suggestions de projets pour pratiquer

1. **Application de gestion de tâches (ToDo List) avec ADO.NET (Niveau : Intermédiaire)**
    * **Description** : Créez une application console complète qui permet d'ajouter, lister, marquer comme terminée (
      UPDATE) et supprimer des tâches stockées dans une base de données.
    * **Piste technique** : Créez une classe `TaskRepository` qui encapsule tout le code ADO.NET pour les 4 opérations
      CRUD. Votre `Main` appellera les méthodes de ce repository.

2. **Apprendre les bases d'EF Core (Niveau : Intermédiaire)**
    * **Description** : C'est le moment de se lancer ! Suivez le tutoriel officiel de Microsoft "Get Started with EF
      Core" pour créer une petite application console qui utilise une base de données locale (SQLite ou SQL Server
      LocalDB).
    * **Piste technique** : Ce projet vous guidera à travers l'installation des paquets NuGet, la création du
      `DbContext`, la définition des entités et l'exécution de vos premières migrations de base de données. C'est le
      meilleur moyen de mettre en pratique la théorie vue ici.