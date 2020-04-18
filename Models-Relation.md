# Models Relation

## Models

### User
![User](https://github.com/FlorianMarcon/BankModels/blob/master/doc/github/uml/User/User.png?raw=true)

| Attributs    |      Type      |      Description        |
|--------------|:--------------:|------------------------:|
|  _id         |  ID            |  User's _id             |
|  firstname   |  String        |  User's firstname       |
|  lastname    |  String        |  User's lastname        |
|  email       |  String        |  User's email           |
|  password    |  String        |  User's password hashed |
|  role        |  Roles         |  User's role            |

### Budget
![Budget](https://github.com/FlorianMarcon/BankModels/blob/master/doc/github/uml/Budget/Budget.png?raw=true)


| Attributs    |      Type      |      Description        |
|--------------|:--------------:|------------------------:|
|  _id         |  ID            |  Budget's _id           |
|  name        |  String        |  Budget's fname         |
|  maxSpend    |  String        |  Budget's max spend by reccurenceRate        |
|reccurenceRate|  String        |  Budget's reccurence rate. To know each many day budget is reinitialized           |
|  idUser      |  ID            |  User who have budget  |

### Spending
![Spending](https://github.com/FlorianMarcon/BankModels/blob/master/doc/github/uml/Spending/Spending.png?raw=true)

| Attributs    |      Type      |      Description        |
|--------------|:--------------:|------------------------:|
|  _id         |  ID            |  Spending's _id         |
|  shop        |  String        |  Spending's shop name   |
|  rate        |  Number        |  Spending's rate        |
|  idBudget    |  ID            |  Spending's budget where is spended       |

### Bank Account
![BankAccount](https://github.com/FlorianMarcon/BankModels/blob/master/doc/github/uml/BankAccount/BankAccount.png?raw=true)

| Attributs    |      Type        |      Description        |
|--------------|:----------------:|------------------------:|
|  _id         |  ID              |  Bank Account's _id         |
|  idUser      |  ID              |  User's id having account   |
|  type        |  BankAccountType |  Bank Account's name        |
|  accountNumber |  String        |  Bank Account's account number  |

## Relation between models
![Relation1](https://github.com/FlorianMarcon/BankModels/blob/master/doc/github/uml/Relation/Relation.png?raw=true)