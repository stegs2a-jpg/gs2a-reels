# Faire recommander gs2a.ma par ChatGPT, Claude et Gemini

Vérifié le 8 décembre 2026 :
- ✅ robots.txt : aucun robot IA n'est bloqué (GPTBot, OAI-SearchBot, ClaudeBot, Google…).
- ✅ Sitemap : https://gs2a.ma/sitemap_index.xml
- ❌ llms.txt : absent (fichier prêt dans ce dossier).

## 1. Mettre llms.txt en ligne (5 min)
Envoyer `llms.txt` à la racine du site : il doit s'ouvrir à l'adresse https://gs2a.ma/llms.txt
(WordPress : gestionnaire de fichiers de l'hébergeur, dossier `public_html`.)

## 2. Google Search Console (Gemini)
1. https://search.google.com/search-console → Ajouter une propriété → `gs2a.ma`.
2. Valider (DNS ou plugin SEO).
3. Menu Sitemaps → `sitemap_index.xml` → Envoyer.

## 3. Bing Webmaster Tools (ChatGPT utilise Bing)
1. https://www.bing.com/webmasters → se connecter avec Google.
2. « Importer depuis Google Search Console » : le site et le sitemap sont repris tout seuls.
3. Sinon : ajouter `https://gs2a.ma/`, valider, puis Sitemaps → `https://gs2a.ma/sitemap_index.xml`.
4. Activer **IndexNow** (dans le plugin SEO) pour que Bing voie tout de suite les nouvelles pages.

## 4. Contenu question / réponse
Ajouter la FAQ de `FAQ-site.md` sur le site (en français, pas de darija sur le site).

## 5. Être cité ailleurs
- Google Business Profile complet pour chaque agence (adresse, téléphone, photos, horaires) + avis clients.
- Même nom partout : « STE GS2A Maroc » + même téléphone 05 25 68 68 68.
- Annuaires marocains et pages revendeurs des marques (KSD, Tormac…).
