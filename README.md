# Le Sas

Un outil gratuit pour avocats : il pseudonymise vos pièces et vos questions **sur votre ordinateur**, avant de les confier à une IA via AnythingLLM, puis remet les vrais noms dans la réponse. L'IA ne voit que des étiquettes : `[PERSONNE_1]`, `[SOCIETE_2]`, `[ADRESSE_1]`…

Ce dépôt contient le logiciel à télécharger (rubrique « Releases », dans la colonne de droite) et la recette : un texte à coller dans un assistant d'IA (Claude, ChatGPT…), qui fabrique l'outil pour vous. Vous gardez ainsi la maîtrise complète de ce qui s'exécute sur votre ordinateur.

## Ce que fait l'outil

- Vous déposez l'index de votre dossier et vos pièces : PDF, Word, Excel, courriels, textes.
- Il repère les données identifiantes : noms, sociétés, adresses, dates et lieux de naissance, IBAN, numéros de sécurité sociale, SIRET, RCS, téléphones, emails, immatriculations, numéros RG, références cadastrales. Il s'appuie notamment sur les mentions de l'article 54 du CPC (« né le … à … », « demeurant … », « ayant son siège social … »).
- Il vous montre la table d'anonymisation, que vous vérifiez et corrigez, et l'aperçu exact de ce qui partira.
- Vous posez vos questions : elles sont anonymisées à leur tour, envoyées à AnythingLLM, et la réponse s'affiche avec les vrais noms.
- Chaque envoi est consigné dans un journal : ce qui est parti, ce qui est revenu.

## Confidentialité

L'outil est un simple fichier qui s'ouvre dans votre navigateur. L'anonymisation se fait entièrement sur votre ordinateur, par des règles fixes : aucune IA n'intervient à cette étape. La table qui relie les étiquettes aux vrais noms ne quitte jamais l'onglet, et elle est effacée à sa fermeture.

Le navigateur interdit à la page toute connexion, sauf vers AnythingLLM sur votre ordinateur. Les bibliothèques utilisées sont figées et vérifiées par leur empreinte avant d'être exécutées : une bibliothèque modifiée, même d'un seul caractère, est refusée et l'outil ne démarre pas.

L'IA intervient seulement pour fabriquer l'outil, à partir du texte ci-dessous, qui ne contient aucune donnée.

**À savoir :** il s'agit de pseudonymisation au sens du RGPD, pas d'anonymisation. Les données restent personnelles, et vos obligations envers le fournisseur d'IA (contrat, localisation des données) demeurent.

## Avant de commencer : AnythingLLM

1. Installez AnythingLLM sur votre ordinateur, protégez-le par un mot de passe et tenez-le à jour.
2. Choisissez votre fournisseur d'IA dans ses réglages, par exemple Mistral.
3. Créez un espace de travail réservé au Sas, et **n'y déposez jamais de document directement**. AnythingLLM ajoute de lui-même des extraits des documents de l'espace à ce qu'il envoie à l'IA : déposés en clair dans AnythingLLM, ils partiraient en clair. Toutes vos pièces doivent passer par le Sas.
4. Dans AnythingLLM : *Paramètres → Clés d'API*, créez une clé.

## Comment l'obtenir

**Le plus simple et le plus sûr :** téléchargez `sas.html` dans la rubrique « Releases » et ouvrez-le d'un double-clic. Toutes les bibliothèques y sont incluses : il fonctionne sans connexion Internet. Pour vérifier qu'il s'agit bien de l'original, comparez son empreinte avec celle publiée à côté (`sas.html.sha256`) :

- Windows : `certutil -hashfile sas.html SHA256`
- Mac : `shasum -a 256 sas.html`

**Pour le fabriquer vous-même :**

