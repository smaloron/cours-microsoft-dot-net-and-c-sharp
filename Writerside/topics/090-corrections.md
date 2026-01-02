# Correction des Auto-évaluations

Voici les réponses à toutes les questions d'auto-évaluation des modules. Utilisez-les pour valider votre compréhension et identifier les points que vous pourriez avoir besoin de revoir. N'hésitez pas à retourner dans les chapitres correspondants pour consolider vos connaissances.

---

### **Module 1 : Plongée dans l'Écosystème .NET et C#**

#### L'essentiel
1.  **Réponse : c) Gérer la mémoire, la sécurité et exécuter le code CIL.** Le CLR est le moteur d'exécution de .NET.
2.  **Réponse :** Le **SDK .NET** est le kit d'outillage fondamental (compilateur, runtime, bibliothèques de base) indispensable pour créer et exécuter une application .NET. L'**IDE** (comme Visual Studio) est un logiciel applicatif qui utilise le SDK et y ajoute des couches de productivité pour le développeur (éditeur de code intelligent, débogueur visuel, gestionnaire de projets, etc.).
3.  **Réponse : d) `Console.ReadLine()`**.
4.  **Réponse :** Un point d'arrêt permet de mettre l'exécution du programme en pause à une ligne spécifique. Cela est crucial pour déboguer, car on peut alors inspecter la valeur de toutes les variables à cet instant précis et analyser le comportement du programme pas à pas.
5.  **Réponse : b) 3 fois.** La boucle s'exécutera pour `i = 0`, `i = 1`, et `i = 2`. Quand `i` vaudra 3, la condition `i < 3` sera fausse et la boucle s'arrêtera.

#### Pour aller plus loin
1.  **Réponse : c) `.dll`**. Une bibliothèque de classes produit un fichier Dynamic-Link Library.
2.  **Réponse :** Pour la **séparation des préoccupations** (Separation of Concerns). Cela permet de diviser une application complexe en parties logiques (ex: interface utilisateur, logique métier, accès aux données), ce qui facilite la maintenance, la réutilisation du code (une bibliothèque peut servir à plusieurs applications) et le travail en équipe.
3.  **Réponse : d) Un gestionnaire de paquets pour ajouter des bibliothèques tierces à un projet.**
4.  **Réponse :** On compile en mode **Release** quand l'application est prête à être distribuée à un utilisateur. Contrairement au mode `Debug`, le mode `Release` applique des optimisations pour rendre l'application plus rapide et plus légère, et il n'inclut pas les fichiers de débogage qui sont inutiles pour l'utilisateur final.
5.  **Réponse : b) Ajouter une référence de projet de `MonApp` vers `MaBibliotheque`.**

---

### **Module 2 : Les Fondamentaux du Langage C#**

#### L'essentiel {id="l-essentiel_5"}
1.  **Réponse : d) `int value = "hello";`**. On ne peut pas assigner une chaîne de caractères (`string`) à une variable de type `int`.
2.  **Réponse :** Une boucle `for` est utilisée quand on connaît à l'avance le nombre d'itérations. Une boucle `while` est utilisée quand la répétition dépend d'une condition qui peut changer pendant l'exécution, sans savoir combien de fois la boucle tournera.
3.  **Réponse : c) `1`**. L'opérateur modulo (`%`) retourne le reste de la division entière (10 divisé par 3 égale 3, reste 1).
4.  **Réponse :** Une méthode est un bloc de code nommé qui effectue une tâche spécifique. Avantages : elle permet la **réutilisation du code** et améliore l'**organisation et la lisibilité** du programme.
5.  **Réponse : c) ... exécute une action mais ne retourne aucune valeur.**

#### Pour aller plus loin {id="pour-aller-plus-loin_4"}
1.  **Réponse : c) `List<int>`**. Une liste est dynamique et maintient l'ordre d'ajout.
2.  **Réponse :** `ref` et `out` passent tous deux un paramètre par référence. La différence est que `ref` exige que la variable soit initialisée *avant* l'appel, tandis que `out` ne l'exige pas mais *oblige* la méthode à assigner une valeur au paramètre avant de se terminer. On utilise `out` quand le but est de "retourner" une valeur via le paramètre.
3.  **Réponse : d) Fournir une valeur par défaut si une expression est `null`.**
4.  **Réponse :** La surcharge de méthode (overloading) est la capacité de définir plusieurs méthodes avec le même nom mais des paramètres différents (en nombre ou en type). C'est utile pour offrir plusieurs façons d'appeler une même action, par exemple `Console.WriteLine()` qui peut accepter un `int`, un `string`, un `double`, etc.
5.  **Réponse : b) Une ligne vide**. `name?.Length` retourne `null`, et `Console.WriteLine(null)` affiche une ligne vide.

---

### **Module 3 : La Programmation Orientée Objet (POO)**

