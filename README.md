# Boîte Pro

Web app en français pour :

- afficher le nom de la compagnie ;
- afficher l'email professionnel ;
- recevoir des messages depuis un formulaire public ;
- consulter les messages dans une boîte admin sécurisée.

## Hébergement recommandé

- Frontend : GitHub Pages, gratuit
- Backend/messages : Supabase, gratuit pour un petit projet

## Fichiers principaux

- `index.html` : application web
- `config.js` : configuration de la compagnie et de Supabase
- `supabase-setup.sql` : script SQL pour créer la base de données et les règles de sécurité
- `DEPLOY_GITHUB.md` : guide étape par étape pour publier en ligne

## Important

La clé Supabase `anon public` peut être utilisée dans le navigateur. Par contre, il ne faut jamais mettre la clé `service_role` dans le code public.
