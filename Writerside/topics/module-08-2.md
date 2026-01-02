# Module 8 : Persistance et Échange de Données

## Partie 2 : Pour aller plus loin – Flux de données (Streams) et Formats Complexes

### Objectifs pédagogiques
*   Comprendre et manipuler les flux de données (`Streams`) pour gérer de gros volumes.
*   Utiliser `StreamReader` et `StreamWriter` pour un accès efficace aux fichiers.
*   Maîtriser les encodages de caractères (UTF-8).
*   Lire et écrire des données au format CSV de manière performante.

---

### Pourquoi est-ce utile ?

Imaginez que vous deviez vider une piscine olympique. Vous avez deux options : essayer de soulever toute l'eau d'un coup (ce qui est impossible) ou utiliser une pompe et un tuyau pour faire circuler l'eau petit à petit.

En programmation, c'est exactement le même principe. Si vous essayez de lire un fichier de 10 Go d'un coup avec `File.ReadAllText`, votre ordinateur va saturer sa mémoire vive (RAM) et planter. Les **Streams** (flux) sont vos tuyaux : ils permettent de traiter les données morceau par morceau, rendant votre application capable de traiter des fichiers de n'importe quelle taille sans jamais ralentir.

---

### 1. Les Streams : Le robinet à données

#### L'analogie du tapis roulant
Dans une usine de mise en bouteille, on ne pose pas 10 000 bouteilles d'un coup sur une table. On utilise un tapis roulant (le Stream) qui apporte les bouteilles une par une devant l'ouvrier. L'ouvrier traite la bouteille actuelle, puis passe à la suivante.

#### Le problème
Comment lire un fichier très lourd (comme un journal de logs de serveur) sans consommer toute la mémoire de la machine ?

#### La solution
Utiliser `StreamReader`. Au lieu de charger tout le texte, il ouvre une connexion vers le fichier et vous permet de lire une ligne à la fois.

#### Exemple concret

```c#
using System.IO;

public class LargeFileReader
{
    public void ReadHeavyFile(string filePath)
    {
        // 'using' garantit que le tuyau est fermé après usage
        using var reader = new StreamReader(filePath);
        
        string line;
        // On lit ligne par ligne jusqu'à la fin du flux
        while ((line = reader.ReadLine()) != null)
        {
            // On ne traite qu'une ligne à la fois en mémoire
            if (line.Contains("ERROR"))
            {
                Console.WriteLine($"Erreur trouvée : {line}");
            }
        }
    }
}
```

#### Diagramme de fonctionnement du Stream

```plantuml
@startuml
participant "Mémoire RAM" as RAM
database "Disque Dur (Fichier 4Go)" as Disk

note over RAM : Capacité limitée
RAM -> Disk : Ouvre un flux (Stream)
loop Jusqu'à la fin du fichier
    Disk -> RAM : Envoie un petit bloc (ex: 4Ko)
    RAM -> RAM : Traite le bloc
    RAM -> RAM : Libère le bloc
end
Disk -> RAM : Ferme le flux
@enduml
```

---

### 2. Le format CSV et les Encodages

#### L'analogie de la liste de courses
Un fichier CSV (Comma-Separated Values) est comme une liste de courses simplifiée : "Article, Quantité, Prix". C'est un format universel, lisible par Excel et par n'importe quel langage de programmation. L'encodage (souvent UTF-8), c'est l'alphabet utilisé : si vous n'utilisez pas le même, les accents (é, à, ç) deviendront des symboles bizarres.

#### La notion
Travailler avec du CSV demande de la rigueur sur le découpage des chaînes (souvent avec `.Split(',')`) et sur l'écriture propre des lignes avec `StreamWriter`.

#### Exercice 1 : Exportateur CSV simple
Créez une méthode `ExportToCsv(string path, List<string> data)` qui écrit chaque élément de la liste sur une nouvelle ligne dans un fichier, en utilisant `StreamWriter` et l'encodage UTF-8.

