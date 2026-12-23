# Journal de la séance 1 : HTML, CSS et Bootstrap

|  |  |
| :---- | :---- |
| **Numéro ETU** | ETU002749 |
| **Nom et prénom** |ANDRIAMANJARY Ulrich Samsoudine  |
| **Date** | 12/23/2026 |
| **Durée réelle** | 2h 15 min |
| **Dépôt public** | https://github.com/Andriamanjary/m1-pret-materiel |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md` |
| **Dernier commit** | 12/23/2026 |

---

## 1\. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence | 1 | 2 | 3 | 4 |
| :---- | :---- | :---- | :---- | :---- |
| Structure d'une page HTML | ☐ | ☐ | ☒ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☒ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☒ | ☐ |
| Grille Bootstrap | ☐ | ☒ | ☐ | ☐ |
| Tests responsive | ☐ | ☒ | ☐ | ☐ |

---

## 2\. Journal des étapes

Une ligne par étape, remplie pendant le travail.

| Heure | Partie | Actions réalisées | Difficulté rencontrée | Solution trouvée |
| :---- | :---- | :---- | :---- | :---- |
| 00h22min| 1 | Partie 3 : Bootstrap | Intégration du CDN Bootstrap 5.3 dans les pages, mise en place de la navbar responsive, du tableau (table-striped), des pastilles (badge) et alignement des dates (row + col-md-6). | Le menu mobile ne se dépliait pas au clic et les classes .dot / .text-orange n'existaient pas par défaut. |Ajout du script bootstrap.bundle.min.js avant </body> et définition des deux règles dans style.css avec justification.|
|  | 2 |  |  |  |
|  | 3 |  |  |  |
|  | 4 |  |  |  |
|  | 5 |  |  |  |
|  | 6 |  |  |  |

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse : le meta viewport sert a adapter la largeur de la page a la largeur reele de l'ecran avec un zoom 100% car sans elle le telephone simule un ecran d'ordinateur dezoomer et empeche la responsive de fonctionner.
Cela permet de distinguer structurellement l'en-tete des colonnes thead des lignes de donnees tbody.

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse :id sert uniquement cote navigateur (front-end) : il identifie de façon unique un element dans la page pour le relier e son label, le styliser en CSS ou le manipuler en javaScript.
 name sert cote serveur (back-end) : c'est la cle (le nom de la variable) sous laquelle la valeur saisie par utilisateur est envoyee lors de la soumission du formulaire.

C'est l'attribut name qui servira a PHP.
**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse :
La navigation se replie en dessous de 520 px. Ce seuil ne vient pas d'une classe Bootstrap : la classe navbar-expand-* a été retirée et remplacée par la media query @media (min-width: 520px) de style.css, pour garder le même seuil que la page d'accueil.
---

## 3\. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1

- **Partie / niveau** :  
- **Essai seul avant le prompt** (durée, résultat) :  
- **Prompt envoyé** :  
- **Réponse retenue** (résumé) :  
- **Réponse rejetée ou modifiée**, avec la raison :  
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) :  
- **Apprentissage** (une phrase, avec vos mots) :

### Échange n° 2

- **Partie / niveau** :  
- **Essai seul avant le prompt** :  
- **Prompt envoyé** :  
- **Réponse retenue** :  
- **Réponse rejetée ou modifiée** :  
- **Vérification effectuée** :  
- **Apprentissage** :

*(Dupliquez le bloc autant de fois que nécessaire.)*

---

## 4\. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
| :---- | :---- | :---- | :---- |
|L'icône burger reste visible sur grand écran  |La règle de base .navbar-theme .navbar-toggler { display: flex } était écrite après la media query qui la cache. À spécificité égale, la dernière règle gagne.  | Déplacer la media query @media (min-width: 520px) après les règles de base de la navbar | Toujours écrire les media queries après les règles qu'elles modifient (mobile first) |

---

## 5\. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) :  
- **Démarche suivie** :  
- **Résultat** (captures dans `journal/seance-01/captures/`) :  
- **Limites constatées** :

Pour le défi C (Tailwind), complétez la comparaison :

| Critère | Bootstrap | Tailwind |
| :---- | :---- | :---- |
| Nombre de classes sur la page liste |  |  |
| Lisibilité du HTML |  |  |
| Rapidité pour obtenir un premier résultat |  |  |
| Liberté de personnalisation |  |  |

---

## 6\. Auto-évaluation finale (sans IA, de mémoire)

**1\. Quatre balises sémantiques de structure et leur rôle**
 section : Regroupe un bloc thematique de contenu dans la page (par exemple la zone des statistiques ou l'historique des prets).
article : Represente un contenu autonome qui a du sens tout seul (par exemple la fiche detail d'un equipement).
 aside : Contient des informations complementaires ou secondaires a cote du contenu principal (par exemple une barre de filtres ou les regles de pret).
datalist : Definit une liste d'options predefinies pour proposer une saisie semi-automatique dans un champ input.


**2\. Pourquoi associer `label` et champ avec `for` et `id` ?**
Ergonomie : En cliquant sur le texte du label, le curseur se place directement dans le champ associe  pratique sur mobile.
Accessibilite : Les lecteurs d'ecran lisent a voix haute le nom du champ pour les personnes malvoyantes.

**3\. Effet de `col-md-6` à 500 px, puis à 900 px**
Le seuil md de Bootstrap demarre a 768 px :
A 500 px (sous le seuil) : Le bloc prend 100 % de la largeur (les elements s'empilent l'un sous l'autre).
A 900 px (au-dessus du seuil) : Le bloc prend 50 % de la largeur (6 colonnes sur 12, deux blocs se placent cote a cote).

**4\. Différence entre `container` et `container-fluid`**
container : Centre le contenu au milieu avec une largeur maximale fixe (laisse des marges sur les cotes sur grand ecran).
container-fluid : Etire le contenu sur 100 % de la largeur de l'ecran, peu importe la taille de la fenetre.

**5\. Priorité entre `style.css` et Bootstrap pour une même propriété**
C'est style.css qui l'emporte, a condition d'etre charge apres le fichier de Bootstrap dans le head. En CSS, la derniere regle lue par le navigateur ecrase la precedente.

**6\. Intérêt et coût d'un framework CSS**
Interet : Gagner du temps grace a des composants prets a l'emploi (grille, boutons, menu) et avoir un affichage responsive coherent partout.
Cout : Alourdir la page avec du code CSS/JS dont on n'utilise qu'une petite partie, devoir apprendre les noms de classes, et obtenir un design assez standard.

---

## 7\. Bilan

- **Une notion maintenant claire** :la cascade CSS. À spécificité égale, la règle écrite en dernier gagne, et une media query n'ajoute aucune priorité. C'est pour ça que style.css est chargé après Bootstrap.  
- **Une notion encore floue** :  
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) :  
- **Part du travail assistée par l'IA** (estimation en %) :  20% pour le connaisance surtout
- **Question à poser en début de séance 2** :

### Niveau perçu après la séance

| Compétence | 1 | 2 | 3 | 4 |
| :---- | :---- | :---- | :---- | :---- |
| Structure d'une page HTML | ☐ | ☐ | ☐ | ☒ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☒ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☒ | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☐ | ☒ |
| Tests responsive | ☐ | ☐ | ☐ | ☒ |

---

## 8\. Liste de contrôle avant rendu

- [ ] Pages validées sans erreur  
- [ ] Numéro ETU renseigné en tête de journal  
- [ ] Journal placé dans `journal/seance-01/` du dépôt public  
- [ ] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`  
- [ ] Sources placées dans `seance-01/`, commits poussés  
- [ ] Tag `seance-01` créé et poussé