#### L'essentiel {id="l-essentiel_4"}
1.  **Réponse : b) Un plan ou un modèle pour créer des objets.**
2.  **Réponse :** Un distributeur automatique. Il expose une interface publique simple (fente pour la monnaie, clavier pour la sélection, trappe de récupération) tout en cachant (encapsulant) toute sa complexité interne (gestion du stock, de la monnaie, système de réfrigération...).
3.  **Réponse : b) À appeler le constructeur de la classe parent (de base).**
4.  **Réponse :** Un champ est une variable de classe, généralement privée. Une propriété expose publiquement ce champ de manière contrôlée via des accesseurs `get`/`set`. On préfère les propriétés car elles permettent d'ajouter de la logique (validation, notification) et de contrôler les accès (par ex., lecture seule).
5.  **Réponse : b) Un `Manager` est un `Employee`.** L'héritage modélise une relation "est un".

#### Pour aller plus loin {id="pour-aller-plus-loin_3"}
1.  **Réponse : b) Permettre de traiter des objets de types différents de manière uniforme.**
2.  **Réponse :** Une **classe abstraite** peut contenir à la fois du code implémenté et des membres abstraits (sans implémentation). Elle est utilisée pour partager du code commun dans une hiérarchie d'héritage forte (relation "est un"). Une **interface** est un contrat pur, sans aucune implémentation. Elle définit une capacité (relation "peut faire") et peut être implémentée par des classes qui n'ont aucun lien de parenté.
3.  **Réponse : b) Une erreur de compilation se produit.** Une classe concrète est obligée d'implémenter tous les membres abstraits de sa classe de base.
4.  **Réponse :** `virtual` déclare une méthode avec une implémentation par défaut que les classes dérivées *peuvent* choisir de redéfinir (`override`). `abstract` déclare une méthode sans implémentation que les classes dérivées non-abstraites *doivent* obligatoirement implémenter.
5.  **Réponse : b) Oui, c'est une syntaxe valide en C#.** Une classe peut hériter d'une seule classe de base mais implémenter plusieurs interfaces.

---

### **Module 4 : Écrire du Code Robuste et Flexible**

#### L'essentiel {id="l-essentiel_3"}
1.  **Réponse : c) Elles offrent la sécurité de type à la compilation.**
2.  **Réponse :** `try` contient le code susceptible de lever une exception. `catch` s'exécute si une exception est levée dans le `try`. `finally` s'exécute toujours après le `try` (ou après le `catch` s'il y en a un). **Avec erreur :** `try` -> `catch` -> `finally`. **Sans erreur :** `try` -> `finally`.
3.  **Réponse : b) Faux, la classe doit implémenter l'interface `IDisposable`.**
4.  **Réponse :** Le Garbage Collector (GC) est un processus .NET qui libère automatiquement la mémoire des objets qui ne sont plus référencés. Il ne peut pas gérer les ressources non managées comme une connexion à une base de données, un handle de fichier ou une connexion réseau.
5.  **Réponse : c) L'exception "remonte" dans la pile d'appels jusqu'à ce qu'un `catch` soit trouvé, ou le programme plante.**

#### Pour aller plus loin {id="pour-aller-plus-loin_2"}
1.  **Réponse : b) Un type qui représente une référence à une méthode avec une signature spécifique.**
2.  **Réponse :** Un événement est un mécanisme de wrapper sécurisé autour d'un délégué. On utilise un `event` car il empêche les classes externes de déclencher l'événement directement (`Invoke`) ou d'écraser la liste des abonnés ; il n'autorise que l'abonnement (`+=`) et le désabonnement (`-=`).
3.  **Réponse : a) `x => x * x;`**
4.  **Réponse :** Dans une interface graphique, un bouton (`Button`) peut exposer un événement `Click`. La fenêtre principale peut s'abonner à cet événement pour sauvegarder un formulaire. Le bouton n'a aucune connaissance de la fenêtre ou de l'action de sauvegarde, il se contente de signaler qu'il a été cliqué. C'est un découplage parfait.
5.  **Réponse : c) `void Method(string message, int code)`.** La signature doit correspondre exactement : deux paramètres, le premier de type `string`, le second de type `int`, et un type de retour `void`.

---

### **Module 5 : Interroger vos Données avec LINQ et ADO.NET**

#### L'essentiel {id="l-essentiel_2"}
1.  **Réponse : c) `using System.Linq;`**
2.  **Réponse :** C'est une attaque où un utilisateur malveillant injecte du code SQL via un champ de saisie. La technique fondamentale pour s'en prémunir est d'utiliser systématiquement des **requêtes paramétrées**.
3.  **Réponse : d) `DbDataReader`**.
4.  **Réponse :** `First()` retourne le premier élément correspondant et lève une exception si aucun n'est trouvé. `FirstOrDefault()` retourne le premier élément ou la valeur par défaut du type (`null` pour les objets) si aucun n'est trouvé. On utilise `FirstOrDefault` quand il est normal de ne rien trouver.
5.  **Réponse : d) Toutes ces réponses sont correctes.**

