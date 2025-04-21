# 📚 Guide de la Bibliothèque `mcollecte-web-manager-lib`

Bienvenue dans la documentation officielle de `mcollecte-web-manager-lib` ! Cette bibliothèque TypeScript permet d'interagir avec l'API publique de Mcollecte pour construire des sites et applications dynamiques connectés à vos données.

---

## 🚀 Fonctionnalités principales

- 🔍 Récupération des **informations générales** du site.
- 🧩 Gestion des **blocs de contenu personnalisés**.
- 📰 Accès aux **catégories et articles de blog**.
- 🛒 Accès aux **produits** et **catégories de produits**.
- 📄 Consultation d’un blog via son **URL** (slug) avec suggestions associées.
- 💬 Envoi de **message de contact** via formulaire.
- ✅ Réponses **typées en TypeScript**.

---

## ⚙️ Installation

Utilisez npm ou yarn :

```bash
npm install mcollecte-web-manager-lib
# ou
yarn add mcollecte-web-manager-lib
```

---

## 🛠️ Configuration

```ts
import McollectWebManagerLib from 'mcollecte-web-manager-lib';

const cls = new McollectWebManagerLib({
  api_url: "http://localhost:2006",
  site_token: "29952c36-191d-405a-937d-cf31593123b7"
});
```

> 🔐 `api_url` est l’URL de votre backend API, et `site_token` est le jeton d’identification de votre site Web dans Mcollecte.

**Fichier `.env` recommandé :**

```env
URL_API=http://localhost:2006
SITE_TOKEN=29952c36-191d-405a-937d-cf31593123b7
```

---

## 📦 Exemples d'utilisation

### ✅ Infos du site

```ts
const siteInfos = await cls.getWebInfo();
```

---

### 📰 Blog & Catégories

```ts
const categories = await cls.getBlogsCategory();
const blogs = await cls.getBlogs();
const blogDetail = await cls.getBlogByUrl("slug-de-mon-article");
const blogsInCategory = await cls.getBlogsByCategory("id-de-categorie");
```

---

### 🛒 Produits & Catégories de produits

```ts
const produits = await cls.getProduits(); // Tous les produits disponibles
const produitDetail = await cls.getProduitBySlug("slug-du-produit"); // Détails par URL
const produitsCategorie = await cls.getProduitsByCategorie("id-de-categorie"); // Par catégorie
const categoriesProduits = await cls.getProduitsCategories(); // Liste des catégories
```

---

### 💬 Message de contact

```ts
await cls.createContactMessage({
  name: "Mon Nom",
  email: "mon.email@example.com",
  sujet: "Sujet de test",
  message: "Message à envoyer via le formulaire"
});
```

---

## 🧪 Types disponibles

- `ISiteInfos`
- `IBlogCategoryResponse`
- `BlogPost`
- `BlogApiResponse`
- `BlogByUrlResponse`
- `BlocItem`
- `BlocApiResponse`
- `CategoryDetail`
- `BlocText`
- `IContactMessage`
- `IProduct`
- `IProductCategory`

```ts
import { IProduct, IProductCategory } from "mcollecte-web-manager-lib";
```

---

## 👨‍💻 Auteur

Développé par **Willson Vulembere Antoine**, ingénieur informatique spécialisé en systèmes communautaires et backend.

- GitHub : [@willsonantoine](https://github.com/willsonantoine)
- Projet : [mcollecte-web-manager-lib](https://github.com/willsonantoine/mcollecte-web-manager-lib)

---

## 📄 Licence

MIT – Vous pouvez l’utiliser librement dans vos projets personnels ou commerciaux.  
[Lien vers la licence MIT](https://opensource.org/licenses/MIT)
