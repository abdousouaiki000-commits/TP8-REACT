# 📘 TP React – Consommer une API avec Fetch et Axios

## 🧾 Description du projet

Ce projet React a pour objectif d’apprendre à **consommer une API REST** en utilisant deux méthodes différentes :

* `fetch()` (API native JavaScript)
* `axios` (bibliothèque externe)

L’application affiche :

* une liste d’articles (posts) avec **fetch**
* une liste d’utilisateurs avec **axios**

---

## 🎯 Objectifs pédagogiques

À travers ce TP, vous allez comprendre :

* Comment utiliser `useState` pour gérer les données
* Comment utiliser `useEffect` pour appeler une API
* La gestion des états :

  * chargement (`loading`)
  * erreur (`error`)
* La différence entre **fetch** et **axios**
* Comment afficher des données dynamiques dans React

---

## 🗂️ Structure du projet

```
src/
│
├── App.js
├── FetchData.js
├── AxiosData.js
├── index.js
└── ...
```

---

## ⚙️ Installation et exécution

### 1. Installer les dépendances

```bash
npm install
```

### 2. Installer Axios

```bash
npm install axios
```

### 3. Lancer le projet

```bash
npm start
```

---

## 🔹 Composant 1 : FetchData.js

### 📌 Description

Ce composant utilise `fetch()` pour récupérer des articles depuis une API.

### 🔗 API utilisée

https://jsonplaceholder.typicode.com/posts

### ⚙️ Fonctionnement

* Appel API avec `fetch`
* Vérification de la réponse (`response.ok`)
* Conversion en JSON
* Gestion des erreurs
* Affichage des 5 premiers articles

### 💡 Code simplifié

```jsx
useEffect(() => {
  fetch('https://jsonplaceholder.typicode.com/posts')
    .then(res => res.json())
    .then(data => setPosts(data))
}, []);
```

---

## 🔹 Composant 2 : AxiosData.js

### 📌 Description

Ce composant utilise `axios` pour récupérer des utilisateurs.

### 🔗 API utilisée

https://jsonplaceholder.typicode.com/users

### ⚙️ Fonctionnement

* Appel API avec `axios.get`
* Accès direct aux données (`response.data`)
* Gestion du chargement et des erreurs
* Affichage des utilisateurs (nom + email)

### 💡 Code simplifié

```jsx
useEffect(() => {
  axios.get(url)
    .then(res => setUsers(res.data))
}, []);
```

---

## 🔹 Composant principal : App.js

### 📌 Description

Ce composant affiche les deux parties du TP :

```jsx
<FetchData />
<AxiosData />
```

### 🖥️ Résultat attendu

* Titre du TP
* Liste de 5 articles
* Liste des utilisateurs
![alt text](<Screenshot 2026-03-24 012123.png>)

---

## ⚠️ Gestion des états

Chaque composant gère 3 états :

### ⏳ Loading

```jsx
if (loading) return <p>Chargement en cours...</p>;
```

### ❌ Error

```jsx
if (error) return <p>Erreur : {error}</p>;
```

### ✅ Succès

Affichage des données avec `.map()`

---

## 🔍 Différence entre Fetch et Axios

| Critère        | Fetch                 | Axios                 |
| -------------- | --------------------- | --------------------- |
| Installation   | ❌ Non                 | ✅ Oui (`npm install`) |
| JSON           | Manuel (`res.json()`) | Automatique           |
| Gestion erreur | Manuelle              | Automatique           |
| Simplicité     | Moyenne               | Facile                |

---

## 🧠 Conclusion

Ce TP montre deux façons essentielles de consommer une API dans React :

* `fetch` → méthode native, plus basique
* `axios` → plus simple et plus puissant

👉 En pratique, **axios est souvent préféré** pour sa simplicité.

---

## ✅ Améliorations possibles

* Ajouter un bouton de rechargement
* Ajouter un spinner de chargement
* Styliser avec CSS
* Ajouter une recherche ou un filtre

---

## 👨‍💻 Auteur
abderrahmane souaiki

TP réalisé dans le cadre de l’apprentissage de React.

---
