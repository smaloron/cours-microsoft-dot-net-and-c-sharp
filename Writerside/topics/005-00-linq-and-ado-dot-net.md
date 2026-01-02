# Module 5 : Interroger vos Données avec LINQ et ADO.NET - L'essentiel

## Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Utiliser** **LINQ** (Language-Integrated Query) pour interroger et manipuler n'importe quelle collection de données
  en mémoire.
* **Comprendre** l'architecture de base d'**ADO.NET** pour la communication avec les bases de données.
* **Établir** une connexion à une base de données en utilisant le mode connecté.
* **Exécuter** des requêtes SQL pour lire des données (`SELECT`) de manière sécurisée et efficace.
* **Prévenir** les attaques par injection SQL en utilisant des requêtes paramétrées.

## Introduction : Devenir Analyste de Données

Imaginez que vous êtes un analyste de données. Votre mission est de trouver des informations cruciales. Parfois, ces
informations se trouvent dans un simple tableur Excel sur votre bureau (une **collection en mémoire**). D'autres fois,
elles sont stockées dans l'immense entrepôt de données central de votre entreprise (une **base de données**).

Pour votre tableur, vous utilisez des filtres, des tris, des formules. Pour l'entrepôt, vous devez utiliser un terminal
spécial et un langage de requête strict. Ce serait formidable d'avoir un langage de recherche universel, n'est-ce pas ?

C'est exactement ce que nous allons découvrir. **LINQ** est votre langage de recherche universel, incroyablement
puissant pour "parler" à vos collections en mémoire. **ADO.NET** est votre "terminal sécurisé" pour communiquer avec les
bases de données externes. Ce module vous donne les deux compétences clés pour devenir un expert de la donnée.

## 1. LINQ : Votre Langage de Recherche Universel

### Le problème : interroger des listes, un vrai casse-tête

Avant LINQ, si vous vouliez trouver tous les produits de plus de 50€ dans une liste et les trier par nom, vous deviez
écrire une boucle `foreach`, avec des `if` à l'intérieur, stocker les résultats dans une autre liste, puis appeler une
méthode de tri. C'était long, verbeux et sujet aux erreurs.

### La solution : parler à vos données

**LINQ (Language-Integrated Query)** intègre la capacité d'interroger des données directement dans le langage C#. C'est
comme si votre liste comprenait directement des ordres comme "filtre", "trie" et "transforme". LINQ peut s'utiliser sur
des collections, des bases de données, des fichiers XML... C'est pour cela qu'on l'appelle universel.

LINQ s'appuie énormément sur les délégués et les expressions lambda que nous avons vus. Il existe deux syntaxes, mais
nous nous concentrerons sur la **syntaxe de méthode**, la plus courante.

```c#
using System;
using System.Collections.Generic;
using System.Linq; // Ce 'using' est INDISPENSABLE pour LINQ !

public class Product
{
    public string Name { get; set; }
    public double Price { get; set; }
    public string Category { get; set; }
}

class LinqExample
{
    static void Main(string[] args)
    {
        var products = new List<Product>
        {
            new Product { Name = "Livre C#", Price = 25.50, Category = "Livres" },
            new Product { Name = "Souris Gamer", Price = 75.00, Category = "Électronique" },
            new Product { Name = "Clavier Méca", Price = 120.00, Category = "Électronique" },
            new Product { Name = "Mug Développeur", Price = 15.00, Category = "Accessoires" }
        };

        // On veut les noms des produits électroniques chers, triés par prix.
        var expensiveElectronicProductNames = products
            .Where(p => p.Category == "Électronique" && p.Price > 100)
            .OrderByDescending(p => p.Price)
            .Select(p => p.Name); // Ne sélectionne que la propriété Name

        Console.WriteLine("Produits électroniques chers :");
        foreach (var name in expensiveElectronicProductNames)
        {
            Console.WriteLine($"- {name}");
        }
    }
}
```

**Décortiquons la chaîne d'appels :**

