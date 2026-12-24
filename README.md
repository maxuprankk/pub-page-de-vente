# Pub → page de vente · UpRank

**Ta page montre-t-elle ce qui a donné envie de cliquer sur ta pub ?** Ouvre ton annonce puis sa destination sur mobile. Avant de défiler, essaie de retrouver le bénéfice annoncé, le produit et les conditions de l’offre.

**[Télécharger le skill pour Claude (v1.0)](https://github.com/maxuprankk/pub-page-de-vente/releases/download/v1.0/pub-page-de-vente.zip)** · [Lire un diagnostic](EXEMPLE.md) · [Faire le comparatif à la main](METHODE.md) · [Voir une confirmation partielle](CONFIRMATION.md)

## Le faire faire par Claude

Tu donnes ta pub et ta page, Claude te rend un rapport HTML : les deux textes côte à côte, l’écart à traiter en premier et la phrase à corriger quand la règle est connue. Quand une règle manque, il te pose la question.

1. Télécharge le [ZIP du skill](https://github.com/maxuprankk/pub-page-de-vente/releases/download/v1.0/pub-page-de-vente.zip). Prends bien ce lien, pas le bouton « Download ZIP » de GitHub, qui télécharge les fichiers du dépôt.
2. Installe-le, sur claude.ai ou dans Claude Code (juste en dessous).
3. Ouvre une nouvelle conversation, colle le texte de ta pub et l’adresse de ta page.

### L’installer sur claude.ai

Les skills personnalisés sont ouverts à tous les forfaits, même gratuit.

1. **Active l’exécution de code** : dans Paramètres > Capacités, active « Exécution de code et création de fichiers ». Selon ta version, ce réglage s’appelle « Créer et modifier des fichiers ». Sans lui, le skill ne marche pas.
2. **Importe le ZIP, sans le décompresser** : ouvre [claude.ai/plugins](https://claude.ai/plugins), clique sur « Ajouter », puis sur « Télécharger un plugin », et choisis `pub-page-de-vente.zip`.
3. **Vérifie qu’il est activé** : `pub-page-de-vente` apparaît dans tes plugins.

Tu vois encore « Personnaliser » dans la barre latérale ? Va dans Personnaliser > Compétences, clique sur « + », puis « Créer une compétence » et « Télécharger une compétence ».

Avec un compte Team ou Enterprise, c’est l’administrateur qui autorise les skills. Les noms des boutons viennent de [l’aide officielle de Claude](https://support.claude.com/fr/articles/12512180-utiliser-les-competences-dans-claude), lue le 24/12/2026 : ils peuvent changer un peu.

### L’installer dans Claude Code

```bash
unzip pub-page-de-vente.zip -d ~/.claude/skills/
```

### L’essayer avec un exemple fictif

> France, même bouilloire Orée à 49 €. Pub : « Verse sans éclabousser », gros plan sur le bec pendant le service. Page mobile : titre « La touche rétro de ta cuisine », photo de la bouilloire fermée sur un plan de travail, prix de 49 € et bouton « Ajouter au panier ». Plus bas, une vidéo montre le bec versant de l’eau dans une tasse. Ce sont mes descriptions des images.

**Ce qui est vérifié** (24/12/2026) : cinq essais dans Claude Code, quatre sur des cas fictifs et un sur une vraie page publique avec une pub inventée. L’import du ZIP sur claude.ai n’a pas encore été vérifié, et il n’y a pas de version ChatGPT. Les consignes complètes se lisent dans [SKILL.md](SKILL.md).

## Ou à la main, sur ta dernière publicité

1. Note le passage de l’annonce qui te donne une raison de cliquer. Garde aussi ses conditions et l’image qui démontre le bénéfice.
2. Ouvre la bonne page pour le même pays, le même produit, la même variante et la même période. Relève le titre, le prix, la première image et le bouton. Puis cherche la preuve plus bas.
3. Mets les passages côte à côte. Distingue ce qui est confirmé de ce que tu ne vois pas. Si les textes divergent, vérifie la règle en vigueur avant de choisir lequel modifier.

| Point à contrôler | Question utile |
|---|---|
| Promesse | Le même bénéfice est-il reconnaissable après le clic ? |
| Offre | Le prix, les produits concernés et les conditions correspondent-ils ? |
| Message | Le titre et le bouton prolongent-ils l’intention de la publicité ? |
| Visuel | Retrouve-t-on le produit et le geste montré dans l’annonce ? |
| Preuve | Où peut-on vérifier ce qui est promis ? |

## Rapports HTML à télécharger

Ces exemples fictifs sont des documents autonomes, sans script ni ressource distante. Ouvre le fichier sur GitHub, utilise **Download raw file** puis ouvre le fichier `.html` dans ton navigateur. Tu peux aussi lire [l’exemple en texte](EXEMPLE.md) directement ici.

- [Une démonstration trop bas sur la page](exemples/bouilloire.html) : le bon produit au bon prix, mais une scène différente à l’arrivée.
- [Retours offerts · avant confirmation](exemples/retours-v1.html) : la publicité et la page ne donnent pas le même niveau de détail.
- [Retours offerts · après confirmation](exemples/retours-v2.html) : une fois la politique vérifiée, seule l’accroche de la pub est à corriger.

Les mentions V1 et V2 désignent les étapes du diagnostic, pas des versions du skill. Les exemples partent de textes et de descriptions d’images.

## Ce que tu peux en conclure

Choisis d’abord **un changement vérifiable**. Si la preuve existe déjà, essaie de la montrer plus tôt avant de refaire toute la page. Si les conditions manquent, demande-les. Une capture coupée ne prouve pas qu’une information est absente du site et un départ de colis ne donne pas sa date d’arrivée.

Ce diagnostic ne mesure pas les ventes perdues. Vérifie toute suggestion, particulièrement les garanties, les prix et les délais, avant de l’utiliser. Ne publie aucune donnée client, commande ou adresse privée dans ce dépôt.
