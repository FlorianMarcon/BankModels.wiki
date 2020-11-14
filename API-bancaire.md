# API Bancaire

Cette documentation à pour objectif de décrire et résumé les recherches sur les différentes API Bancaires.

## Crédit Agricole

### Informations

Outils nécessaires:
* Postman
* Curl

L'api est une api REST. Vous pouvez la retrouvez à cette [adresse](https://www.creditagricolestore.fr/castore-data-provider/docs/V1/rest.html).

Pour comprendre le fonctionnement des comptes bancaires et savoir où se situe quelles données la [page de présentation](https://www.creditagricolestore.fr/castore-data-provider/docs/V1/guide_utilisateur.html) est très intéressante.

![arborescence_compte](https://www.creditagricolestore.fr/castore-data-provider/docs/V1/guide_utilisateur_fichiers/arborescence_comptes.png)

### Créer une application

Il suffit de ce rendre sur le c[Credit Agricole Store](https://www.creditagricolestore.fr).

Pour accéder aux identififians 

### Accès

| Caisse régionale                | N° de Compte.  | Code personnel. |
|---------------------------------|----------------|-----------------|
| Caisse des développeurs         | 84789052012    | 123456          |
| Caisse des développeurs         | 84789052212    | 123456          |
| Caisse des développeurs         | 84789052412    | 123456          |
| Caisse des développeurs         | 84789052612    | 123456          |

### Authentification forte

[Authentification Forte](https://www.credit-agricole.fr/content/dam/assetsca/cr825/npc/documents/dsp2/DSP2-2020.pdf)


### PostMan 

Création d'une collection :
 - [ ] Authentification


# Fonctionalités offerte par les API bancaire

## Banque classique


### Crédit agricole

 - Visualisation de compte

Prise de contact avec la responsable du Secteur Inovation du Crédit agricole "Juliette Nigrelli" en Janvier 2021. Elle à partiellement essayé de nous aider mais depuis plus de nouvelle. Nous la relancons sans réponse.
De plus ils ne possèdent pas de support technique.

### La banque populaire du Sud

 - Visualisation de compte

Prise de contact avec "Gregory ROUCAYROL", Responsable du secteur innovation à montpellier pour la banque populaire du SUD. Nous avons pu le rencontrer lors des premières phases de brainstorming. Nous sommes resté en contact cet été puis nous l'avons relancer depuis Octobre. Nous avons eu une réponse pas plus.
[API](https://www.api.89c3.com/fr/)

## Banque en line

### Qonto

[API](https://api-doc.qonto.com/2.0/welcome) très pauvre qui ne permet uniquement:

 - Visualisation de compte

### Revolut

[API](https://developer.revolut.com)

### N26

[API](https://support.n26.com/en-eu/security/opening-banking-psd2/psd2-open-banking-for-third-party-providers)

## Service tiers

### Stripe

Stripe propose un service nommé [**Stripe Issuing**](https://stripe.com/fr-gb/issuing). Ce service permet de:
 - Créer ses propres cartes bancaire
 - Créer des budgets
 - Gérer les flux en direct

Nous sommes rentrés en contact avec eux en début d'année. Ils nous ont indiquès que le service serait disponible au cours de l'année en France.
Au cours de l'été nous les avons recontacté. Ils nous indiquent cette fois ci qu'ils nous tiendrons au courant quand le service arrivera en Europe.
Nous les avons à nouveau contacté au cours de Octobre Novembre et nous avons eu la même réponse.

### Paypal

 - Visualisation de dépenses
 -  Budgétisation

Ne permet pas:

 - de gérer les flux
 
## Emulation de carte sur le téléphone

[how does nfc payment work](https://fin.plaid.com/articles/how-does-nfc-payment-work/)


Apple n'authorise que apple Pay pour faire du paiement sans contact. [StackOverflow](https://stackoverflow.com/questions/61816769/does-ios-nfc-support-bank-card-reading)
