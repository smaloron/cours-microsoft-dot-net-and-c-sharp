# Module 9 : Performance et Réactivité avec l'Asynchronisme

## Partie 1 : L’essentiel – Fluidité d'exécution avec Async et Await

### Objectifs pédagogiques
*   Comprendre la différence entre le code bloquant et le code asynchrone.
*   Maîtriser les mots-clés `async` et `await`.
*   Savoir utiliser les types de retour `Task` et `Task<T>`.
*   Gérer les exceptions dans un contexte asynchrone.

---

### Pourquoi est-ce utile ?

Imaginez que vous êtes dans un fast-food.
**Version synchrone (bloquante) :** Vous commandez un burger. Le caissier part en cuisine le préparer. Vous restez planté devant la caisse, immobile, et tous les clients derrière vous attendent. Personne ne peut rien faire tant que le burger n'est pas prêt.

**Version asynchrone (non-bloquante) :** Vous commandez votre burger. Le caissier vous donne un "bipeur" et vous dit : "Allez vous asseoir, je vous appellerai quand ce sera prêt". Pendant ce temps, le caissier prend la commande suivante, et vous, vous pouvez consulter vos mails sur votre téléphone. Tout le monde reste actif.

En programmation, l'asynchronisme permet à votre application de rester réactive (ne pas "figer" l'interface) pendant qu'elle attend une réponse du réseau ou du disque dur.

---

### 1. La promesse de résultat : Task et Task&lt;T&gt;

#### L'analogie du ticket de retrait
Quand vous déposez une chaussure à réparer chez le cordonnier, il ne vous rend pas la chaussure immédiatement. Il vous donne un ticket de retrait. Ce ticket est une **promesse** qu'à l'avenir, vous aurez votre chaussure. En C#, une `Task` est ce ticket.

#### Le problème
Comment lancer une opération longue sans bloquer le fil d'exécution principal (le Thread) ?

#### La solution
On utilise le type `Task` pour une opération qui ne renvoie rien, et `Task<T>` pour une opération qui renverra un résultat de type `T`.

#### Exemple concret

```c#
using System;
using System.Threading.Tasks;

public class Bakery
{
    // Task<string> représente la promesse d'obtenir un texte plus tard
    public async Task<string> BakeBreadAsync()
    {
        Console.WriteLine("Début de la cuisson...");
        // Simule une attente de 3 secondes sans bloquer le processeur
        await Task.Delay(3000); 
        return "Pain doré et croustillant";
    }
}
```

#### Diagramme de séquence asynchrone

```plantuml
@startuml
actor Utilisateur
participant "UI Thread" as UI
participant "Cuisine (Background)" as Task

Utilisateur -> UI : Clique sur "Commander"
UI -> Task : BakeBreadAsync()
activate Task
UI <-- Task : Retourne une Task (Bipeur)
note left: L'interface reste fluide
UI -> UI : Afficher "Préparation en cours..."
... 3 secondes plus tard ...
Task -> Task : Fin de cuisson
UI <- Task : Signal de fin (await)
deactivate Task
UI -> Utilisateur : "Votre pain est prêt !"
@enduml
```

---

### 2. Le duo dynamique : Async et Await

#### L'analogie du majordome
Le mot-clé `async` indique que la méthode peut effectuer des tâches en arrière-plan. Le mot-clé `await`, lui, est un signal : "Attends ici que le résultat arrive, mais libère-toi pour faire autre chose en attendant". C'est comme dire à votre majordome : "Préparez le café, je vais lire le journal, prévenez-moi quand il est servi".

#### La notion
*   **async** : Se place dans la signature de la méthode.
*   **await** : Se place devant l'appel d'une méthode retournant une `Task`. Il "déballe" le résultat de la tâche.

#### Exercice 1 : Téléchargement simulé
Écrivez une méthode asynchrone `DownloadDataAsync` qui simule un téléchargement de 2 secondes et retourne la taille du fichier (un entier au hasard).

#### Correction exercice 1 {collapsible='true'}
```c#
using System;
using System.Threading.Tasks;

public class Downloader
{
    public async Task<int> DownloadDataAsync()
    {
        Console.WriteLine("Téléchargement en cours...");
        await Task.Delay(2000); // Simulation
        
        Random rng = new Random();
        int fileSize = rng.Next(100, 1000);
        
        Console.WriteLine("Téléchargement terminé.");
        return fileSize;
    }
}
```

---

