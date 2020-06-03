# API

Ce document à pour objectif de décrire certaines requête à l'API le temps que l'équipe comprennent le fonctionnement d'une API Graphql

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