1. Ouvrez Claude ou ChatGPT dans une nouvelle conversation. La recette est longue et exigeante : un assistant capable d'exécuter du code donne de bien meilleurs résultats, car il peut vérifier son travail sur les cas de recette.
2. Ouvrez le fichier [`PROMPT.md`](PROMPT.md), copiez le bloc avec le bouton de copie en haut à droite, et collez-le.
3. Enregistrez le fichier HTML que l'IA vous rend, puis ouvrez-le d'un double-clic. Au premier démarrage, il télécharge ses bibliothèques depuis jsDelivr et vérifie leur empreinte avant de les utiliser. Une fois le démarrage terminé, il ne peut plus joindre que AnythingLLM sur votre ordinateur.
4. Faites le **test de fuite** ci-dessous.
5. S'il reste un défaut, décrivez-le simplement à l'IA, dans la même conversation. Elle corrigera.

Pour plus de sécurité, vous pouvez ensuite demander à l'IA, dans une nouvelle conversation, de vérifier que le fichier n'envoie aucune donnée ailleurs qu'à AnythingLLM sur votre ordinateur.

## Le test de fuite (à faire avant tout usage réel)

1. Rédigez une fausse assignation avec des noms inventés : un demandeur « Monsieur Jean DUPONT, né le 12 mars 1975 à Lyon, demeurant 14 rue des Lilas, 69003 Lyon », une société défenderesse avec un numéro RCS, un IBAN.
2. Déposez-la dans le Sas et posez une question qui cite ces noms.
3. Sous votre question, ouvrez **« Ce qui a été envoyé »**, puis **« Voir ce qui partira »** sous la table d'anonymisation. Aucun des noms, adresses ou numéros inventés ne doit y figurer.
4. Vérifiez que la réponse affiche bien les vrais noms.

Si un élément passe en clair, ne l'utilisez pas sur un vrai dossier : signalez-le dans une Issue.

## Tout est écrit en clair

La recette ([`PROMPT.md`](PROMPT.md)) n'est pas un résumé : c'est la référence complète du Sas, en français.

- **L'interface** : chaque écran, chaque libellé, chaque message, chaque couleur.
- **Les règles d'anonymisation** : toutes, numérotées (R1 à R12 pour la détection, M1 à M7 pour le remplacement…), avec les listes de mots exclus. Un juriste peut les lire, les discuter et les améliorer sans lire une ligne de code.
- **Les cas de recette** : des exemples de texte, avec la table et le résultat exacts attendus. Ils permettent de vérifier qu'une version fabriquée applique bien les règles.
- **Les défauts connus** du moteur actuel, pour savoir où il peut mal faire.

Le seul élément verrouillé par empreinte, ce sont les deux bibliothèques techniques utilisées : Pyodide (Python dans le navigateur) et pdf.js (lecture des PDF). Ce sont elles qui pourraient être piégées par un tiers ; leurs empreintes sont dans la recette.

## Améliorer le moteur

1. Repérez le problème (un nom passé en clair, un texte trop masqué) et la règle en cause, grâce à son numéro.
2. Proposez, dans une Issue, la nouvelle formulation de la règle **et** un cas de recette : le texte d'exemple, la table et le résultat attendus.
3. Une fois validée, la règle est modifiée dans `PROMPT.md`, le moteur de référence (`python/`) est mis à jour pour obtenir le nouveau résultat, et une nouvelle version de `sas.html` est publiée.

## Précautions

- Faites vos essais avec de fausses pièces, jamais avec un dossier client.
- L'anonymisation repose sur des règles : elle peut laisser passer un nom écrit de façon inhabituelle. Relisez la table et l'aperçu avant chaque envoi : la responsabilité reste la vôtre.
- Les faits eux-mêmes peuvent identifier une personne (« le seul notaire de telle commune »). Aucun outil ne peut le détecter.
- Les images et les PDF scannés ne sont pas lus, et donc pas transmis.
- L'outil est fourni tel quel, sans aucune garantie.

## Vos retours

Un nom qui passe en clair, un bug, un piège que l'IA n'a pas su éviter ? Ouvrez une Issue sur ce dépôt. Chaque retour utile enrichira le moteur et le prompt pour tout le monde.

## Licence

Ce texte et le code du Sas sont diffusés sous licence MIT : vous pouvez librement les réutiliser, les modifier et les partager, à condition de conserver la mention de l'auteur et de la licence. Les bibliothèques utilisées gardent leur propre licence : Pyodide (MPL 2.0) et pdf.js (Apache 2.0, © Mozilla).
