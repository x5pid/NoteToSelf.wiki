## Qu'est-ce que Code-First ?

Le **Code-First** est une approche de développement avec Entity Framework (EF) où tu définis d'abord les classes de modèle en C# ou VB.Net. EF utilise ces classes pour créer et gérer la base de données. Cette méthode est idéale lorsqu'on commence un nouveau projet sans base de données existante.

## Configuration de Code-First avec Entity Framework 

### Étape 1 : Créer les classes de modèle

```bash
public class Blog
{
    public int BlogId { get; set; }
    public string Name { get; set; }
    public virtual List<Post> Posts { get; set; }
}

public class Post
{
    public int PostId { get; set; }
    public string Title { get; set; }
    public string Content { get; set; }
    public int BlogId { get; set; }
    public virtual Blog Blog { get; set; }
}

```

### Étape 2 : Créer le contexte

```bash
publicContext
{
    public DbSet<Blog> Blogs { get; set; }
    public DbSet<Post> Posts { get; set; }
}
```
### Étape 3 : Configurer les propriétés (optionnel) : Utilise les Data Annotations ou l'API Fluent pour configurer les propriétés de tes classes.

```bash
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Blog>()
        .Property(b => b.Name)
        .IsRequired();
}
```

## Comment mettre à jour la base de données ?
Pour créer et mettre à jour la base de données, utilise les commandes de migration d'Entity Framework :

* Ajouter une migration :
```bash
dotnet ef migrations add InitialCreate
```
* Mettre à jour la base de données :
```bash
dotnet ef database update
```
Utiliser les migrations automatiques `dotnet ef database update` en développement local ou en phase de démarrage de projet : 
ça permet d’aller vite et d’itérer rapidement sur ton modèle.

En revanche, dès que la base est partagée (entre plusieurs environnements ou développeurs) ou que le projet devient plus mature, il est préférable de générer les scripts SQL manuellement `dotnet ef migrations script -o migration.sql` . Ces scripts pourront ensuite être validés, versionnés, testés et appliqués proprement sur les environnements de test, préprod et prod.

## Résumé
En résumé, l'approche Code-First permet de définir les modèles de données en code, puis de générer et gérer la base de données à partir de ces modèles. Cela simplifie le développement lorsqu'on n'a pas de base de données existante et que l'on souhaite partir de zéro.