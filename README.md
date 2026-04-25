# Météo App

Une application météo moderne et responsive construite avec Nuxt 3, affichant les informations météo en temps réel pour n'importe quelle ville dans le monde.

## 🌟 Fonctionnalités

- **Recherche de ville** : Trouvez la météo de n'importe quelle ville
- **Affichage détaillé** : Température, humidité, vent, indice UV et plus
- **Design moderne** : Interface élégante avec animations et transitions
- **Responsive** : Adaptée aux mobiles, tablettes et desktops
- **Temps réel** : Données météo actualisées via WeatherAPI

## 🛠️ Stack Technique

- **Framework** : [Nuxt 3](https://nuxt.com/) - Vue.js Meta Framework
- **Styling** : [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS
- **API** : [WeatherAPI](https://www.weatherapi.com/) - Données météo
- **Icons** : [Bootstrap Icons](https://icons.getbootstrap.com/)
- **Language** : TypeScript

## 📦 Installation

1. Clonez le repository :

```bash
git clone https://github.com/OrssiMp/NuxtMeteoApp.git
cd NuxtMeteoApp
```

2. Installez les dépendances :

```bash
npm install
```

3. Configurez votre clé API WeatherAPI :
   - Créez un compte sur [WeatherAPI](https://www.weatherapi.com/)
   - Copiez votre clé API
   - Créez un fichier `.env` à la racine du projet :
   ```
   WEATHER_API_KEY=votre_clé_api_ici
   ```

## 🚀 Démarrage

Lancez le serveur de développement :

```bash
npm run dev
```

L'application sera disponible sur `http://localhost:3000`

## 🏗️ Structure du Projet

```
├── app/
│   ├── components/
│   │   ├── Header.vue          # Barre de navigation
│   │   ├── SearchBar.vue       # Barre de recherche avec variantes (sm, md, lg)
│   │   ├── WeatherCard.vue     # Carte météo détaillée
│   │   └── Icon.vue            # Composant d'icône
│   ├── pages/
│   │   ├── index.vue           # Page d'accueil
│   │   └── [pages].vue         # Page dynamique pour les routes
│   ├── layouts/
│   │   └── default.vue         # Layout par défaut
│   └── app.vue                 # Composant racine
├── public/                     # Fichiers statiques
├── nuxt.config.ts              # Configuration Nuxt
├── package.json                # Dépendances
└── README.md                   # Documentation
```

## 🎨 Composants

### SearchBar

Barre de recherche avec 3 variantes de taille :

- `sm` : Petite taille
- `md` : Taille moyenne (défaut)
- `lg` : Grande taille

```vue
<SearchBar v-model="city" variant="lg" @change="search" />
```

### WeatherCard

Carte météo complète affichant :

- Ville et pays
- Température actuelle et ressenti
- Conditions météo avec icône
- Humidité, vent, indice UV
- Pression et visibilité
- Heure de dernière mise à jour

## 🔧 Configuration

### Variables d'environnement

Créez un fichier `.env` avec :

```
WEATHER_API_KEY=votre_clé_api_weatherapi
```

### Configuration Nuxt

La configuration dans `nuxt.config.ts` :

```typescript
runtimeConfig: {
  public: {
    apiKey: process.env.WEATHER_API_KEY || "";
  }
}
```

## 📱 Responsive Design

L'application est optimisée pour :

- **Mobile** : Vue adaptative avec éléments empilés
- **Tablette** : Mise en page intermédiaire
- **Desktop** : Expérience complète avec tous les éléments

## 🌐 API WeatherAPI

L'application utilise l'API WeatherAPI pour récupérer :

- Température actuelle
- Conditions météo
- Humidité et vent
- Indice UV
- Pression atmosphérique
- Visibilité

## 🤝 Contribuer

1. Fork le projet
2. Créez une branche (`git checkout -b feature/amazing-feature`)
3. Commitez vos changements (`git commit -m 'Add amazing feature'`)
4. Pushez vers la branche (`git push origin feature/amazing-feature`)
5. Ouvrez une Pull Request

## 📄 Licence

Ce projet est sous licence MIT - voir le fichier [LICENSE](LICENSE) pour plus de détails.

## 🙏 Remerciements

- [Nuxt](https://nuxt.com/) - Framework Vue.js incroyable
- [Tailwind CSS](https://tailwindcss.com/) - Framework CSS utilitaire
- [WeatherAPI](https://www.weatherapi.com/) - API météo fiable
- [Bootstrap Icons](https://icons.getbootstrap.com/) - Icônes de qualité

---

**Développé avec ❤️ par [OrssiMp](https://github.com/OrssiMp)**