* `.Where(p => ...)` : Filtre la liste. Ne garde que les éléments pour lesquels la lambda retourne `true`.
* `.OrderByDescending(p => ...)` : Trie la liste en ordre décroissant, basé sur la valeur retournée par la lambda.
* `.Select(p => ...)` : Transforme la liste. Ici, on passe d'une liste de `Product` à une liste de `string`.

### Exercice 1 : Interroger une liste de personnes

Soit la liste de `Person` suivante. Utilisez LINQ pour trouver les prénoms de toutes les personnes majeures (âge >= 18),
triés par ordre alphabétique.

```c#
public class Person { public string FirstName; public int Age; }
var people = new List<Person>
{
    new Person { FirstName = "Alice", Age = 30 },
    new Person { FirstName = "Bob", Age = 17 },
    new Person { FirstName = "Charlie", Age = 45 },
    new Person { FirstName = "Diana", Age = 16 }
};
```

### Correction exercice 1 {collapsible='true'}

```c#
using System;
using System.Collections.Generic;
using System.Linq;

public class Person { public string FirstName; public int Age; }

class LinqExercise
{
    static void Main(string[] args)
    {
        var people = new List<Person>
        {
            new Person { FirstName = "Alice", Age = 30 },
            new Person { FirstName = "Bob", Age = 17 },
            new Person { FirstName = "Charlie", Age = 45 },
            new Person { FirstName = "Diana", Age = 16 }
        };

        // On enchaîne les opérateurs LINQ
        var adultNames = people
            .Where(person => person.Age >= 18)
            .OrderBy(person => person.FirstName)
            .Select(person => person.FirstName);

        Console.WriteLine("Prénoms des personnes majeures :");
        foreach (var name in adultNames)
        {
            Console.WriteLine(name);
        }
    }
}
```

---

## 2. ADO.NET : La Connexion au Monde des Données

### Le problème : comment parler à une base de données SQL Server, Oracle, ou PostgreSQL ?

Chaque système de base de données a son propre protocole de communication. Notre application C# ne peut pas les
connaître tous. Elle a besoin d'un traducteur et d'un ensemble d'outils standard pour communiquer.

### La solution : une architecture à plusieurs couches

**ADO.NET** est la brique fondamentale de .NET pour l'accès aux données. Son architecture est simple et brillante :

1. **Votre Code** : Vous utilisez des objets standard et génériques (`DbConnection`, `DbCommand`...).
2. **Le Fournisseur de Données (Data Provider)** : C'est le "traducteur". C'est une bibliothèque (un paquet NuGet)
   spécifique à une base de données (`Microsoft.Data.SqlClient` pour SQL Server, `Npgsql` pour PostgreSQL...). Il
   fournit les implémentations concrètes des objets `DbConnection`, `DbCommand`, etc.

Cette architecture rend votre code plus portable. Pour changer de base de données, il suffit souvent de changer le
fournisseur et la chaîne de connexion.

Les 4 objets clés du mode connecté sont :

* `DbConnection` : Représente la connexion physique à la base de données. C'est une ressource précieuse qui doit être
  ouverte le plus tard possible et fermée le plus tôt possible.
* `DbCommand` : Contient la requête SQL à exécuter et ses paramètres.
* `DbDataReader` : Permet de lire les résultats d'une requête `SELECT`, ligne par ligne, de manière très efficace. Il ne
  charge pas tout en mémoire.
* `DbParameter` : Représente un paramètre pour une requête, essentiel pour la sécurité.

```plantuml
@startuml
!theme plain
skinparam rectangle {
    BackgroundColor White
    BorderColor #333
}
skinparam component {
    BackgroundColor<<App>> #D6EAF8
    BackgroundColor<<Provider>> #D5F5E3
    BorderColor #333
}
skinparam database {
    BackgroundColor #FEF9E7
    BorderColor #333
}

component "Votre Application C#" as App <<App>> {
    [DbConnection]
    [DbCommand]
    [DbDataReader]
}

component "Fournisseur de Données\n(ex: Microsoft.Data.SqlClient)" as Provider <<Provider>> {
    [SqlConnection]
    [SqlCommand]
    [SqlDataReader]
}

database "Base de Données\n(SQL Server)" as DB

App --> Provider : Utilise
Provider <--> DB : Communique

@enduml
```

---

