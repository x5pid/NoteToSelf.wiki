## API Fluent
L'API Fluent est une méthode de configuration plus flexible qui utilise du code dans la méthode OnModelCreating de ton contexte.

Par exemple :
``` bash 
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Blog>()
        .Property(b => b.Name)
        .IsRequired()
        .HasMaxLength(200);
}
```
Ici, nous configurons la propriété Name de la même manière que les Data Annotations, mais en utilisant du code dans la méthode OnModelCreating.

**API Fluent** : Plus flexible et puissant, surtout pour des configurations complexes ou des règles qui ne peuvent pas être exprimées avec des Data Annotations.