### 3. Gestion des erreurs asynchrones

#### L'analogie de la livraison perdue
Vous attendez un colis (Task). Si le livreur a un accident, il doit vous prévenir. En asynchrone, si une erreur survient dans la tâche, l'exception est "capturée" et vous est renvoyée au moment où vous faites le `await`.

#### La notion {id="la-notion_1"}
On utilise un bloc `try-catch` classique autour du `await`. C'est simple et efficace.

#### Exemple concret {id="exemple-concret_1"}

```c#
public async Task ProcessOrderAsync()
{
    try 
    {
        var result = await service.GetOrderAsync();
        Console.WriteLine($"Commande {result.Id} traitée.");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Erreur lors de la commande : {ex.Message}");
    }
}
```

---

### TP : Le Simulateur de Machine à Café Connectée

#### Énoncé
Vous devez simuler le fonctionnement d'une machine à café asynchrone.

**Étapes :**
1.  Créez une méthode `GrindBeansAsync()` qui met 1,5 seconde et affiche "Grains moulus".
2.  Créez une méthode `BoilWaterAsync()` qui met 2 secondes et affiche "Eau bouillante".
3.  Créez une méthode principale `MakeCoffeeAsync()`.
4.  Dans `MakeCoffeeAsync`, appelez les deux premières méthodes avec `await`.
5.  Gérez une erreur : si `GrindBeansAsync` échoue (simulez une exception), le processus doit s'arrêter et afficher l'erreur.

#### Correction du TP {collapsible='true'}

```c#
using System;
using System.Threading.Tasks;

public class CoffeeMachine
{
    public async Task GrindBeansAsync()
    {
        Console.WriteLine("Moulage des grains...");
        await Task.Delay(1500);
        // Simulation d'une panne aléatoire
        if (new Random().Next(0, 10) > 8) 
            throw new Exception("Le moulin est coincé !");
        
        Console.WriteLine("Grains moulus avec succès.");
    }

    public async Task BoilWaterAsync()
    {
        Console.WriteLine("Chauffage de l'eau...");
        await Task.Delay(2000);
        Console.WriteLine("Eau prête.");
    }

    public async Task MakeCoffeeAsync()
    {
        try
        {
            Console.WriteLine("Démarrage du café...");
            
            // On exécute l'un après l'autre (séquentiel asynchrone)
            await GrindBeansAsync();
            await BoilWaterAsync();
            
            Console.WriteLine("Votre café est servi !");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"ALERTE : {ex.Message}");
        }
    }
}
```

---

### Auto-évaluation

**Questions ouvertes :**
1. Pourquoi ne faut-il jamais utiliser `Thread.Sleep()` dans une méthode `async` ?
2. Que se passe-t-il pour le thread principal pendant qu'un `await Task.Delay()` est en cours ?

**QCM :**
1. Quel est le type de retour d'une méthode `async` qui ne renvoie pas de valeur ?
    - a) `void`
    - b) `Task`
    - c) `Async`
2. Où doit se trouver le mot-clé `await` ?
    - a) Uniquement dans une méthode marquée `async`.
    - b) Dans n'importe quelle méthode.
    - c) Uniquement dans le `Main`.
3. Quelle méthode permet d'attendre sans bloquer le thread ?
    - a) `Thread.Sleep(1000)`
    - b) `Task.Wait(1000)`
    - c) `await Task.Delay(1000)`

---

### Conclusion
L'asynchronisme est la clé des applications modernes et performantes. En utilisant `async` et `await`, vous avez appris à écrire du code qui "attend intelligemment", libérant les ressources de l'ordinateur pour d'autres tâches. Vos applications seront plus fluides et capables de gérer plus d'utilisateurs.

**Pistes pour aller plus loin :**
*   Apprenez la différence entre `Task` et `ValueTask` pour l'optimisation mémoire.
*   Découvrez pourquoi il faut éviter le `async void` (sauf pour les événements).

---

### Suggestions de projets

*   **Vérificateur d'URLs (Débutant) :** Une application qui prend une liste d'URLs et vérifie si elles répondent, de manière asynchrone pour ne pas figer la console.
    *   *Piste technique :* Utilisation de `HttpClient.GetAsync`.
*   **Minuteur Multi-tâches (Intermédiaire) :** Un programme qui permet de lancer plusieurs comptes à rebours en 
    même temps.
    *   *Piste technique :* Création de plusieurs `Task` gérées simultanément.