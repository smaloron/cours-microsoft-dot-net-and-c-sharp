# Module 8 : Persistance et Échange de Données

## Partie 1 : L’essentiel – Maîtriser le Système de Fichiers et le format JSON

### Objectifs pédagogiques
*   Naviguer et manipuler des fichiers et répertoires avec `System.IO`.
*   Comprendre le concept de sérialisation et désérialisation.
*   Utiliser `System.Text.Json` pour sauvegarder et charger des objets complexes.
*   Gérer les chemins de fichiers de manière multiplateforme.

---

### Pourquoi est-ce utile ?

Imaginez que vous écrivez un roman magnifique sur votre ordinateur. Vous tapez des milliers de mots, mais vous n'enregistrez jamais. Si une coupure de courant survient, tout votre travail disparaît car il n'existait que dans la mémoire vive (RAM) de l'ordinateur.

En tant que développeur, vous aurez presque toujours besoin que vos données "survivent" à la fermeture de l'application. Que ce soit pour sauvegarder un score de jeu, une liste de clients ou la configuration d'un logiciel, savoir transformer un objet vivant en mémoire en un fichier stocké sur le disque est une compétence fondamentale.

---

### 1. Naviguer dans le disque : System.IO

#### L'analogie du classeur de bureau
Travailler avec `System.IO`, c'est comme être un employé de bureau devant un immense meuble de classement. `Directory` est l'outil qui vous permet de créer des tiroirs (dossiers), et `File` est l'outil qui vous permet de créer, lire ou supprimer les chemises cartonnées (fichiers) à l'intérieur.

#### Le problème
Comment créer un dossier de sauvegarde et y placer un fichier texte sans risquer de faire planter l'application si le dossier existe déjà ?

#### La solution
L'espace de noms `System.IO` fournit des classes statiques puissantes. Une bonne pratique est de toujours vérifier l'existence d'un chemin avant d'agir.

#### Exemple concret

```c#
using System.IO;

public class LogManager
{
    public void WriteLog(string message)
    {
        string folder = "Logs";
        string fileName = "log.txt";
        // Combine gère les séparateurs / ou \ selon l'OS
        string path = Path.Combine(folder, fileName);

        // Vérifier et créer le dossier
        if (!Directory.Exists(folder))
        {
            Directory.CreateDirectory(folder);
        }

        // Ajouter le texte (crée le fichier s'il n'existe pas)
        File.AppendAllText(path, $"{DateTime.Now}: {message}\n");
    }
}
```

#### Exercice 1 : Créateur de dossier sécurisé
Écrivez une méthode `SetupProject(string projectName)` qui crée un dossier au nom du projet, et à l'intérieur, trois sous-dossiers : "Data", "Export", et "Temp".

#### Correction exercice 1 {collapsible='true'}
```c#
using System.IO;

public class ProjectInitializer
{
    public void SetupProject(string projectName)
    {
        string[] subFolders = { "Data", "Export", "Temp" };

        foreach (string sub in subFolders)
        {
            string fullPath = Path.Combine(projectName, sub);
            
            if (!Directory.Exists(fullPath))
            {
                Directory.CreateDirectory(fullPath);
                Console.WriteLine($"Créé : {fullPath}");
            }
        }
    }
}
```

---

### 2. Le format JSON : Emballer vos objets

#### L'analogie des meubles en kit
Imaginez que vous voulez envoyer une armoire à un ami. Vous ne pouvez pas l'envoyer montée. Vous la démontez, vous mettez toutes les pièces et la notice dans un carton plat : c'est la **Sérialisation**. Votre ami reçoit le carton et remonte l'armoire : c'est la **Désérialisation**. Le format JSON est ce carton plat : léger, standardisé et facile à transporter.

#### La notion
Le JSON (JavaScript Object Notation) est le format d'échange de données le plus utilisé au monde. En .NET, nous utilisons `System.Text.Json` pour transformer nos objets C# en texte JSON et inversement.

#### Exemple concret {id="exemple-concret_1"}

```c#
using System.Text.Json;

public class Player
{
    public string Name { get; set; }
    public int Level { get; set; }
    public List<string> Inventory { get; set; }
}

// ... Dans le code principal
var player = new Player 
{ 
    Name = "Aragorn", 
    Level = 10, 
    Inventory = new List<string> { "Sword", "Cloak" } 
};

// Sérialisation (Objet -> Texte)
string jsonString = JsonSerializer.Serialize(player);
File.WriteAllText("player.json", jsonString);

// Désérialisation (Texte -> Objet)
string savedJson = File.ReadAllText("player.json");
Player restoredPlayer = JsonSerializer.Deserialize<Player>(savedJson);
```

#### Diagramme de structure de données