## 3. ADO.NET en Pratique : Lire des Données

### Le piège mortel : l'Injection SQL

Une des plus grandes failles de sécurité des applications web vient de la mauvaise construction des requêtes SQL.

**NE FAITES JAMAIS CECI :**

```c#
// FAILLE DE SÉCURITÉ MAJEURE !
string userInput = "1; DROP TABLE Users; --";
string query = "SELECT * FROM Products WHERE ProductId = " + userInput;
// La requête devient:
// SELECT * FROM Products WHERE ProductId = 1; DROP TABLE Users; --
```

En concaténant directement l'entrée de l'utilisateur, vous l'autorisez à exécuter n'importe quelle commande ! C'est une
**injection SQL**.

### La solution : les requêtes paramétrées

La seule bonne façon de faire est d'utiliser des **paramètres**. Vous mettez un "placeholder" (`@paramName`) dans votre
requête, et vous fournissez la valeur séparément. Le fournisseur de données s'assure que la valeur est traitée comme une
simple donnée, et non comme du code SQL.

```c#
using System;
using System.Collections.Generic;
using Npgsql; // On utilise Npgsql pour PostgreSQL

class AdoNetReader
{
    static void Main(string[] args)
    {
        // On récupère la chaîne de connexion depuis l'environnement ou une valeur par défaut
        string connectionString = Environment.GetEnvironmentVariable("CONNECTION_STRING") 
            ?? "Host=localhost;Database=MaBD;Username=postgres;Password=password";
        
        var products = new List<string>();
        int categoryIdToSearch = 2;

        try
        {
            // NpgsqlConnection au lieu de SqlConnection (pour SQL Server)
            using (var connection = new NpgsqlConnection(connectionString))
            {
                connection.Open();
                string sql = "SELECT Name FROM Products WHERE CategoryId = @categoryId";
                
                using (var command = new NpgsqlCommand(sql, connection))
                {
                    command.Parameters.AddWithValue("@categoryId", categoryIdToSearch);

                    using (var reader = command.ExecuteReader())
                    {
                        while (reader.Read())
                        {
                            products.Add(reader.GetString(0));
                        }
                    }
                }
            }

            Console.WriteLine($"Produits trouvés ({products.Count}) :");
            foreach (var product in products) Console.WriteLine($"- {product}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Erreur : {ex.Message}");
        }
    }
}
```

#### Le fichier docker compose
```yaml
services:
  # Service de la base de données
  db:
    image: postgres:15
    container_name: postgres_db
    restart: always
    environment:
      POSTGRES_DB: MaBD
      POSTGRES_USER: postgress
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql # Pour créer les tables au démarrage

```

### Le fichier init.sql

```sql
CREATE TABLE Products (
    Id SERIAL PRIMARY KEY,
    Name VARCHAR(100),
    CategoryId INTEGER
);

INSERT INTO Products (Name, CategoryId) VALUES 
('Ordinateur', 2),
('Clavier', 2),
('Souris', 1);
```

### Exercice 2 : Chercher un produit par son nom

Écrivez un programme qui demande à l'utilisateur un nom de produit (ou une partie du nom) et qui affiche toutes les
informations des produits correspondants.
Votre requête SQL ressemblera à `SELECT ProductId, Name, Price FROM Products WHERE Name LIKE @searchPattern`.
Le `searchPattern` doit être construit à partir de l'entrée utilisateur, par exemple `"%entrée%"`.

### Correction exercice 2 {collapsible='true'}

