## Qu'est-ce qu'une procédure stockée ?
Une procédure stockée est un bloc de code SQL qui est enregistré dans le Système de Gestion de Base de Données (SGBD). Elle peut inclure des instructions pour lire, insérer, mettre à jour ou supprimer des données. Les procédures stockées sont utiles pour automatiser des tâches et améliorer les performances.

## Avantages des procédures stockées
1. **Réutilisabilité** : Une fois créée, une procédure stockée peut être appelée plusieurs fois sans réécrire le code .
2. **Performance** : Les procédures stockées sont précompilées, ce qui peut améliorer la vitesse d'exécution.
3. **Sécurité** : Elles permettent de contrôler l'accès aux données en limitant les opérations directes sur les tables.

## Exemple de création de procédure stockée
Voici un exemple simple de procédure stockée en SQL Server qui insère des données dans une table :
``` bash
CREATE PROCEDURE InsertEmployee
    @Name NVARCHAR(50),
    @Age INT,
    @Department NVARCHAR(50)
AS
BEGIN
    INSERT INTO Employees (Name, Age, Department)
    VALUES (@Name, @Age, @Department);
END;
```
Pour appeler cette procédure, tu utiliserais la commande suivante :
``` bash
EXEC InsertEmployee 'John Doe', 30, 'HR';
```

## Utilisation dans différents SGBD
Les procédures stockées peuvent être utilisées dans différents systèmes de gestion de base de données comme MySQL, PostgreSQL, et SQL Server. Chaque SGBD peut avoir des syntaxes légèrement différentes.

## Résumé
Les procédures stockées sont des outils puissants pour automatiser et optimiser les opérations sur les bases de données. Elles offrent des avantages en termes de réutilisabilité, performance et sécurité.
