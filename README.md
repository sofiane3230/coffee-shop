# Coffee Shop

Site vitrine pour un café artisanal — landing page éditoriale présentant le menu, l'histoire de la maison, le programme de fidélité et les points de vente.

## Stack

- [Astro 5](https://astro.build/) — framework
- [Tailwind CSS 4](https://tailwindcss.com/) — styles
- Polices et images optimisées côté build

## Démarrage

```bash
npm install
npm run dev
```

Le site est servi sur `http://localhost:4321`.

## Scripts

| Commande           | Description                          |
| ------------------ | ------------------------------------ |
| `npm run dev`      | Serveur de développement avec HMR    |
| `npm run build`    | Build de production dans `dist/`     |
| `npm run preview`  | Prévisualise le build localement     |

## Structure

```
src/
├── components/   Header, Hero, Menu, Story, Loyalty, Locations, Footer
├── layouts/      Layout global
├── pages/        Routes (index.astro)
└── styles/       global.css
public/
└── images/       Photos produits et ambiance
```