```c#
using System;
using Microsoft.Data.SqlClient;

class AdoNetSearch
{
    static void Main(string[] args)
    {
        string connectionString = "Server=localhost;Database=MaBD;Trusted_Connection=True;TrustServerCertificate=True;";

        Console.Write("Entrez une partie du nom du produit à rechercher : ");
        string userInput = Console.ReadLine() ?? "";

        // On construit le pattern pour la clause LIKE.
        string searchPattern = $"%{userInput}%";

        try
        {
            using (var connection = new SqlConnection(connectionString))
            {
                connection.Open();
                
                string sql = "SELECT ProductId, Name, Price FROM Products WHERE Name LIKE @pattern";
                using (var command = new SqlCommand(sql, connection))
                {
                    command.Parameters.AddWithValue("@pattern", searchPattern);

                    using (var reader = command.ExecuteReader())
                    {
                        Console.WriteLine("\n--- Résultats ---");
                        while (reader.Read())
                        {
                            int id = reader.GetInt32(reader.GetOrdinal("ProductId"));
                            string name = reader.GetString(reader.GetOrdinal("Name"));
                            decimal price = reader.GetDecimal(reader.GetOrdinal("Price"));

                            Console.WriteLine($"ID: {id}, Nom: {name}, Prix: {price:C}");
                        }
                    }
                }
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Une erreur est survenue : {ex.Message}");
        }
    }
}
```

---

## Travaux Pratiques : Mini-explorateur de base de données

Nous allons combiner LINQ et ADO.NET pour créer une application qui charge des données d'une table `Employees` et permet
de les filtrer en mémoire.

### Étape 1 : Le modèle et la couche d'accès aux données

1. Créez une classe `Employee` avec les propriétés `Id` (int), `FirstName` (string), `LastName` (string), `JobTitle` (
   string).
2. Créez une classe `EmployeeRepository`. Elle aura une méthode `GetAllEmployees()` qui :
    * Se connecte à la base de données.
    * Exécute un `SELECT * FROM Employees`.
    * Lit les résultats avec un `SqlDataReader`.
    * Pour chaque ligne lue, crée une nouvelle instance de `Employee`, la remplit avec les données, et l'ajoute à une
      `List<Employee>`.
    * Retourne la liste complète des employés.

### Étape 2 : L'application console

Dans votre méthode `Main` :

1. Créez une instance de `EmployeeRepository`.
2. Appelez `GetAllEmployees()` pour récupérer tous les employés en mémoire.
3. Si la récupération échoue, affichez une erreur. Sinon, continuez.

### Étape 3 : Interrogation avec LINQ

Une fois que vous avez la liste d'employés, utilisez LINQ pour répondre aux questions suivantes et afficher les
résultats :

1. Quels sont les noms de famille de tous les "Développeur" ?
2. Qui est le premier employé dans la liste dont le prénom est "Jean" ? (Gérez le cas où il n'y en a pas).
3. Affichez la liste complète des employés, triée par nom de famille, puis par prénom.

### Correction du TP {collapsible='true'}

```c#
using System;
using System.Collections.Generic;
using System.Linq;
using Microsoft.Data.SqlClient;

// --- Étape 1 : Modèle et Repository ---
public class Employee
{
    public int Id { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string JobTitle { get; set; }
}

public class EmployeeRepository
{
    private readonly string _connectionString;

    public EmployeeRepository(string connectionString)
    {
        _connectionString = connectionString;
    }

    public List<Employee> GetAllEmployees()
    {
        var employees = new List<Employee>();
        using (var connection = new SqlConnection(_connectionString))
        {
            connection.Open();
            string sql = "SELECT Id, FirstName, LastName, JobTitle FROM Employees";
            using (var command = new SqlCommand(sql, connection))
            using (var reader = command.ExecuteReader())
            {
                while (reader.Read())
                {
                    var employee = new Employee
                    {
                        Id = (int)reader["Id"],
                        FirstName = (string)reader["FirstName"],
                        LastName = (string)reader["LastName"],
                        JobTitle = (string)reader["JobTitle"]
                    };
                    employees.Add(employee);
                }
            }
        }
        return employees;
    }
}

class Program
{
    static void Main(string[] args)
    {
        string cs = "Server=localhost;Database=MaBD;Trusted_Connection=True;TrustServerCertificate=True;";
        var repository = new EmployeeRepository(cs);

        try
        {
            // --- Étape 2 : Récupération des données ---
            List<Employee> allEmployees = repository.GetAllEmployees();
            Console.WriteLine($"{allEmployees.Count} employés chargés.\n");

            // --- Étape 3 : Interrogation LINQ ---
            // 1. Noms des développeurs
            var devLastNames = allEmployees
                .Where(e => e.JobTitle == "Développeur")
                .Select(e => e.LastName);
            Console.WriteLine("Noms des développeurs :");
            foreach (var name in devLastNames) Console.WriteLine($"- {name}");

            // 2. Trouver le premier Jean
            var firstJean = allEmployees
                .FirstOrDefault(e => e.FirstName == "Jean");
            if (firstJean != null)
                Console.WriteLine($"\nPremier 'Jean' trouvé: {firstJean.FirstName} {firstJean.LastName}");
            else
                Console.WriteLine("\nAucun 'Jean' dans la liste.");

            // 3. Liste complète triée
            var sortedEmployees = allEmployees
                .OrderBy(e => e.LastName)
                .ThenBy(e => e.FirstName);
            Console.WriteLine("\nListe des employés triée :");
            foreach (var emp in sortedEmployees)
                Console.WriteLine($" - {emp.LastName}, {emp.FirstName} ({emp.JobTitle})");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Erreur : {ex.Message}");
        }
    }
}
```

---

## Auto-évaluation

1. **QCM : Quel `using` est essentiel pour utiliser les méthodes d'extension LINQ comme `.Where()` ou `.Select()` ?**
   - a) `using System;`
   - b) `using System.Collections.Generic;`
   - c) `using System.Linq;`
   - d) `using Microsoft.Data.SqlClient;`

