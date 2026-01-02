# Module 9 : Performance et Réactivité avec l'Asynchronisme

## Partie 2 : Pour aller plus loin – Parallélisme, Annulation et Avancement

### Objectifs pédagogiques
*   Exécuter plusieurs tâches en parallèle pour gagner en rapidité avec `Task.WhenAll`.
*   Gérer la première tâche terminée parmi plusieurs avec `Task.WhenAny`.
*   Implémenter un mécanisme d'annulation propre avec `CancellationToken`.
*   Notifier l'avancement d'une tâche longue avec `IProgress<T>`.

---

### Pourquoi est-ce utile ?

Imaginez que vous préparez un grand petit-déjeuner pour vos amis. Vous avez besoin de faire griller du pain, de cuire des œufs et de faire couler du café.
Si vous faites tout l'un après l'autre (séquentiel), vos œufs seront froids quand le café sera prêt. Un bon cuisinier lance les trois tâches en même temps et surveille quand tout est fini. C'est le **Parallélisme**.

De plus, si un invité vous appelle pour dire qu'il ne vient plus, vous devez pouvoir arrêter de cuire ses œufs immédiatement pour ne pas gaspiller d'énergie. C'est l'**Annulation**. Enfin, vos amis apprécieront de savoir si le café est à 20% ou 80% de sa préparation. C'est la **Progression**.

---

### 1. Parallélisme : Gagner du temps avec WhenAll

#### L'analogie de l'équipe de serveurs
Au restaurant, pour servir une table de 4 personnes, on n'envoie pas un seul serveur faire 4 aller-retours. On envoie 4 serveurs en même temps. La table est servie bien plus vite !

#### Le problème
Comment lancer plusieurs appels (ex: 3 requêtes API) simultanément au lieu de les attendre les uns après les autres ?

#### La solution
`Task.WhenAll` prend une collection de tâches et crée une seule tâche qui se termine quand toutes les autres sont finies.

#### Exemple concret

```c#
using System.Diagnostics;

public class MultiDownloader
{
    public async Task DownloadAllAsync()
    {
        var timer = Stopwatch.StartNew();
        
        // On crée les promesses, mais on ne les attend pas encore
        Task t1 = Task.Delay(2000); 
        Task t2 = Task.Delay(2000);
        Task t3 = Task.Delay(2000);

        // On attend que toutes les tâches soient finies en parallèle
        await Task.WhenAll(t1, t2, t3);

        timer.Stop();
        // Affichera environ 2 secondes, et non 6 !
        Console.WriteLine($"Temps total : {timer.ElapsedMilliseconds}ms");
    }
}
```

#### Diagramme de flux parallèle

```plantuml
@startuml
partition "Thread Principal" {
  (*) --> "Lancer Tâche A"
  --> "Lancer Tâche B"
  --> "Lancer Tâche C"
  --> "Attendre WhenAll"
}

partition "Tâches en arrière-plan" {
  "Lancer Tâche A" --> "Exécution A"
  "Lancer Tâche B" --> "Exécution B"
  "Lancer Tâche C" --> "Exécution C"
  "Exécution A" --> "Fin A"
  "Exécution B" --> "Fin B"
  "Exécution C" --> "Fin C"
}

"Fin A" --> "WhenAll Terminé"
"Fin B" --> "WhenAll Terminé"
"Fin C" --> "WhenAll Terminé"
"WhenAll Terminé" --> "Continuer le code"
@enduml
```

---

### 2. Annulation : Reprendre le contrôle avec CancellationToken

#### L'analogie du bouton "Arrêt d'urgence"
Sur une machine industrielle, il y a toujours un bouton rouge. Si vous appuyez dessus, la machine s'arrête proprement dès qu'elle le peut. Le `CancellationToken` est ce bouton rouge que vous passez à vos méthodes asynchrones.

#### La notion
1. On crée un `CancellationTokenSource`.
2. On passe son `Token` à la méthode asynchrone.
3. La méthode vérifie régulièrement `token.ThrowIfCancellationRequested()`.

#### Exercice 1 : Recherche annulable
Écrivez une méthode `SearchDataAsync(CancellationToken token)` qui boucle 10 fois avec un délai de 500ms. Si l'utilisateur annule, la boucle s'arrête.

#### Correction exercice 1 {collapsible='true'}
```c#
public async Task SearchDataAsync(CancellationToken token)
{
    for (int i = 0; i < 10; i++)
    {
        // Vérifie si l'annulation a été demandée
        token.ThrowIfCancellationRequested();

        Console.WriteLine($"Recherche en cours... {i}");
        await Task.Delay(500, token); // Le delay accepte aussi le token
    }
}
```

---

### 3. Progression : Donner du feedback avec IProgress

#### L'analogie de la barre de téléchargement
Rien n'est plus frustrant qu'un écran figé sans savoir s'il reste 2 minutes ou 2 heures. L'interface `IProgress<T>` permet à une tâche de "crier" son état d'avancement vers l'interface utilisateur.