```plantuml
@startuml
class Player {
  +String Name
  +int Level
  +List<String> Inventory
}

note bottom of Player
  Format JSON généré :
  {
    "Name": "Aragorn",
    "Level": 10,
    "Inventory": ["Sword", "Cloak"]
  }
end note
@enduml
```

---

### Exercice 2 : Sauvegarde de catalogue
Vous avez une classe `Product` (Name, Price). Écrivez une méthode qui reçoit une liste de produits et la sauvegarde dans un fichier "catalog.json".

#### Correction exercice 2 {collapsible='true'}
```c#
using System.Text.Json;
using System.IO;

public class Product
{
    public string Name { get; set; }
    public decimal Price { get; set; }
}

public class CatalogService
{
    public void SaveCatalog(List<Product> products)
    {
        var options = new JsonSerializerOptions { WriteIndented = true };
        string json = JsonSerializer.Serialize(products, options);
        File.WriteAllText("catalog.json", json);
    }
}
```

---

### TP : Le Gestionnaire de Profils Utilisateurs

#### Énoncé
Vous allez créer un petit système de persistance pour les profils d'une application.

**Étapes :**
1.  Créez une classe `UserProfile` avec `Username`, `Email` et `LastLogin` (DateTime).
2.  Créez une classe `ProfileStore` qui possède une méthode `SaveProfile(UserProfile profile)`. Cette méthode doit enregistrer le profil dans un dossier nommé "Profiles", en utilisant le nom d'utilisateur comme nom de fichier (ex: `Profiles/alice.json`).
3.  Ajoutez une méthode `LoadProfile(string username)` qui lit le fichier correspondant et retourne l'objet `UserProfile`.
4.  Gérez les erreurs : si le fichier n'existe pas, la méthode `LoadProfile` doit retourner `null`.

#### Correction du TP {collapsible='true'}

```c#
using System;
using System.IO;
using System.Text.Json;

public class UserProfile
{
    public string Username { get; set; }
    public string Email { get; set; }
    public DateTime LastLogin { get; set; }
}

public class ProfileStore
{
    private const string FolderName = "Profiles";

    public ProfileStore()
    {
        if (!Directory.Exists(FolderName))
        {
            Directory.CreateDirectory(FolderName);
        }
    }

    public void SaveProfile(UserProfile profile)
    {
        if (profile == null) return;

        string fileName = $"{profile.Username.ToLower()}.json";
        string path = Path.Combine(FolderName, fileName);
        
        string json = JsonSerializer.Serialize(profile);
        File.WriteAllText(path, json);
    }

    public UserProfile LoadProfile(string username)
    {
        string path = Path.Combine(FolderName, $"{username.ToLower()}.json");

        if (!File.Exists(path))
        {
            return null;
        }

        string json = File.ReadAllText(path);
        return JsonSerializer.Deserialize<UserProfile>(json);
    }
}
```

---

### Auto-évaluation

**Questions ouvertes :**
1. Pourquoi est-il préférable d'utiliser `Path.Combine` plutôt que de concaténer des chaînes de caractères pour les chemins ?
2. Quelle est la différence entre la sérialisation et la désérialisation ?

**QCM :**
1. Quel espace de noms contient les classes pour manipuler les fichiers ?
    - a) `System.Files`
    - b) `System.IO`
    - c) `System.Storage`
2. Quelle méthode de `File` permet de lire tout le contenu d'un fichier texte d'un coup ?
    - a) `File.ReadAllText()`
    - b) `File.OpenAndRead()`
    - c) `File.GetContent()`
3. Quel format est privilégié pour l'échange de données léger et lisible par l'homme ?
    - a) Binary
    - b) JSON
    - c) XML

---

### Conclusion
La persistance n'est plus un secret pour vous ! Vous savez désormais comment interagir avec le disque dur et transformer des objets complexes en texte structuré grâce au JSON. C'est la première étape pour créer des applications qui gardent la mémoire du travail des utilisateurs.

**Pistes pour aller plus loin :**
*   Explorez `JsonSerializerOptions` pour personnaliser le formatage (ex: ignorer les valeurs nulles).
*   Apprenez à gérer les exceptions (`IOException`, `UnauthorizedAccessException`) lors de l'accès aux fichiers.

---

### Suggestions de projets

*   **Carnet de contacts (Débutant) :** Une application console qui permet d'ajouter des contacts et de les sauvegarder dans un fichier JSON unique.
    *   *Piste technique :* Charger la `List<Contact>` au démarrage, la sauvegarder à chaque ajout.
*   **Journal de bord quotidien (Intermédiaire) :** Un programme qui crée un fichier texte par jour (format YYYY-MM-DD.txt) dans lequel l'utilisateur peut écrire ses notes.
    *   *Piste technique :* Utilisation de `DateTime.Now.ToString("yyyy-MM-dd")`.