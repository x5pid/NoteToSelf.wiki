# Qu'est-ce que Database-First ?

Le modèle **Database-First** consiste à générer des classes de contexte (et des entités) à partir d'une base de données existante. Autrement dit, au lieu de concevoir ton modèle de données dans du code (Code-First), tu pars de la base de données existante pour générer ton modèle d'entités en C#.

C'est une bonne approche lorsque tu as déjà une base de données qui est en place et que tu souhaites l'utiliser directement sans créer manuellement les classes correspondantes dans ton code.
## Configuration de Database-First avec Entity Framework en .NET 6

### Étape 1 : Ajouter les packages nécessaires

Dans ton projet, il te faut les packages NuGet suivants :

- `Microsoft.EntityFrameworkCore`
- `Microsoft.EntityFrameworkCore.SqlServer` (si tu utilises SQL Server, sinon adapte avec le fournisseur de base de données que tu utilises)
- `Microsoft.EntityFrameworkCore.Tools`

Tu peux les ajouter via la console de gestion des packages NuGet ou via la ligne de commande :

```bash
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Tools
```

### Étape 2 : Générer les entités à partir de la base de données

Utilise la commande **Scaffold-DbContext** pour générer les classes à partir de ta base de données. Voici un exemple de commande pour SQL Server :

```bash
dotnet ef dbcontext scaffold "Server=localhost;Database=NomDeTaBase;User Id=tonUtilisateur;Password=tonMotDePasse;" Microsoft.EntityFrameworkCore.SqlServer --output-dir Models
```
Cette commande génère des classes dans le répertoire Models (ou un autre répertoire de ton choix) pour chaque table de ta base de données, ainsi qu'un fichier DbContext qui est le point d'entrée pour interagir avec la base.

Quelques options utiles à ajouter à cette commande :
* -t pour spécifier une ou plusieurs tables.
* --context pour spécifier un nom personnalisé pour le DbContext.
* --force pour remplacer les fichiers existants (si tu regénères le modèle).

Exemple pour générer des entités pour une table spécifique et un contexte personnalisé :
```bash
dotnet ef dbcontext scaffold "Server=localhost;Database=MaBase;User Id=monUtilisateur;Password=monMotDePasse;" Microsoft.EntityFrameworkCore.SqlServer --output-dir Models --context MaBaseContext -t MaTable
```
### Étape 3 : Ajouter le DbContext dans le Startup
Dans ton fichier Program.cs ou Startup.cs, en fonction de ton projet, tu vas ajouter le DbContext pour l'utiliser dans ton application.

## 3. Mettre à jour le modèle après des modifications dans la base de données
Si tu as effectué des modifications dans la base de données (ajout de nouvelles tables, modification de colonnes, etc.), il te faudra mettre à jour ton modèle. Pour ce faire, il existe deux options :

### Option 1 : Regénérer le modèle avec **Scaffold-DbContext**

La manière la plus simple est de regénérer le modèle avec la même commande `Scaffold-DbContext` :

```bash
dotnet ef dbcontext scaffold "Server=localhost;Database=MaBase;User Id=monUtilisateur;Password=monMotDePasse;" Microsoft.EntityFrameworkCore.SqlServer --output-dir Models --context MaBaseContext --force
```
L'option --force permet d'écraser les fichiers existants.

### Option 2 : Utiliser les migrations pour les nouvelles modifications

Si tu as ajouté des modifications dans la base de données et que tu veux les intégrer dans ton modèle de données en suivant une approche **Code-First**, tu peux créer des migrations après avoir modifié tes entités. Voici comment faire :

1. Modifie tes entités pour qu'elles reflètent les modifications de la base de données.
2. Exécute la commande suivante pour ajouter une migration :

```bash
dotnet ef migrations add NomDeLaMigration
```
3.Ensuite, applique la migration pour mettre à jour la base de données :
```bash
dotnet ef database update
```
Cela va mettre à jour la base de données en fonction des nouvelles entités modifiées dans ton modèle.
## 3. Résumé des étapes principales
* Database-First génère des entités à partir de la base de données existante.
* Utilise Scaffold-DbContext pour générer les classes à partir de la base.
* Pour mettre à jour, tu peux soit régénérer les entités via Scaffold-DbContext, soit utiliser des migrations si tu as modifié les entités.