#### Correction exercice 1 {collapsible='true'}
```c#
using System.IO;
using System.Text;

public class DataExporter
{
    public void ExportToCsv(string path, List<string> data)
    {
        // On spécifie l'encodage UTF8 pour les accents
        using var writer = new StreamWriter(path, false, Encoding.UTF8);
        
        foreach (var item in data)
        {
            // On écrit la donnée suivie d'un saut de ligne
            writer.WriteLine(item);
        }
    }
}
```

---

### TP : Analyseur de Logs Haute Performance

#### Énoncé
Vous devez créer un outil capable de traiter un fichier de logs "access.log". Chaque ligne du fichier est au format suivant : `DATE | NIVEAU | MESSAGE`.
Exemple : `2023-10-27 | INFO | Connexion réussie`.

**Étapes :**
1.  Créez une classe `LogEntry` avec les propriétés `Date`, `Level` et `Message`.
2.  Créez une méthode `FilterErrors(string inputPath, string outputPath)`.
3.  Cette méthode doit lire le fichier source avec un `StreamReader`.
4.  Si le niveau est "ERROR", elle doit écrire cette ligne dans le fichier de sortie avec un `StreamWriter`.
5.  Le programme doit afficher à la fin le nombre total de lignes traitées.

#### Correction du TP {collapsible='true'}

```c#
using System;
using System.IO;

public class LogAnalyzer
{
    public void FilterErrors(string inputPath, string outputPath)
    {
        if (!File.Exists(inputPath)) return;

        int totalLines = 0;
        int errorCount = 0;

        using (var reader = new StreamReader(inputPath))
        using (var writer = new StreamWriter(outputPath))
        {
            string line;
            while ((line = reader.ReadLine()) != null)
            {
                totalLines++;
                
                // Découpage de la ligne par le séparateur '|'
                string[] parts = line.Split('|');
                
                if (parts.Length >= 2)
                {
                    string level = parts[1].Trim();
                    
                    if (level == "ERROR")
                    {
                        writer.WriteLine(line);
                        errorCount++;
                    }
                }
            }
        }

        Console.WriteLine($"Traitement terminé.");
        Console.WriteLine($"Lignes lues : {totalLines}");
        Console.WriteLine($"Erreurs extraites : {errorCount}");
    }
}
```

---

### Auto-évaluation

**Questions ouvertes :**
1. Pourquoi est-il dangereux d'utiliser `File.ReadAllLines` sur un fichier de plusieurs gigaoctets ?
2. À quoi sert l'instruction `using` lors de l'ouverture d'un `StreamReader` ?

**QCM :**
1. Quel format de fichier utilise des virgules ou des points-virgules pour séparer les données ?
    - a) JSON
    - b) XML
    - c) CSV
2. Quel encodage est le standard moderne pour supporter les caractères de toutes les langues ?
    - a) ASCII
    - b) UTF-8
    - c) ISO-8859-1
3. Quelle méthode du `StreamReader` permet de lire une ligne de texte et de déplacer le curseur à la suivante ?
    - a) `Read()`
    - b) `ReadAll()`
    - c) `ReadLine()`

---

### Conclusion
Vous maîtrisez maintenant la gestion avancée des données ! En utilisant les **Streams**, vous avez appris à écrire des programmes robustes, capables de manipuler des fichiers massifs sans saturer la mémoire. Vous savez également naviguer entre les formats CSV et gérer les problématiques d'encodage.

**Pistes pour aller plus loin :**
*   Utilisez la bibliothèque **CsvHelper** pour gérer les fichiers CSV complexes (avec des guillemets ou des sauts de ligne internes).
*   Apprenez à utiliser `BinaryReader` et `BinaryWriter` pour stocker des données dans un format non lisible par l'homme mais extrêmement compact.

---

### Suggestions de projets

*   **Nettoyeur de doublons (Intermédiaire) :** Un programme qui lit un très gros fichier texte et crée un nouveau fichier sans les lignes en double.
    *   *Piste technique :* Utiliser un `HashSet<string>` pour stocker les empreintes des lignes déjà vues.
*   **Convertisseur CSV vers JSON (Avancé) :** Un outil en ligne de commande qui prend un fichier CSV en entrée et génère un fichier JSON structuré en sortie.
    *   *Piste technique :* Lire le CSV avec un flux, transformer chaque ligne en objet, et utiliser `System.Text.Json` pour l'écriture.