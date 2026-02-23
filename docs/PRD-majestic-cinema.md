# PRD — Site web du cinéma Majestic (Papeete)

## 1) Contexte
Le cinéma de quartier **Majestic** à Papeete souhaite un site web simple à maintenir, permettant au public de consulter rapidement les films à l’affiche et les prochaines séances, et à l’administrateur de gérer les contenus (films, séances, actualités/offres).

## 2) Objectifs produit
- Donner une visibilité claire des films et des séances en cours/semaine.
- Permettre au public de trouver la **prochaine séance d’un film** en quelques clics.
- Permettre de consulter les séances **par jour** (vue planning semaine).
- Mettre en avant les **événements spéciaux** et **offres du moment**.
- Fournir un **espace administrateur** pour gérer le contenu sans modifier le code.

## 3) Public cible
- Habitants de Papeete / Tahiti cherchant des séances cinéma.
- Personnel du cinéma (administration/contenu).

## 4) Périmètre fonctionnel (MVP)

### 4.1 Côté utilisateur
1. **Accueil**
   - Mise en avant des nouveaux films.
   - Bloc “Prochaines séances” global.
   - Bloc “Événements / Offres”.
2. **Catalogue films**
   - Liste des films à l’affiche.
   - Détail film (synopsis, durée, affiche, bande-annonce lien facultatif).
   - Affichage de la **prochaine séance** de chaque film.
3. **Planning séances**
   - Vue par jour (au moins 7 jours glissants).
   - Filtre par jour.
   - Option de tri par heure.
4. **Événements & Offres**
   - Liste d’actualités promotionnelles datées.

### 4.2 Côté administrateur
1. **Authentification admin** (email + mot de passe).
2. **Gestion des films**
   - Créer / modifier / désactiver un film.
3. **Gestion des séances**
   - Créer / modifier / supprimer une séance (film, date, heure, langue/format).
4. **Gestion événements/offres**
   - Créer / modifier / supprimer des annonces.

## 5) Hors périmètre MVP (phase 2)
- Paiement en ligne / billetterie complète.
- Comptes utilisateurs publics.
- Notifications push/SMS.
- Multi-cinéma.

## 6) Contraintes techniques
- Hébergement: **Hostinger** (PHP + MySQL).
- Stack cible: HTML/CSS/JS + PHP (sans framework obligatoire, structure modulaire recommandée).
- Base de données: MySQL.
- Interface responsive mobile-first.
- Fuseau horaire: Pacific/Tahiti.
- Langue du site: **Français uniquement**.
- Gestion média: **URLs externes uniquement** (pas d’upload fichier dans le back-office MVP).

## 7) Exigences non fonctionnelles
- Performance: pages principales < 2s en conditions normales.
- Sécurité: hash des mots de passe (password_hash), validation des entrées, protection CSRF admin.
- Maintenabilité: séparation logique (templates, logique métier, accès DB).
- SEO local basique: balises title/meta propres.

## 8) Modèle de données (version initiale)
- `movies` (id, title, synopsis, duration_min, poster_url, trailer_url, release_date, is_active, created_at, updated_at)
- `showtimes` (id, movie_id, starts_at, language ENUM(VF,VOST), format ENUM(2D,3D), created_at, updated_at)
- `promotions` (id, title, slug, content, image_url, start_date, end_date, is_active, created_at, updated_at)
- `admin_users` (id, email, password_hash, created_at, updated_at)
- `pricing` (id, label, description, price_xpf, sort_order, is_active, created_at, updated_at)

## 9) Parcours utilisateur clés
1. **Je veux voir quoi regarder aujourd’hui** → planning du jour → sélection séance.
2. **Je veux voir un film précis** → page film → prochaine séance visible immédiatement.
3. **Je veux connaître les offres** → section événements/offres depuis l’accueil.

## 10) Critères d’acceptation MVP
- Un visiteur peut consulter les films à l’affiche, les séances de la semaine et les pages détail événements/offres.
- Un visiteur peut filtrer les séances par jour et voir les attributs VF/VOST + 2D/3D.
- Un visiteur voit la prochaine séance pour chaque film.
- Un visiteur peut consulter les tarifs détaillés.
- Un admin connecté (compte unique) peut gérer films/séances/offres.
- Les films passés sont consultables via une archive dédiée, sans polluer l’affichage principal.

## 11) Décisions validées (atelier Q&A)
1. **Langue**: Français uniquement.
2. **Tarifs**: affichage de tarifs détaillés (ex: adulte, enfant, étudiant, etc.).
3. **Salles**: cinéma considéré en salle unique pour le MVP (pas de gestion multi-salles).
4. **Métadonnées séance**: prise en charge explicite de VF/VOST et 2D/3D.
5. **Médias**: URLs externes uniquement (pas d’upload local).
6. **Contact**: pas de module contact dans le MVP.
7. **Événements/offres**: pages détail avec URL dédiée (slug).
8. **Back-office**: un seul compte administrateur.
9. **Films passés**: non affichés dans la vue principale, disponibles dans une archive.
10. **Direction artistique**: univers friendly / familial, dominante rouge (couleur principale).

## 12) Plan d’implémentation proposé (après Q&A)
1. Initialiser structure projet PHP + config DB + routing simple + timezone Tahiti.
2. Créer schéma MySQL + scripts migration (tarifs détaillés, archives films, promotions avec slug/image_url).
3. Développer front public:
   - accueil (nouveaux films, prochaines séances, offres),
   - planning semaine avec filtre jour + badges VF/VOST + 2D/3D,
   - fiches film avec prochaine séance + archive films passés,
   - page tarifs détaillés,
   - pages détail événements/offres.
4. Développer back-office (compte admin unique): auth + CRUD films.
5. Ajouter CRUD séances + CRUD événements/offres (avec génération/édition de slug).
6. Ajouter validations, sécurité (CSRF, XSS), gestion des erreurs et pagination simple.
7. Appliquer direction UI (dominante rouge, style friendly/familial), recette manuelle et guide déploiement Hostinger.
