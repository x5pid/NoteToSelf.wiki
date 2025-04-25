## Data Annotations
Les Data Annotations sont des attributs que tu ajoutes directement à tes classes et propriétés pour spécifier des règles de configuration.

Par exemple :
``` bash 
public class Blog
{
    public int BlogId { get; set; }

    [Required]
    [MaxLength(200)]
    public string Name { get; set; }

    public virtual List<Post> Posts { get; set; }
}
```
Dans cet exemple, **[Required]** indique que la propriété Name est obligatoire, et **[MaxLength(200)]** limite la longueur de Name à 200 caractères.

**Data Annotations** : Simple et rapide à utiliser, directement dans les classes de modèle.