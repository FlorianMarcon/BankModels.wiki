# API

Ce document à pour objectif de décrire certaines requête à l'API le temps que l'équipe comprennent le fonctionnement d'une API Graphql


URL: **http://x2022bankid1596095846000.francecentral.cloudapp.azure.com**
PORT: 80

## login
Cette query permet à un utilisateur de ce login

`
query login($auth: UserLoginSchema!) {
  login(authentication: $auth)
}
`

## logout

Cette query permet à un utilisateur de ce dé-authentifier
`
query {
  logout
}
`

## Budgets

```
mutation createBudget ($budget: BudgetCreateSchema!){
  createBudget(budget: $budget) {
    _id
    name
    amount
  }
}
```

```
mutation archivateBudget($idBudget: String!) {
  archivateBudget(idBudget: $idBudget) {
    _id
    name
    amount
    archivated
  }
}
```

