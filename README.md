# Atelier Skill

> Réponds à quelques questions sur ton métier, repars avec un assistant Claude prêt à l'emploi et testé.

## Le problème

Les TPE utilisent Claude en prompts jetables : chaque fois, on réexplique son métier, ses clients, son ton, ses règles. Rien n'est capitalisé, rien n'est vérifié, et la qualité des réponses varie d'une conversation à l'autre.

## La promesse

Atelier Skill pose quelques questions sur ton métier et génère un **skill Claude** réutilisable, accompagné de **tests automatiques** qui vérifient qu'il fait bien ce qu'on attend de lui.

## Démo

À venir.

## Stack

- [Next.js](https://nextjs.org/) (App Router) + TypeScript
- API Claude (Anthropic), appelée **uniquement côté serveur** via les routes API (`app/api/`) ; la clé n'est jamais exposée au navigateur
- `skills/` : skills générés
- `evals/` : tests automatiques des skills

### Démarrer en local

```bash
cp .env.example .env.local   # puis renseigner ANTHROPIC_API_KEY
npm install
npm run dev
```

## Notions du livre appliquées

*Building Claude Skills*, Pietro Montaldo.

<!-- À compléter au fil de la ROADMAP. -->

## Avertissement RGPD

Les réponses saisies dans Atelier Skill sont envoyées à l'API Claude (Anthropic) pour générer le skill. **Ne saisis pas de données personnelles** (clients, salariés, patients, etc.) ni d'informations confidentielles. Si des données personnelles doivent être traitées, il revient à l'entreprise utilisatrice d'en vérifier la base légale, d'informer les personnes concernées et de s'assurer que le traitement respecte le RGPD. Ce projet est fourni sans garantie de conformité.