#### Exemple concret {id="exemple-concret_1"}

```c#
public async Task CopyFilesAsync(IProgress<int> progress)
{
    for (int i = 1; i <= 100; i++)
    {
        await Task.Delay(50); // Simule une copie
        if (i % 10 == 0) 
        {
            progress?.Report(i); // Notifie le pourcentage
        }
    }
}

// Appel :
var reporter = new Progress<int>(percent => Console.WriteLine($"{percent}%"));
await CopyFilesAsync(reporter);
```

---

### TP : Le Système d'Archivage Intelligent

#### Énoncé
Vous devez créer un service d'archivage qui compresse plusieurs "fichiers" (simulés) en parallèle, tout en permettant à l'utilisateur d'annuler et de voir la progression globale.

**Étapes :**
1. Créez une méthode `CompressFileAsync(string name, IProgress<int> progress, CancellationToken token)`. Elle doit durer 2 secondes et notifier 50% puis 100%.
2. Créez une méthode `ArchivingProcessAsync()` qui lance la compression de 3 fichiers ("Images", "Docs", "Videos") en parallèle.
3. Gérez l'annulation globale : si un fichier est annulé, tout le processus s'arrête.
4. Utilisez `Task.WhenAll` pour attendre la fin de l'archivage complet.

#### Correction du TP {collapsible='true'}

```c#
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

public class ArchiverService
{
    public async Task CompressFileAsync(string name, 
        IProgress<string> progress, 
        CancellationToken token)
    {
        progress.Report($"Début : {name}");
        
        await Task.Delay(1000, token);
        progress.Report($"50% terminé pour {name}");
        
        await Task.Delay(1000, token);
        progress.Report($"100% terminé pour {name}");
    }

    public async Task RunGlobalArchive()
    {
        var cts = new CancellationTokenSource();
        var progress = new Progress<string>(msg => Console.WriteLine($"[LOG] {msg}"));

        // On annule après 1.5s pour tester le bouton rouge
        // cts.CancelAfter(1500); 

        try
        {
            var tasks = new List<Task>();
            tasks.Add(CompressFileAsync("Photos", progress, cts.Token));
            tasks.Add(CompressFileAsync("Videos", progress, cts.Token));
            tasks.Add(CompressFileAsync("Musique", progress, cts.Token));

            await Task.WhenAll(tasks);
            Console.WriteLine("Archivage réussi !");
        }
        catch (OperationCanceledException)
        {
            Console.WriteLine("L'utilisateur a annulé l'archivage.");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Erreur : {ex.Message}");
        }
    }
}
```

---

### Auto-évaluation

**Questions ouvertes :**
1. Quelle est la différence de comportement entre `Task.WhenAll` et `Task.WhenAny` ?
2. Pourquoi est-il préférable de passer le `CancellationToken` aux sous-méthodes comme `Task.Delay` ou `HttpClient.GetAsync` ?

**QCM :**
1. Si l'une des tâches passées à `Task.WhenAll` échoue, que se passe-t-il ?
    - a) Les autres tâches s'arrêtent immédiatement.
    - b) Le `await` lèvera une exception une fois que toutes les tâches seront terminées.
    - c) Rien, les erreurs sont ignorées.
2. Quelle classe permet de générer un jeton d'annulation ?
    - a) `CancellationToken`
    - b) `CancellationTokenSource`
    - c) `CancelManager`
3. Quelle interface est utilisée pour rapporter la progression d'une tâche ?
    - a) `IProgress<T>`
    - b) `IReport<T>`
    - c) `IStatus<T>`

---

### Conclusion
Félicitations ! Vous savez maintenant gérer des scénarios asynchrones complexes. Le parallélisme vous permet de booster les performances, tandis que l'annulation et la progression garantissent une expérience utilisateur professionnelle et fluide. Vous avez tous les outils pour créer des applications C# réactives de haut niveau.

**Pistes pour aller plus loin :**
*   Découvrez le pattern `SemaphoreSlim` pour limiter le nombre de tâches parallèles (ex: ne pas lancer 1000 téléchargements en même temps).
*   Étudiez la classe `Parallel` pour le calcul intensif sur plusieurs cœurs de processeur.

---

### Suggestions de projets

*   **Scanner de ports réseau (Intermédiaire) :** Un programme qui teste si plusieurs ports (80, 443, 21, etc.) sont ouverts sur une adresse IP en les testant tous en parallèle.
    *   *Piste technique :* `Task.WhenAll` combiné à `TcpClient.ConnectAsync`.
*   **Agrégateur d'actualités (Avancé) :** Récupérer simultanément les titres de plusieurs flux RSS/API, avec une barre de progression et un bouton pour arrêter la recherche.
    *   *Piste technique :* Utilisation de `HttpClient`, `IProgress` et `CancellationToken`.