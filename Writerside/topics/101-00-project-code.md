# Correction du projet : Gestionnaire de Contacts en Console avec SQLite

**Objectif :** Créer une application en ligne de commande (CLI) pour gérer une liste de contacts personnels. L'application permettra d'ajouter, de lister, de rechercher et de supprimer des contacts. Les données seront stockées de manière persistante dans une base de données SQLite.

**Durée estimée :** 3 à 4 heures.

**Compétences mises en pratique :**
*   Structure de projet (bibliothèque de classes + application console).
*   Programmation Orientée Objet (création d'une classe `Contact`).
*   ADO.NET (connexion, commandes paramétrées, lecture de données).
*   Gestion des dépendances avec NuGet (pour le fournisseur de données SQLite).
*   Gestion des exceptions.

---

### **Étape 0 : Prérequis (15 minutes)**

1.  **Installer le fournisseur de données SQLite :**
    *   Créez une nouvelle solution avec un projet d'application console nommé `ContactManager.ConsoleApp`.
    *   Via le gestionnaire de paquets NuGet, installez le paquet `Microsoft.Data.Sqlite` dans votre projet. C'est le fournisseur ADO.NET pour SQLite.

2.  **Préparer la base de données :**
    *   Pour interagir facilement avec la base de données SQLite, téléchargez un outil comme **DB Browser for SQLite**. C'est un outil gratuit et léger.
    *   Créez un nouveau fichier de base de données vide nommé `contacts.db` à la racine de votre projet.
    *   Ouvrez ce fichier avec DB Browser for SQLite et exécutez le script SQL suivant pour créer la table :

    ```sql
    CREATE TABLE "Contacts" (
        "Id"    INTEGER NOT NULL,
        "Name"  TEXT NOT NULL,
        "Email" TEXT,
        "PhoneNumber"   TEXT,
        PRIMARY KEY("Id" AUTOINCREMENT)
    );
    ```
    *   Ajoutez manuellement un ou deux contacts pour avoir des données de test.

---

### **Étape 1 : Le Modèle de Données (15 minutes)**

Dans votre projet `ContactManager.ConsoleApp`, créez une nouvelle classe `Contact.cs`.

```c#
// ContactManager.ConsoleApp/Contact.cs
public class Contact
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string? Email { get; set; }
    public string? PhoneNumber { get; set; }
}
```
*Cette classe simple représente la structure de notre table `Contacts` sous forme d'objet C#.*

---

### **Étape 2 : La Couche d'Accès aux Données (1h30)**

C'est le cœur du projet. Créez une nouvelle classe `ContactRepository.cs`. C'est elle qui contiendra tout le code ADO.NET.

1.  **La Chaîne de Connexion :**
    *   Au début de la classe, définissez la chaîne de connexion. Pour SQLite, c'est très simple.

    ```c#
    // ContactManager.ConsoleApp/ContactRepository.cs
    using Microsoft.Data.Sqlite;
    
    public class ContactRepository
    {
        private readonly string _connectionString = "Data Source=contacts.db";
    
        // ... méthodes à venir ...
    }
    ```

2.  **Lister tous les contacts (`GetAll`) :**
    *   Créez une méthode `public List<Contact> GetAllContacts()` qui lit tous les contacts de la table et les retourne sous forme de `List<Contact>`.

    ```c#
    public List<Contact> GetAllContacts()
    {
        var contacts = new List<Contact>();
        using (var connection = new SqliteConnection(_connectionString))
        {
            connection.Open();
            var command = connection.CreateCommand();
            command.CommandText = "SELECT Id, Name, Email, PhoneNumber FROM Contacts";

            using (var reader = command.ExecuteReader())
            {
                while (reader.Read())
                {
                    contacts.Add(new Contact
                    {
                        Id = reader.GetInt32(0),
                        Name = reader.GetString(1),
                        Email = reader.IsDBNull(2) ? null : reader.GetString(2),
                        PhoneNumber = reader.IsDBNull(3) ? null : reader.GetString(3)
                    });
                }
            }
        }
        return contacts;
    }
    ```

3.  **Ajouter un contact (`Add`) :**
    *   Créez une méthode `public void AddContact(Contact contact)` qui insère un nouveau contact dans la base de données. Utilisez des **paramètres** !

    ```c#
    public void AddContact(Contact contact)
    {
        using (var connection = new SqliteConnection(_connectionString))
        {
            connection.Open();
            var command = connection.CreateCommand();
            command.CommandText = 
                "INSERT INTO Contacts (Name, Email, PhoneNumber) " +
                "VALUES ($name, $email, $phone)";
            
            command.Parameters.AddWithValue("$name", contact.Name);
            command.Parameters.AddWithValue("$email", contact.Email ?? (object)DBNull.Value);
            command.Parameters.AddWithValue("$phone", contact.PhoneNumber ?? (object)DBNull.Value);

            command.ExecuteNonQuery();
        }
    }
    ```
    *Note : La syntaxe des paramètres pour SQLite est `$param` ou `@param`. `?? (object)DBNull.Value` est une astuce pour gérer correctement les valeurs `null`.*

4.  **Supprimer un contact (`Delete`) :**
    *   Créez une méthode `public void DeleteContact(int id)` qui supprime un contact par son ID.

    ```c#
    public void DeleteContact(int id)
    {
        using (var connection = new SqliteConnection(_connectionString))
        {
            connection.Open();
            var command = connection.CreateCommand();
            command.CommandText = "DELETE FROM Contacts WHERE Id = $id";
            command.Parameters.AddWithValue("$id", id);
            command.ExecuteNonQuery();
        }
    }
    ```

---

### **Étape 3 : L'Interface Utilisateur en Console (1h30)**

Maintenant, assemblons le tout dans votre fichier `Program.cs`. Le but est de créer un menu interactif.

1.  **Structure du menu principal :**
    *   Utilisez une boucle `while` pour afficher un menu en continu et attendre la saisie de l'utilisateur.

    ```c#
    // Program.cs
    var repository = new ContactRepository();
    
    while (true)
    {
        Console.WriteLine("\n--- Gestionnaire de Contacts ---");
        Console.WriteLine("1. Lister tous les contacts");
        Console.WriteLine("2. Ajouter un contact");
        Console.WriteLine("3. Supprimer un contact");
        Console.WriteLine("4. Quitter");
        Console.Write("Votre choix : ");
        
        var choice = Console.ReadLine();
        
        switch (choice)
        {
            case "1":
                ListAllContacts(repository);
                break;
            case "2":
                AddContact(repository);
                break;
            case "3":
                DeleteContact(repository);
                break;
            case "4":
                return; // Quitte l'application
            default:
                Console.WriteLine("Choix invalide.");
                break;
        }
    }
    ```

2.  **Implémenter les méthodes du menu :**
    *   Créez des méthodes statiques pour chaque action afin de garder le `Main` propre.

    ```c#
    static void ListAllContacts(ContactRepository repo)
    {
        Console.WriteLine("\n--- Liste des contacts ---");
        var contacts = repo.GetAllContacts();
        if (contacts.Count == 0)
        {
            Console.WriteLine("Aucun contact trouvé.");
            return;
        }
        foreach (var c in contacts)
        {
            Console.WriteLine(
                $"ID: {c.Id} | Nom: {c.Name} | Email: {c.Email ?? "N/A"} | Tél: {c.PhoneNumber ?? "N/A"}"
            );
        }
    }
    
    static void AddContact(ContactRepository repo)
    {
        Console.WriteLine("\n--- Ajouter un nouveau contact ---");
        Console.Write("Nom : ");
        string name = Console.ReadLine() ?? "";
        Console.Write("Email : ");
        string email = Console.ReadLine() ?? "";
        Console.Write("Téléphone : ");
        string phone = Console.ReadLine() ?? "";

        if (string.IsNullOrWhiteSpace(name))
        {
            Console.WriteLine("Le nom ne peut pas être vide.");
            return;
        }
        
        var newContact = new Contact
        {
            Name = name,
            Email = string.IsNullOrWhiteSpace(email) ? null : email,
            PhoneNumber = string.IsNullOrWhiteSpace(phone) ? null : phone
        };
        
        repo.AddContact(newContact);
        Console.WriteLine("Contact ajouté avec succès !");
    }

    static void DeleteContact(ContactRepository repo)
    {
        Console.WriteLine("\n--- Supprimer un contact ---");
        Console.Write("Entrez l'ID du contact à supprimer : ");
        if (int.TryParse(Console.ReadLine(), out int id))
        {
            repo.DeleteContact(id);
            Console.WriteLine("Contact supprimé (s'il existait).");
        }
        else
        {
            Console.WriteLine("ID invalide.");
        }
    }
    ```

---

### **Étape 4 (Bonus) : Améliorations (30 minutes)**

Si vous avez le temps, ajoutez une ou plusieurs de ces fonctionnalités :

*   **Recherche de contact :**
    *   Ajoutez une option "5. Rechercher un contact" au menu.
    *   Créez une méthode `SearchContacts(string searchTerm)` dans le `ContactRepository` qui utilise une requête `LIKE` pour chercher dans le nom.
    *   `command.CommandText = "SELECT ... WHERE Name LIKE $term";`
    *   `command.Parameters.AddWithValue("$term", $"%{searchTerm}%");`

*   **Mise à jour de contact :**
    *   Ajoutez une option pour modifier un contact existant.
    *   Créez une méthode `UpdateContact(Contact contact)` dans le repository.

*   **Meilleure structure :**
    *   Déplacez les classes `Contact` et `ContactRepository` dans un projet de **bibliothèque de classes** séparé et référencez-le depuis le projet console.
