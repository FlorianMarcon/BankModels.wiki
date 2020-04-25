# Comparaisons sur les différentes base de données existantes

## SQL VS NOSQL

### Recherche

Première différence de taille. SQL organise le stockage de données sur le principe de tables reliées entre elles. La structure et les types des données sont rigides, c’est-à-dire fixés à l’avance avant d’implémenter une logique métier.
noSQL stocke et manipule des documents qui correspondent à des collections d’objets.

Les bases de données SQL sont principalement appelées bases de données relationnelles (SGBDR); alors que la base de données NoSQL est principalement appelée base de données distribuée ou non relationnelle.

Avec NOSQL on peut stocker toutes les données que l’on souhaite dans n’importe quel document.

Dans une base de données SQL, il est impossible d’ajouter des données tant que vous ne définissez des tables et des types de champs dans ce que l’on appelle un schéma.

Les  schéma de données doit être conçu et mis en œuvre avant que toute logique métier puisse être développée pour manipuler des données. 

**Usage**
![SQLVSNOSQL](https://scalegrid.io/blog/wp-content/uploads/2019/02/SQL-vs-NoSQL-Cloud-Database-Use-Stats.png)

**Popularité**

![Popularity](https://scalegrid.io/blog/wp-content/uploads/2019/02/Most-Popular-Databases-Used-MySQL-MongoDB-PostgreSQL-Redis-Cassandra-Oracle.png)

** Performance **
![DBENgine](https://scalegrid.io/blog/wp-content/uploads/2019/02/DB-Engines-Ranking-Trend-Popularity-All-Databases-February-2019.png)

### Conclusion
Les bases de données SQL sont principalement appelées bases de données relationnelles (SGBDR); alors que la base de données NoSQL est principalement appelée base de données distribuée ou non relationnelle.

NOSQL propose une meilleure scalabilité permettant de s'adapter en permanence aux nouvelles données.

### Choix pour le projet
Le projet étant lié à un secteur d'activité déjà inventé, les modèles de données ne devraient pas varier énormément. Nous allons donc utilisé des modèles de données déjà existant et pouvons donc sans problèmes utilisé NOSQL comme SQL.
Cependant comme nous partons sur une API Graphql, nous avons besoins d'établir des relations entre nos modèles de données. Il est donc préférable de partir sur du **SQL**

## Performance des bases de données SQL

### Recherche

Les principales base de données SQL sont:
* MYSQL
* MariaDB
* Oracle
* MSSQL (Microsoft SQL Server)
* PostgreSQL


___
#### MYSQL

**Avantages**

* Gratuit
* Grande communauté
* Syntaxes simples

**Inconvénients**

* Partiellement Open Source
* Faible évolution
___
#### MariaDB

**Avantages**

* Hautes performance
* Cryptage

**Inconvénients**

* Communauté en croissance mais encore faible
* Lacunes entre les versions de mise à jour de MySQL et MariaDB.

___
#### Oracle

**Avantages**

* Logiciel prévue pour le cloud
* Grande capacité 

**Inconvénients**

* Coût élevé
* Consommation de ressources élevée.
* Courbe d'apprentissage difficile.

___
#### MSSQL

**Avantages**

* Variété de versions
* Solution de données d'entreprise intégrale
* Documentation riche et assistance communautaire
* Support de base de données en Cloud

**Inconvénients**

* Coût élevé
* Conditions de licence peu claires et flottantes
* Processus de réglage compliqué

___
#### PostgreSQL

**Avantages**

* Évolutif
* Prise en charge des types de données personnalisés
* Outils tiers faciles à intégrer
* Open-source et communautaire

**Inconvénients**

* Documentation incohérente
* Manque d'instruments de reporting et d'audit

___


