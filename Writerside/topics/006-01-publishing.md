# Module 6 : Finaliser et Déployer votre Application - Pour aller plus loin

## Objectifs pédagogiques

À la fin de cette section, vous serez capable de :

* **Comprendre** et choisir entre les différents modes de déploiement d'une application .NET.
* **Publier** une application **dépendante du framework** (Framework-Dependent).
* **Publier** une application **autonome** (Self-Contained).
* **Comprendre** les avantages et inconvénients de chaque approche.
* **Avoir un aperçu** des étapes suivantes pour aller au-delà des applications console.

## Introduction : Le Kit de Meubles Livré chez le Client

Imaginez que vous êtes un fabricant de meubles. Vous avez conçu une magnifique bibliothèque dans votre atelier.
Maintenant, vous devez la livrer à vos clients. Plusieurs options s'offrent à vous :

1. **Le Plan et la Liste de Courses (Déploiement Dépendant du Framework)** : Vous livrez uniquement le plan de montage
   de *votre* bibliothèque. Vous dites au client : "Vous devez déjà avoir une perceuse, des tournevis, des vis de tel
   type... Si vous n'avez pas ces outils (le **runtime .NET**), allez les chercher chez le quincaillier du coin." C'est
   léger à livrer, mais ça demande un prérequis au client.

2. **Le Meuble en Kit Complet (Déploiement Autonome)** : Vous livrez une grosse boîte contenant non seulement les
   planches de votre bibliothèque, mais aussi une perceuse basique, un tournevis, et tous les sachets de vis
   nécessaires. Le client n'a besoin de rien d'autre, il peut commencer le montage immédiatement. C'est beaucoup plus
   lourd à livrer, mais c'est tout-en-un.

Ce module vous apprend à choisir la meilleure stratégie de "livraison" pour votre application, en fonction de votre
public et de vos contraintes. C'est l'étape finale qui transforme votre projet de développement en un produit
distribuable.

## 1. Les Stratégies de Déploiement .NET

Depuis .NET Core, l'écosystème .NET offre une flexibilité de déploiement incroyable. Le processus de publication prend
votre code compilé (en configuration `Release`, bien sûr !) et l'empaquette dans un dossier prêt à être distribué.

Les deux modes principaux sont :

### Déploiement Dépendant du Framework (Framework-Dependent Deployment - FDD)

* **Principe** : Vous ne distribuez que les `.dll` de votre application. Vous partez du principe que l'utilisateur a
  déjà installé le runtime .NET (ou l'installera).
* **Avantages** :
    * **Léger** : Le dossier de publication est très petit car il ne contient que votre code.
    * **Sécurité et Maintenance** : Si une faille de sécurité est découverte dans le runtime .NET, l'utilisateur peut le
      mettre à jour de manière centralisée (via Windows Update, par exemple), et toutes les applications FDD sur sa
      machine en bénéficient instantanément.
    * **Partage** : Plusieurs applications FDD sur la même machine utilisent le même runtime .NET, économisant de
      l'espace disque.
* **Inconvénients** :
    * **Prérequis** : L'application ne fonctionnera pas si l'utilisateur n'a pas la bonne version (ou une version plus
      récente compatible) du runtime .NET installée.

### Déploiement Autonome (Self-Contained Deployment - SCD)

* **Principe** : Vous distribuez non seulement les `.dll` de votre application, mais aussi une copie complète du runtime
  .NET nécessaire pour la faire fonctionner.
* **Avantages** :
    * **"Ça marche, tout simplement"** : L'application fonctionnera sur n'importe quelle machine de la même
      architecture (ex: Windows x64), même si .NET n'y a jamais été installé. Pas de prérequis.
    * **Contrôle** : Vous contrôlez exactement la version du runtime avec laquelle votre application s'exécute, ce qui
      évite les problèmes de compatibilité si une mise à jour du runtime global venait à casser quelque chose.
* **Inconvénients** :
    * **Lourd** : Le dossier de publication est beaucoup plus volumineux (typiquement 60 Mo ou plus).
    * **Maintenance de la Sécurité** : C'est à **vous** de redéployer votre application avec un runtime mis à jour si
      une faille de sécurité est découverte. L'utilisateur n'est pas protégé par les mises à jour système.

