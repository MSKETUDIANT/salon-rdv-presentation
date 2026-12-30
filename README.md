# Salon RDV

Réservation en ligne pour salons de coiffure : un site pour les clients, une application pour l'équipe, une seule base de données.

**[Voir le site](https://salon-rdv-one.vercel.app)** · [Application de l'équipe](https://salon-rdv-one.vercel.app/app) (sur compte)

| Le client trouve son salon | Il choisit son heure | L'équipe suit sa journée | Le gérant voit l'essentiel |
| --- | --- | --- | --- |
| <img src="captures/client-salon.webp" width="200" alt="Site client : page d'un salon, avec ses tarifs et la première heure libre"> | <img src="captures/client-creneaux.webp" width="200" alt="Site client : choix du jour et de l'heure"> | <img src="captures/app-pro-planning.webp" width="200" alt="Application de l'équipe : planning de deux coiffeurs"> | <img src="captures/app-pro-accueil.webp" width="200" alt="Application du gérant : équipe en ce moment et prochains clients"> |

*Les salons, les noms et les rendez-vous de ces captures sont inventés.*

## Ce que fait l'application

- **Clients** : choisir un salon, une prestation, un coiffeur et une heure, sans rien installer. La connexion se fait avec un code reçu par e-mail.
- **Coiffeurs** : voir leur planning, accueillir un client, clôturer un rendez-vous.
- **Gérants** : créer leur salon, organiser l'équipe, suivre les encaissements et répondre aux avis.

## Le problème le plus délicat : jamais deux clients à la même heure

Deux personnes peuvent réserver le même créneau au même instant. Une vérification dans l'application ne suffit pas, car les deux demandes peuvent la passer en même temps.

C'est donc la base qui refuse. Une contrainte d'exclusion PostgreSQL interdit deux rendez-vous qui se chevauchent pour un même coiffeur :

```sql
constraint reservations_sans_chevauchement exclude using gist (
  coiffeur_id with =,
  tstzrange(debut, fin, '[)') with &&
) where (statut <> 'annulee')
```

Un rendez-vous annulé libère son créneau, et deux rendez-vous peuvent se suivre sans pause. Les droits d'accès sont eux aussi dans la base (RLS), donc les deux applications suivent les mêmes règles.

## Technologies

| Partie | Outils |
| --- | --- |
| Site client | Next.js, TypeScript, Tailwind CSS, Vercel |
| Application de l'équipe | Flutter, Android et navigateur |
| Base et connexion | PostgreSQL, Supabase |
| Tests | Vitest, Playwright, pgTAP, tests Flutter |

## Auteur

Mohamed Sansy Kaba, ingénieur développeur web et mobile. [Profil GitHub](https://github.com/MSKETUDIANT)

J'ai utilisé Claude Code comme assistant de développement. Le code est privé : je peux le présenter en entretien.
