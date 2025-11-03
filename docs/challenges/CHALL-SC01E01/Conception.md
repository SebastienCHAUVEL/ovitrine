# Conception

## Notes

- Portfolio remplit de projets numériques --> O'vitrines

- Facilité d'accès aux réseau

- Entités pour BDD:
  - cartes(projet) 1N - utilise - ON pastille(techno(s) utilisé(s))

- Site statique pour visiteur avec:
  - Page d'accueil avec liste des projets
  - Page de projet avec informations spécifique au projet
  - Page de contact avec formulaire de contact(type email/message) + réseau

- Back office pour admin pour ajouter nouveau projets

- Logo customisable + nom de l'entreprise en tête de page

- Footer: Infos réseau + mention légales...

- Techno: HTML/CSS/JS(pas de framework)

## Questions

- Q. **Quel public ciblez vous?**

- Q. **Souhaitez-vous pouvoir modifier/supprimer un projet?**

- Q. **Quel sont les information spécifique à un projets?**

- Q. **Souhaitez vous classer les projets en différentes sections?**

- Q. **Comment souhaitez-vous afficher les cartes des projets sur la page d'accueil(exemple: Illustration + titre + date)**

## Architecture

SSR -> Meilleur réferencement (besoin de visibilité)

## User stories

- En tant que visiteur je souhaite pouvoir accèder à la liste des projets afin d'avoir une vue d'ensemble des services/réalisation de l'entreprise
- En tant que visiteur je souhaite avoir une brève description de chaque projet afin de selectionner un projet
- En tant que visiteur je souhaite accèder aux détail d'un projet afin de prendre de connaissance du projet
- En tant que visiteur je souhaite pouvoir accèder au formulaire de contact de l'entreprise afin de communiquer avec elle
- En tant que visiteur je souhaite voir les réseaux sociaux de l'entreprise afin de suivre son activité
- En tant qu'administrateur je souhaite pouvoir créer un projet afin d'élargir le portfolio de l'entreprise
- En tant qu'administrateur je souhaite pouvoir modifier un projet afin de corriger les érreurs de rédaction
- En tant qu'administrateur je souhaite pouvoir supprimer un projet afin de ne plus partager ce projet
- En tant qu'administrateur je souhaite pouvoir me connecter afin d'accèder au back office

## Abuser stories(à maintenir en échec)

- En tant que visiteur je souhaite pouvoir créer un projet
- En tant que visiteur je souhaite pouvoir modifier un projet
- En tant que visiteur je souhaite pouvoir supprimer un projet