```plantuml
@startuml
!theme plain
skinparam rectangle {
    BackgroundColor White
    BorderColor #333
}
skinparam node {
    BackgroundColor #FEF9E7
    BorderColor #333
}
skinparam folder {
    BackgroundColor #D6EAF8
    BorderColor #333
}

node "Machine Utilisateur" {
    rectangle ".NET 8 Runtime" as DotNetRuntime
    folder "App A (FDD)" {
        rectangle "appA.dll"
    }
    folder "App B (FDD)" {
        rectangle "appB.dll"
    }
    folder "App C (SCD)" {
        rectangle ".NET 8 Runtime (copie)" as DotNetRuntimeCopy
        rectangle "appC.dll"
    }
}

AppA --u-> DotNetRuntime : "utilise le"
AppB --u-> DotNetRuntime : "utilise le"
AppC ..> DotNetRuntimeCopy : "utilise sa copie"
@enduml
```

## 2. Publier votre Application

Le processus de publication est très simple grâce aux outils intégrés.

<procedure title="Publier une application via Visual Studio">

1. **Passez en configuration `Release`**. C'est une étape cruciale.
2. Dans l'Explorateur de solutions, faites un clic droit sur votre projet exécutable (par ex. `MyApp.Console`) et
   sélectionnez **Publier**.
3. **Choisissez une cible**. Pour une application console, la cible la plus simple est **Dossier**.
4. **Configurez le profil de publication**. C'est ici que vous faites le choix le plus important :
    * **Mode de déploiement** :
        * `Dépendant du Framework` (Framework-Dependent)
        * `Autonome` (Self-Contained)
    * **Runtime cible** : Si vous choisissez `Autonome`, vous devez spécifier pour quel système d'exploitation et quelle
      architecture vous publiez (ex: `win-x64`, `linux-x64`, `osx-arm64`).
5. **Cliquez sur Publier**. Visual Studio va compiler votre application et créer un dossier `bin/Release/netX.X/publish`
   contenant tous les fichiers nécessaires.
6. Vous pouvez maintenant prendre ce dossier `publish`, le compresser en `.zip` et le distribuer. Pour l'exécuter,
   l'utilisateur n'aura qu'à lancer le fichier `.exe` qui s'y trouve.

</procedure>

<tip>
**Publier en ligne de commande**
Vous pouvez aussi publier avec la CLI .NET, ce qui est très utile pour l'automatisation (CI/CD).
`dotnet publish -c Release --runtime win-x64 --self-contained true`
</tip>

### Exercice 4 : Publier en deux modes

1. Prenez le projet final du TP du module précédent (`MyApp.Console` avec la bibliothèque `MyApp.Models`).
2. Publiez-le une première fois en mode **Dépendant du Framework**. Observez la taille du dossier `publish`.
3. Supprimez le dossier `publish`.
4. Publiez-le une seconde fois en mode **Autonome** pour votre système d'exploitation (`win-x64` par exemple). Observez
   la taille du nouveau dossier `publish`.
5. Comparez la taille et le contenu des deux dossiers.

### Correction exercice 4 {collapsible='true'}

Vous devriez observer des résultats similaires à ceci :

* **Dossier `publish` (Dépendant du Framework)** :
    * Taille : Quelques centaines de Ko.
    * Contenu : `MyApp.Console.exe`, `MyApp.Console.dll`, `MyApp.Models.dll`, `Newtonsoft.Json.dll`, et quelques autres
      petits fichiers de configuration.
* **Dossier `publish` (Autonome)** :
    * Taille : 60-80 Mo.
    * Contenu : Tous les fichiers de la version FDD, **plus** des centaines de `.dll` qui constituent le runtime .NET (
      `System.*.dll`, `Microsoft.*.dll`, etc.) et l'exécutable natif du runtime.

Cette expérience concrète met en évidence le compromis entre la taille de la distribution et l'autonomie de l'application.

---

