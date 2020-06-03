# Models Relation

## Models

### Address
![Address](https://github.com/FlorianMarcon/BankModels/blob/master/doc/uml/Address/Address.png?raw=true)

| Attributs    |      Type        |      Description        |
|--------------|:----------------:|------------------------:|
|  state       |  String          |  State                  |
|  city        |  String          |  City                   |
|  postCode    |  string          |  Post Code              |
|  line1       |  string          |  Line 1                 |
|  line2       |  string          |  Line 2                 |

### Bank
![Bank](https://github.com/FlorianMarcon/BankModels/blob/master/doc/uml/Bank/Bank.png?raw=true)

| Attributs    |      Type        |      Description        |
|--------------|:----------------:|------------------------:|
|  _id         |  ID              |  Bank Account's _id     |
|  type        |  BankTypes       |  Bank's type            |
|  agency      |  String          |  Agency's name          |
|  code        |  string          |  Bank agency's code     |
|  address     |  string          |  Agency's address       |

### Bank Account
![BankAccount](https://github.com/FlorianMarcon/BankModels/blob/master/doc/uml/BankAccount/BankAccount.png?raw=true)

| Attributs    |      Type        |      Description        |
|--------------|:----------------:|------------------------:|
|  _id         |  ID              |  Bank Account's _id     |
|  idUser      |  ID              |  User's id having account   |
|  idBank      |  ID              |  Id of Bank             |
|  accountNumber |  String        |  Bank Account's account number  |


### Budget
![Budget](https://github.com/FlorianMarcon/BankModels/blob/master/doc/uml/Budget/Budget.png?raw=true)


| Attributs    |      Type      |      Description        |
|--------------|:--------------:|------------------------:|
|  _id         |  ID            |  Budget's _id           |
|  name        |  String        |  Budget's fname         |
|  maxSpend    |  Number        |  Budget's max spend by reccurenceRate        |
|reccurenceRate|  ReccurenceRate |  Budget's reccurence rate. To know each many day budget is reinitialized           |
|  idUser      |  ID            |  User who have budget  |


### Credit Card
![CreditCard](https://github.com/FlorianMarcon/BankModels/blob/master/doc/uml/CreditCard/CreditCard.png?raw=true)


| Attributs    |      Type      |      Description        |
|--------------|:--------------:|------------------------:|
|  _id         |  ID            |  CC's _id               |
|  numbers     |  String        |  CC's numbers           |
|  ccv         |  String        |  CC's CCV               |
| Expiration   |  Date          |  Expiration date        |
|  type        |  CCTypes       |  Type of card           |
|idBankAccount |  ID            |  Bank account           |
|  idUser      |  ID            |  User who have budget   |

### RIB
![RIB](https://github.com/FlorianMarcon/BankModels/blob/master/doc/uml/RIB/RIB.png?raw=true)

| Attributs    |      Type      |      Description        |
|--------------|:--------------:|------------------------:|
|  _id         |  ID            |  CC's _id               |
|  idUser      |  ID            |  User who have budget   |
|idBankAccount |  ID            |  Bank account           |
|  keyRIB      |  String        |  Key of RIB             |
|  IBAN        |  String        |  IBAN                   |
| BIC          |  String        |  BIC                    |

### Spending
![Spending](https://github.com/FlorianMarcon/BankModels/blob/master/doc/uml/Spending/Spending.png?raw=true)

| Attributs    |      Type      |      Description        |
|--------------|:--------------:|------------------------:|
|  _id         |  ID            |  Spending's _id         |
|  shop        |  String        |  Spending's shop name   |
|  rate        |  Number        |  Spending's rate        |
|  idCard      |  ID            |  Credit card used to pay|
|  idBudget    |  ID            |  Spending's budget where is spended       |


### User
![User](https://github.com/FlorianMarcon/BankModels/blob/master/doc/uml/User/User.png?raw=true)

| Attributs    |      Type      |      Description        |
|--------------|:--------------:|------------------------:|
|  _id         |  ID            |  User's _id             |
|  firstname   |  String        |  User's firstname       |
|  lastname    |  String        |  User's lastname        |
|  email       |  String        |  User's email           |
|  phone       |  String        |  User's email           |
|  password    |  String        |  User's password hashed |
|  role        |  Roles         |  User's role            |
|  address     |  AddressSchema |  User's address         |


## Relation between models
![Relation1](https://github.com/FlorianMarcon/BankModels/blob/master/doc/uml/Relation/Relation.png?raw=true)