2. **Question ouverte :** Qu'est-ce qu'une injection SQL et quelle est la technique fondamentale pour s'en prémunir en
   ADO.NET ?

3. **QCM : Quel objet ADO.NET est utilisé pour lire le résultat d'une requête `SELECT` de manière efficace ?**
   - a) `DbConnection`
   - b) `DataSet`
   - c) `DbCommand`
   - d) `DbDataReader`

4. **Question ouverte :** Expliquez la différence entre `FirstOrDefault()` et `First()` en LINQ. Quand utiliseriez-vous
   l'un plutôt que l'autre ?

5. **QCM : Dans un `DbDataReader`, si vous lisez une ligne avec `reader.Read()`, comment accédez-vous à la valeur de la
   première colonne ?**
   - a) `reader[0]`
   - b) `reader.GetValue(0)`
   - c) `reader.GetString(0)` (si c'est un string)
   - d) Toutes ces réponses sont correctes.

---

## Conclusion de la première partie

Vous avez fait un bond de géant ! Vous êtes passé de la manipulation de données en circuit fermé à l'interaction avec
des systèmes de données persistants, une compétence absolument fondamentale pour tout développeur d'applications.

Vous savez désormais :

* **Exprimer** des requêtes complexes sur des données en mémoire de manière concise et lisible avec **LINQ**.
* **Comprendre** l'architecture d'**ADO.NET** pour communiquer avec des bases de données.
* **Écrire** du code **sécurisé** et **efficace** pour lire des données, en évitant les pièges comme les injections SQL.

Dans la partie "Pour aller plus loin", nous verrons comment effectuer les autres opérations (Créer, Mettre à jour,
Supprimer) et nous introduirons le concept d'ORM avec Entity Framework Core, la manière moderne et bien plus productive
de travailler avec les bases de données en .NET.

## Suggestions de projets pour pratiquer

1. **Afficheur de logs de base de données (Niveau : Débutant)**
    * **Description** : Créez une application console qui lit une table `Logs` (avec des colonnes `Id`, `Timestamp`,
      `Level`, `Message`) et permet à l'utilisateur de filtrer les logs par niveau (ex: "ERROR", "INFO") en utilisant
      LINQ une fois les données chargées.
    * **Piste technique** : Une seule classe `Repository` qui charge tous les logs. Le `Main` contient la logique LINQ
      pour filtrer la liste retournée.

2. **Mini-annuaire d'entreprise (Niveau : Intermédiaire)**
    * **Description** : Une application qui se connecte à une base de données d'employés et permet de faire des
      recherches par nom, par service, etc.
    * **Piste technique** : Au lieu de tout charger en mémoire, la méthode du `Repository` doit prendre des paramètres (
      ex: `GetEmployeesByName(string name)`) et construire la requête ADO.NET avec les bons paramètres SQL pour ne
      charger que les résultats pertinents.