#### Pour aller plus loin {id="pour-aller-plus-loin_1"}
1.  **Réponse : c) `ExecuteNonQuery()`**.
2.  **Réponse :** Un ORM (Object-Relational Mapper) est un outil qui mappe les objets d'une application aux tables d'une base de données. Avantages : **gain de productivité** (moins de code répétitif à écrire) et **réduction des erreurs** (génération de SQL sécurisé, moins de fautes de frappe dans les requêtes).
3.  **Réponse : b) `SaveChanges()`**.
4.  **Réponse :** Cet ID est la clé primaire unique de l'enregistrement nouvellement créé. Il est souvent nécessaire pour des opérations ultérieures, comme créer des enregistrements liés dans d'autres tables ou rafraîchir l'interface utilisateur avec le nouvel objet complet.
5.  **Réponse : b) Elle génère une requête SQL `SELECT * FROM Users WHERE IsActive = 1` et ne charge que les résultats.**

---

### **Module 6 : Gérer son Projet et le Déployer**

#### L'essentiel {id="l-essentiel_1"}
1.  **Réponse : c) Convertir le code CIL en code machine natif à l'exécution.**
2.  **Réponse :** Car la configuration `Release` applique des optimisations qui rendent le code plus rapide et plus léger. De plus, elle n'inclut pas les fichiers de débogage (`.pdb`) qui sont volumineux et inutiles pour l'utilisateur final.
3.  **Réponse : c) Partager et réutiliser du code entre plusieurs projets exécutables.**
4.  **Réponse :** NuGet est le gestionnaire de paquets de .NET. Il résout le problème de l'intégration de bibliothèques tierces en automatisant leur recherche, téléchargement, installation et la gestion de leurs dépendances.
5.  **Réponse : b) Le code du projet A peut utiliser les classes publiques du projet B.**

### Module 7 : La Qualité Logicielle
#### L'essentiel
1. Préparer l'environnement de test (objets, variables, contexte).
2. Pour garantir que l'échec d'un test ne provient que d'un seul comportement précis.
##### QCM : 
1. a)(Fact), 
2. a) (Instancié).

#### Pour aller plus loin
1. Tester plusieurs jeux de données avec une seule méthode de test.
2. Pour isoler le code d'une dépendance lente, coûteuse ou externe (API, BDD).
3. Nettoyer et optimiser le code sans changer son comportement validé.
##### QCM : 
1. a) (Arguments), 
2. c) (Simulation), 
3. a) (Test échoue).

### Module 8 : Persistance
#### L'essentiel
1. Pour gérer automatiquement les séparateurs selon l'OS (Windows vs Linux).
2. Sérialisation : Objet -> Texte. Désérialisation : Texte -> Objet.
##### QCM
1. b) (System.IO)
2. a) (ReadAllText)
3. b) (JSON).

#### Pour aller plus loin
1. Cela risque de saturer la mémoire vive (RAM) de l'ordinateur.
2. Garantir que le fichier est bien fermé et libéré même en cas d'erreur.
##### QCM :  {id="qcm_1"}
1. c) (CSV)
2. b) (UTF-8), 
3. c) (ReadLine).

### Module 9 : Asynchronisme
#### L'essentiel
1. Parce que cela bloque le thread actuel, annulant tout l'intérêt de l'asynchronisme.
2. Il est libéré et peut effectuer d'autres tâches (comme répondre à l'utilisateur).
##### QCM : 
1. b) (Task), 
2. a) (Méthode async), 
3. c) (Task.Delay).

#### Pour aller plus loin
1. WhenAll attend tout le monde. WhenAny attend le premier qui finit.
2. Pour que ces méthodes puissent s'interrompre immédiatement en cas d'annulation.
##### QCM : 
1. b) (Exception à la fin), 
2. b) (CancellationTokenSource), 
3. a) (IProgress).

### Module 10 : Architecture
#### L'essentiel
1. On ne peut plus changer l'outil ou le tester isolément sans changer le code.
2. Elle permet de remplacer le vrai service par un simulacre (Mock) pour les tests.
##### QCM : 
1. b) (Accès données), 
2. a) (Constructeur), 
3. a) (Empêcher modification).

#### Pour aller plus loin
1. Une classe doit avoir un seul rôle (ex: soit calculer, soit afficher, pas les deux).
2. Pour que la logique métier puisse valider les données et pour pouvoir changer de base de données sans toucher à l'interface.
##### QCM : 
1. c) (Ouvert/Fermé), 
2. a) (Business Logic), 
3. c) (Dépendre des interfaces).