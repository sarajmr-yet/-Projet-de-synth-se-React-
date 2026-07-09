# React TP 4 - Projet de synthèse : To-Do List Interactive

##  Description

Ce projet a été réalisé dans le cadre du quatrième TP du module **Développement Front-End moderne avec React**.

L'objectif de ce TP est de consolider l'ensemble des notions étudiées lors des précédents travaux pratiques en développant une application complète de gestion de tâches (To-Do List).

L'application permet à l'utilisateur de :

- Ajouter une nouvelle tâche.
- Afficher la liste des tâches.
- Marquer une tâche comme terminée.
- Supprimer une tâche.
- Gérer dynamiquement les interactions grâce aux Hooks React.

---

#  Structure du projet

```
src/
│
├── components/
│   ├── TodoForm.js
│   ├── TodoItem.js
│   └── TodoList.js
│
├── App.js
├── index.js
└── App.css
```

---

#  Technologies utilisées

- React
- JavaScript (ES6)
- JSX
- React Hooks (useState)
- React Router DOM
- CSS3
- Node.js
- npm

---

#  Explication des composants

## App

Le composant **App** est le composant principal de l'application.

Il contient :

- la liste complète des tâches ;
- les fonctions permettant d'ajouter, modifier et supprimer une tâche ;
- les composants TodoForm et TodoList.

Le Hook `useState` est utilisé pour mémoriser la liste des tâches.

```jsx
const [taches, setTaches] = useState([]);
```

Toutes les modifications de la liste passent par ce composant.

---

## TodoForm

Le composant **TodoForm** est responsable de l'ajout d'une nouvelle tâche.

Il contient :

- un champ texte contrôlé ;
- un bouton d'ajout.

Le Hook `useState` permet de stocker le texte saisi par l'utilisateur.

```jsx
const [texte, setTexte] = useState('');
```

À chaque modification du champ, `onChange` met automatiquement à jour l'état.

Lors de la soumission du formulaire :

- le rechargement de la page est empêché grâce à `preventDefault()`;
- la nouvelle tâche est envoyée au composant parent via la fonction `ajouterTache()` ;
- le champ est ensuite vidé.

---

## TodoList

Le composant **TodoList** affiche l'ensemble des tâches.

Les données sont reçues depuis `App.js` grâce aux props.

```jsx
<TodoList
    taches={taches}
    changerEtat={changerEtat}
    supprimerTache={supprimerTache}
/>
```

La méthode `map()` est utilisée afin de créer automatiquement un composant `TodoItem` pour chaque tâche.

---

## TodoItem

Le composant **TodoItem** représente une seule tâche de la liste.

Chaque élément contient :

- une case à cocher ;
- le texte de la tâche ;
- un bouton de suppression.

Lorsque la case est cochée :

- la propriété `terminee` devient `true`;
- le texte est affiché barré grâce à la propriété CSS :

```jsx
textDecoration: "line-through"
```

Le bouton **X** permet de supprimer la tâche sélectionnée.

---

#  Gestion de l'état (useState)

Le Hook `useState` est utilisé afin de conserver les données de l'application.

Exemple :

```jsx
const [taches, setTaches] = useState([]);
```

Chaque tâche possède la structure suivante :

```jsx
{
    id: 1,
    texte: "Apprendre React",
    terminee: false
}
```

React met automatiquement à jour l'interface après chaque modification du tableau.

---

#  Ajout d'une tâche

Lorsqu'un utilisateur ajoute une nouvelle tâche :

1. Le texte est récupéré depuis le formulaire.
2. Une nouvelle tâche est créée.
3. Un identifiant unique est généré grâce à `Date.now()`.
4. La tâche est ajoutée au tableau.

```jsx
const nouvelleTache = {
    id: Date.now(),
    texte,
    terminee: false
};
```

Le tableau est ensuite mis à jour avec :

```jsx
setTaches([...taches, nouvelleTache]);
```

---

#  Modification d'une tâche

Le changement d'état d'une tâche est réalisé grâce à la méthode `map()`.

Chaque élément est parcouru.

Si son identifiant correspond :

```jsx
terminee: !t.terminee
```

inverse automatiquement son état.

Cette technique permet de conserver un tableau immuable.

---

#  Suppression d'une tâche

La suppression utilise la méthode `filter()`.

```jsx
setTaches(
    taches.filter((t) => t.id !== id)
);
```

Toutes les tâches sont conservées sauf celle dont l'identifiant correspond.

Cette approche respecte le principe d'immuabilité de React.

---

#  Communication entre composants

Les données circulent selon le principe du **flux unidirectionnel**.

Le composant **App** possède l'état principal.

Les composants enfants reçoivent uniquement :

- les données (props) ;
- les fonctions permettant de modifier ces données.

Exemple :

```jsx
<TodoForm ajouterTache={ajouterTache} />
```

Le composant enfant appelle ensuite cette fonction lorsque l'utilisateur ajoute une tâche.

---

# 📚 Concepts React étudiés

## Composants fonctionnels

L'application est divisée en plusieurs composants réutilisables.

Chaque composant possède une responsabilité bien définie.

---

## useState

Le Hook `useState` permet de gérer l'état local de l'application.

Toutes les interactions de l'utilisateur mettent à jour cet état.

---

## Props

Les props permettent de transmettre des données et des fonctions entre composants.

Elles facilitent la communication entre le composant parent et les composants enfants.

---

## map()

La méthode `map()` est utilisée afin d'afficher automatiquement la liste des tâches.

Chaque objet du tableau devient un composant `TodoItem`.

---

## filter()

La méthode `filter()` permet de supprimer une tâche sans modifier directement le tableau d'origine.

---

## Événements

Plusieurs événements React sont utilisés :

- `onClick`
- `onChange`
- `onSubmit`

Ils rendent l'application entièrement interactive.

---

#  Exécution du projet

Installer les dépendances :

```bash
npm install
```

Installer React Router :

```bash
npm install react-router-dom
```

Lancer le serveur de développement :

```bash
npm start
```

L'application est ensuite accessible à :

```
http://localhost:3000
```

---

#  Déploiement

Le projet peut être préparé pour la production avec :

```bash
npm run build
```

Le dossier `build/` peut ensuite être déployé sur :

- Netlify
- Vercel
- GitHub Pages

afin d'obtenir une application accessible en ligne.

---

#  Compétences acquises

À travers ce projet, j'ai appris à :

- développer une application React complète ;
- organiser une application en composants réutilisables ;
- gérer un état global avec `useState` ;
- créer des formulaires contrôlés ;
- manipuler des tableaux avec `map()` et `filter()` ;
- transmettre des données entre composants grâce aux props ;
- gérer les interactions utilisateur ;
- appliquer le principe du flux unidirectionnel des données ;
- préparer une application React pour le déploiement.

---



TP 4 – Projet de synthèse React : To-Do List Interactive.
