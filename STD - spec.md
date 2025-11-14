# ODDO BHF - Mobile Application – ASTD | Account Security Transaction Details

---

**JIRA EPIC**: [To be completed]  
**JIRA User Story**: [To be completed]  
**JIRA Xray**: [To be completed]  
**Version de l'app**: [To be completed]

---

## Definition

En tant qu'utilisateur de l'application mobile PWM  
Je veux consulter les détails complets d'une transaction de titres  
Afin de visualiser toutes les informations détaillées relatives à cette opération (montants brut/net, devise de règlement, référence d'opération, etc.)

---

## Introduction

Cette fonctionnalité permet aux utilisateurs de visualiser le détail complet d'une transaction de titres en cliquant sur une ligne de la liste des transactions (AST - Account Security Transactions).

L'écran affiche :
- Les informations générales de la transaction (titre, date, montant principal)
- Les détails de la transaction en Euro (montant brut et net)
- Les détails dans la devise de règlement (si différente de l'Euro)
- Les informations complémentaires (ID opération, compte de paiement, prix du titre, place de cotation)
- Un bouton pour télécharger le relevé PDF de la transaction

**🆕 Notes importantes :**
- L'accès à cet écran se fait depuis la liste AST 📋 (référence ASTD-1)
- La section "Settlement currency" est conditionnelle 📋 (référence ASTD-2)
- Les champs "Stock price" et "Place cotation" sont en attente de clarification technique 📋 (référence ASTD-3, ASTD-4)

---

## Description fonctionnelle

### Navigation et accès
L'utilisateur accède à l'écran de détails de transaction depuis **AST - Account Security Transactions** 📱 (AST-SCR-1) en cliquant sur une cellule de type **AST-VAL-Title** dans la liste des transactions.

Au chargement de l'écran, un **loader infini** 📋 (référence ASTD-5) est affiché pendant la récupération des données via le webservice FindAccountsMouvements.

### Header de l'écran 📱 (ASTD-SCR-1)

Le header affiche :
- **Bouton retour** (icône "<") en haut à gauche : retourne à la liste AST 📋 (référence ASTD-6)
- **Titre de la transaction** : affiche le champ "Title" du webservice 📋 (référence ASTD-7)
- **Date de transaction** : affiche la date du champ "traitement" au format DD/MM/YYYY 📋 (référence ASTD-8)
- **Montant principal** : affiche le montant net (champ "net_Euro") avec le symbole € après le montant 📋 (référence ASTD-9)

### Section "Euro transaction details" 📱 (ASTD-SCR-2)

Cette section affiche systématiquement :
- **Label section** : 🌍 "Euro transaction details" (ASTD-LBL-001)
- **Gross amount** : 
  - Label : 🌍 "Gross amount" (ASTD-LBL-002)
  - Valeur : champ "brut" du webservice, formaté avec le symbole € après 📋 (référence ASTD-10)
- **Net amount** :
  - Label : 🌍 "Net amount" (ASTD-LBL-003)
  - Valeur : champ "net_Euro" du webservice, formaté avec le symbole € après 📋 (référence ASTD-11)

### Section "Settlement currency" 📱 (ASTD-SCR-3)

Cette section s'affiche **uniquement si la devise de règlement n'est pas EUR** 📋 (référence ASTD-2) :
- **Label section** : 🌍 "Settlement currency" (ASTD-LBL-004)
- **Gross amount** :
  - Label : 🌍 "Gross amount" (ASTD-LBL-005)
  - Valeur : champ "grossAmountInSettlementCurrency" du webservice, formaté avec le symbole de devise avant le montant 📋 (référence ASTD-12)
- **Net amount** :
  - Label : 🌍 "Net amount" (ASTD-LBL-006)
  - Valeur : champ "mntDevise" du webservice, formaté avec le symbole de devise avant le montant 📋 (référence ASTD-13)

### Section "General Information" 📱 (ASTD-SCR-4)

Cette section affiche :
- **Label section** : 🌍 "General Information" (ASTD-LBL-007)
- **Operation ID** :
  - Label : 🌍 "Operation ID" (ASTD-LBL-008)
  - Valeur : champ "operationRef" du webservice 📋 (référence ASTD-14)
- **Payment Account** :
  - Label : 🌍 "Payment Account" (ASTD-LBL-009)
  - Valeur : champ "paymentAccount" du webservice 📋 (référence ASTD-15)
- **Stock price** :
  - Label : 🌍 "Stock price" (ASTD-LBL-010)
  - Valeur : À déterminer avec les développeurs 📋 (référence ASTD-3)
- **Place cotation** :
  - Label : 🌍 "Place cotation" (ASTD-LBL-011)
  - Valeur : À déterminer avec les développeurs 📋 (référence ASTD-4)

### Bouton "Download Statement" 📱 (ASTD-SCR-5)

En bas de l'écran, un bouton 🌍 "Download Statement" (ASTD-LBL-012) permet de télécharger le relevé PDF de la transaction 📋 (référence ASTD-16).

Au clic sur ce bouton :
- Appel du webservice `getPDF` (déjà spécifié dans le projet) 📋 (référence ASTD-17)
- Affichage d'un loader pendant le téléchargement 📋 (référence ASTD-18)
- Téléchargement et ouverture du fichier PDF 📋 (référence ASTD-19)

### Cas d'erreur

En cas d'échec du chargement des données, afficher l'**empty view par défaut du projet** ⚠️ (FE-ASTD-001) avec possibilité de réessayer 📋 (référence ASTD-20).

### Comportement responsive

L'écran s'adapte aux différentes tailles d'écran (mobile/tablette/desktop) en conservant la même structure verticale 📋 (référence ASTD-21).

---

## Légende des références :
- 📱 **Ecrans** : référence aux écrans FIGMA (ASTD-SCR-Y)  
- 🌍 **Translations** : référence aux libellés à traduire (ASTD-LBL-YYY)
- ⚠️ **Error cases** : référence aux erreurs (FE-ASTD-XXX / SV-ASTD-XXX) pour les cas d'échec
- 📋 **Business rules** : référence aux règles de gestion (ASTD-Y)

---

## Règles de gestion

| ID règle | Contenu de la règle |
|----------|---------------------|
| ASTD-1 | L'écran de détails est accessible uniquement depuis la liste AST en cliquant sur une cellule AST-VAL-Title |
| ASTD-2 | La section "Settlement currency" s'affiche uniquement si la devise de règlement est différente de EUR. La détection se fait via la comparaison entre la devise du champ "mntDevise" et EUR |
| ASTD-3 | Le champ "Stock price" doit afficher le prix du titre au moment de la transaction. La source de donnée exacte doit être déterminée avec les développeurs (To be completed by developer) |
| ASTD-4 | Le champ "Place cotation" doit afficher la place de cotation du titre. La source de donnée exacte doit être déterminée avec les développeurs (To be completed by developer) |
| ASTD-5 | Pendant le chargement des données, l'écran affiche le loader infini déjà existant dans le projet |
| ASTD-6 | Le bouton retour en haut à gauche de l'écran ramène l'utilisateur à la liste AST - Account Security Transactions |
| ASTD-7 | Le titre affiché dans le header provient du champ "Title" retourné par le webservice FindAccountsMouvements |
| ASTD-8 | La date affichée dans le header correspond au champ "traitement" du webservice, formatée au format DD/MM/YYYY selon la locale de l'utilisateur |
| ASTD-9 | Le montant principal affiché dans le header correspond au montant net (champ "net_Euro") de la transaction |
| ASTD-10 | Le "Gross amount" de la section Euro transaction details provient du champ "brut" du webservice FindAccountsMouvements |
| ASTD-11 | Le "Net amount" de la section Euro transaction details provient du champ "net_Euro" du webservice FindAccountsMouvements |
| ASTD-12 | Le "Gross amount" de la section Settlement currency provient du champ "grossAmountInSettlementCurrency" du webservice FindAccountsMouvements |
| ASTD-13 | Le "Net amount" de la section Settlement currency provient du champ "mntDevise" du webservice FindAccountsMouvements |
| ASTD-14 | L'"Operation ID" provient du champ "operationRef" du webservice FindAccountsMouvements |
| ASTD-15 | Le "Payment Account" provient du champ "paymentAccount" du webservice FindAccountsMouvements |
| ASTD-16 | Le bouton "Download Statement" déclenche le téléchargement du relevé PDF de la transaction sélectionnée |
| ASTD-17 | Le téléchargement du PDF utilise le webservice getPDF déjà spécifié dans le projet |
| ASTD-18 | Pendant le téléchargement du PDF, un loader est affiché pour indiquer le traitement en cours |
| ASTD-19 | Une fois le PDF téléchargé, il s'ouvre automatiquement dans le visualiseur PDF natif de l'appareil |
| ASTD-20 | En cas d'échec du chargement des détails de la transaction, l'empty view par défaut du projet est affichée avec un bouton "Réessayer" permettant de relancer l'appel au webservice |
| ASTD-21 | L'écran s'adapte aux différentes tailles d'écran (smartphone, tablette, desktop) en conservant la disposition verticale des sections |
| ASTD-22 | Les montants négatifs sont affichés avec le signe "-" devant le montant |
| ASTD-23 | Pour les montants en Euros (€), le symbole de devise est positionné après le montant (ex: -98,42 €) |
| ASTD-24 | Pour les montants dans une autre devise que l'Euro, le symbole de devise est positionné avant le montant (ex: -98,00 CHF) |

### Questions ouvertes pour discussion avec les développeurs :
- Source exacte pour le champ "Stock price"
- Source exacte pour le champ "Place cotation"
- Gestion de la mise en cache des détails de transaction déjà consultés

---

## Feature Flipping

| ID | Clé | Description | Impact si activé | Impact si désactivé | Impact si masqué |
|----|-----|-------------|------------------|---------------------|------------------|
| ASTD-FFL-1 | To be completed by developer | Active/désactive l'affichage de la section Settlement currency | La section Settlement currency s'affiche si devise ≠ EUR | La section Settlement currency n'est jamais affichée | La section Settlement currency est masquée |
| ASTD-FFL-2 | To be completed by developer | Active/désactive le bouton Download Statement | Le bouton de téléchargement PDF est visible et fonctionnel | Le bouton n'est pas affiché | Le bouton est masqué |

---

## Hooks

| ID | Clé | Description |
|----|-----|-------------|
| ASTD-HOK-1 | To be completed by developer | Hook permettant d'ajouter des traitements personnalisés après le chargement des détails de la transaction |
| ASTD-HOK-2 | To be completed by developer | Hook permettant d'ajouter des traitements personnalisés avant le téléchargement du PDF |

---

## Configuration

| ID | Clé | Description |
|----|-----|-------------|
| ASTD-CON-1 | To be completed by developer | Permet de configurer le format d'affichage des montants (nombre de décimales) |
| ASTD-CON-2 | To be completed by developer | Permet de configurer les devises pour lesquelles le symbole est placé avant le montant |

---

## Droits

Tous les utilisateurs ayant accès à la fonctionnalité AST - Account Security Transactions ont accès à l'écran de détails des transactions.

Aucun droit spécifique supplémentaire n'est requis.

---

## Surcharges

Aucune surcharge spécifique n'est prévue pour cette fonctionnalité.

---

## Accessibilité

**Référence** : https://confluence.worldline-solutions.com/display/OBMAPP

L'implémentation doit suivre les guidelines RGAA pour assurer l'accessibilité des sections d'information, des boutons d'action et des éléments de navigation. Les détails spécifiques peuvent être discutés entre le PO et les développeurs lors de l'implémentation.

Éléments principaux concernés :
- Bouton de retour (navigation)
- Sections d'information (lecture d'écran)
- Bouton "Download Statement" (action)
- Messages d'erreur et empty view (feedback)

---

## Gestion des exceptions et cas limites

### Erreurs Front-End (FE)

| Type d'erreur | Cas d'usage | Référence erreur | Message | Comportement |
|---------------|-------------|------------------|---------|--------------|
| Chargement des détails | Échec de récupération des détails de la transaction depuis le webservice | FE-ASTD-001 | Affichage de l'empty view par défaut du projet | L'utilisateur reste sur l'écran avec possibilité de réessayer |
| Téléchargement PDF | Échec du téléchargement du relevé PDF | FE-ASTD-002 | 🌍 (ASTD-LBL-ERR-001) | Un message d'erreur s'affiche et le loader disparaît |
| Données manquantes | Certains champs obligatoires sont absents dans la réponse du webservice | FE-ASTD-003 | Les champs manquants affichent "-" ou "N/A" | L'écran s'affiche avec les données disponibles |

### Erreurs Serveur (SV)

| Type d'erreur | Cas d'usage | Référence erreur | Message | Comportement |
|---------------|-------------|------------------|---------|--------------|
| Erreur technique | Erreur technique générique lors de l'appel au webservice | SV-001 | 🌍 (GLOBAL-LBL-ERR-001) | Affichage de l'empty view avec possibilité de réessayer |
| Timeout | Timeout lors de l'appel au webservice FindAccountsMouvements | SV-ASTD-001 | 🌍 (ASTD-LBL-ERR-002) | Affichage de l'empty view avec possibilité de réessayer |
| Transaction non trouvée | La transaction demandée n'existe plus ou n'est plus accessible | SV-ASTD-002 | 🌍 (ASTD-LBL-ERR-003) | Retour automatique à la liste AST avec affichage d'un toast message |

---

## Tests

**Préfixe écran** : ASTD_

*Note : Cette liste est indicative et peut être discutée avec le PO ou les testeurs.*

| Élément à taguer | Type | Description |
|------------------|------|-------------|
| Page principale | CONTAINER | Affichage de la page de détails |
| Bouton retour | BTN | Retour à la liste AST |
| Titre transaction | TEXT | Titre de la transaction |
| Date transaction | TEXT | Date de la transaction |
| Montant principal | TEXT | Montant net principal |
| Section Euro details | CONTAINER | Section détails Euro |
| Euro gross amount | TEXT | Montant brut Euro |
| Euro net amount | TEXT | Montant net Euro |
| Section Settlement currency | CONTAINER | Section devise de règlement (conditionnelle) |
| Settlement gross amount | TEXT | Montant brut devise règlement |
| Settlement net amount | TEXT | Montant net devise règlement |
| Section General info | CONTAINER | Section informations générales |
| Operation ID | TEXT | ID de l'opération |
| Payment account | TEXT | Compte de paiement |
| Stock price | TEXT | Prix du titre |
| Place cotation | TEXT | Place de cotation |
| Bouton download | BTN | Télécharger le relevé PDF |
| Loader | INDICATOR | Chargement des données |
| Empty view | CONTAINER | Vue vide en cas d'erreur |
| Toast error | MSG | Message d'erreur toast |

---

## Labels

### Modules

| Élément | FR | EN | DE |
|---------|----|----|-----|
| Titre de l'écran | Détails de la transaction | Transaction details | <span style="color:red">A déterminer</span> |

### Navigation

| Élément | FR | EN | DE |
|---------|----|----|-----|
| Bouton retour | Retour | Back | <span style="color:red">A déterminer</span> |

### Sections

| Élément | FR | EN | DE |
|---------|----|----|-----|
| Section Euro transaction details | Détails de la transaction en Euro | Euro transaction details | <span style="color:red">A déterminer</span> |
| Section Settlement currency | Devise de règlement | Settlement currency | <span style="color:red">A déterminer</span> |
| Section General Information | Informations générales | General Information | <span style="color:red">A déterminer</span> |

### Champs de données

| Élément | FR | EN | DE |
|---------|----|----|-----|
| Gross amount | Montant brut | Gross amount | <span style="color:red">A déterminer</span> |
| Net amount | Montant net | Net amount | <span style="color:red">A déterminer</span> |
| Operation ID | ID d'opération | Operation ID | <span style="color:red">A déterminer</span> |
| Payment Account | Compte de paiement | Payment Account | <span style="color:red">A déterminer</span> |
| Stock price | Prix du titre | Stock price | <span style="color:red">A déterminer</span> |
| Place cotation | Place de cotation | Place cotation | <span style="color:red">A déterminer</span> |

### Actions

| Élément | FR | EN | DE |
|---------|----|----|-----|
| Bouton Download Statement | Télécharger le relevé | Download Statement | <span style="color:red">A déterminer</span> |
| Bouton Réessayer | Réessayer | Retry | <span style="color:red">A déterminer</span> |

### Messages d'erreur

| Élément | FR | EN | DE |
|---------|----|----|-----|
| ASTD-LBL-ERR-001 : Erreur téléchargement PDF | Le téléchargement du relevé a échoué. Veuillez réessayer. | The statement download failed. Please try again. | <span style="color:red">A déterminer</span> |
| ASTD-LBL-ERR-002 : Timeout serveur | Le serveur met trop de temps à répondre. Veuillez réessayer. | The server is taking too long to respond. Please try again. | <span style="color:red">A déterminer</span> |
| ASTD-LBL-ERR-003 : Transaction non trouvée | Cette transaction n'est plus disponible. | This transaction is no longer available. | <span style="color:red">A déterminer</span> |
| GLOBAL-LBL-ERR-001 : Erreur technique générique | Une erreur technique s'est produite. Veuillez réessayer ultérieurement. | A technical error occurred. Please try again later. | <span style="color:red">A déterminer</span> |

### Messages de vocalisation (Accessibilité)

| Élément | FR | EN | DE |
|---------|----|----|-----|
| Bouton retour (aria-label) | Retourner à la liste des transactions | Return to transactions list | <span style="color:red">A déterminer</span> |
| Bouton download (aria-label) | Télécharger le relevé de cette transaction | Download this transaction statement | <span style="color:red">A déterminer</span> |
| Section Euro details (aria-label) | Détails de la transaction en Euro | Euro transaction details | <span style="color:red">A déterminer</span> |
| Section Settlement (aria-label) | Détails dans la devise de règlement | Settlement currency details | <span style="color:red">A déterminer</span> |
| Section General info (aria-label) | Informations générales de la transaction | General transaction information | <span style="color:red">A déterminer</span> |

---

## Mapping des champs

### Champs du webservice FindAccountsMouvements

| Champ UI | Champ webservice | Type | Format | Exemple |
|----------|------------------|------|--------|---------|
| Titre (Header) | Title | String | Texte brut | "SAINT GOBAIN SA" |
| Date (Header) | traitement | Date | DD/MM/YYYY | "10/02/2025" |
| Montant principal (Header) | net_Euro | Decimal | Format monétaire avec € après | "€ 5 560,60" ou "-98,42 €" |
| Euro Gross amount | brut | Decimal | Format monétaire avec € après | "-98,89 €" |
| Euro Net amount | net_Euro | Decimal | Format monétaire avec € après | "-98,42 €" |
| Settlement Gross amount | grossAmountInSettlementCurrency | Decimal | Format monétaire avec devise avant | "CHF -98,23" |
| Settlement Net amount | mntDevise | Decimal | Format monétaire avec devise avant | "CHF -98,00" |
| Operation ID | operationRef | String | Texte brut | "ODOENESLB3006962216" |
| Payment Account | paymentAccount | String | Texte brut | "458500000170200000001" |
| Stock price | **À déterminer** | Decimal | Format monétaire | "152,38 €" |
| Place cotation | **À déterminer** | String | Texte brut | "BHF0010-26186213" |

### Règles de formatage des montants

| Condition | Format | Exemple |
|-----------|--------|---------|
| Montant en Euro positif | [montant] € | "5 560,60 €" |
| Montant en Euro négatif | -[montant] € | "-98,42 €" |
| Montant autre devise positif | [CODE_DEVISE] [montant] | "CHF 98,23" |
| Montant autre devise négatif | [CODE_DEVISE] -[montant] | "CHF -98,00" |

---

## Plan de taggage

| Position | Nom d'écran | Tag d'écran | Tag d'événement |
|----------|-------------|-------------|-----------------|
| Écran principal | Account Security Transaction Details | ASTD_SCREEN_MAIN | screen_view_astd_details |
| Navigation | Clic sur bouton retour | - | click_astd_back_button |
| Action | Clic sur Download Statement | - | click_astd_download_pdf |
| Action | Téléchargement PDF réussi | - | success_astd_pdf_download |
| Erreur | Échec chargement détails | - | error_astd_load_details |
| Erreur | Échec téléchargement PDF | - | error_astd_pdf_download |

---

**Fin de la spécification ASTD - Account Security Transaction Details**

---
