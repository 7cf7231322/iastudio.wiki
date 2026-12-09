# Studio IA

Studio IA est un atelier de développement natif, écrit en Rust avec `eframe` / `egui`, avec des builds prévus pour Windows x64, Linux x86_64 et macOS Intel/Apple Silicon. Il réunit un explorateur de projet, un éditeur à onglets, un chat et des outils d’orchestration d’agents. Il n’embarque ni frontend Web, ni modèle d’IA : il s’appuie sur les outils en ligne de commande (CLI) installés et authentifiés par l’utilisateur.

> **État du projet — 9 décembre 2026 :** l’application native et ses fonctions locales sont disponibles. Studio IA n’est pas un hôte d’extensions VS Code. Supabase propose une authentification de base, l’envoi unidirectionnel de conversations et le téléversement manuel des images attachées, sous réserve de configuration et d’application de la migration. Le téléchargement/fusion des données et la synchronisation complète restent à faire.

- [Télécharger Studio IA pour Windows](https://github.com/7cf7231322/iastudio/releases)
- [Documentation du dépôt](https://github.com/7cf7231322/iastudio/blob/main/site/documentation.html)
- [Code source](https://github.com/7cf7231322/iastudio)

## Installation sous Windows

1. Ouvrir la page [Releases](https://github.com/7cf7231322/iastudio/releases) et choisir l’installateur Windows (`studio-ia-windows-x64-setup.exe`) ou l’archive portable (`studio-ia-windows-x64-portable.zip`).
2. Lancer l’installateur, ou extraire l’archive et démarrer `studio-ia-windows-x64.exe`.
3. Ouvrir un dossier de projet.
4. Dans **Connexions**, sélectionner ou détecter les CLI déjà installées. Utiliser **Se connecter** pour ouvrir la CLI concernée et effectuer l’authentification auprès de son fournisseur.
5. Dans le chat, choisir le fournisseur et le modèle proposés par les CLI configurées.

Studio IA ne fournit pas les comptes, les CLI, les modèles ni leurs identifiants. Il mémorise localement les chemins des exécutables et les préférences. La disponibilité des modèles et des informations de quota dépend de chaque fournisseur et de sa CLI.

Pour compiler depuis les sources, installer Rust stable, la cible Windows MSVC et les outils de compilation Visual C++ :

```powershell
rustup target add x86_64-pc-windows-msvc
cargo test --locked --target x86_64-pc-windows-msvc
cargo build --locked --release --target x86_64-pc-windows-msvc
```

L’exécutable est généré dans `target\x86_64-pc-windows-msvc\release\studio-ia.exe`. La création de l’installateur nécessite Inno Setup 6 ; les commandes détaillées sont dans le [README](https://github.com/7cf7231322/iastudio#build-and-release).

## Travail sur un projet

Quand l’écriture est autorisée, l’agent travaille sur une copie temporaire. Studio IA présente les changements proposés avant de les appliquer : examiner chaque fichier, appliquer ou rejeter les changements séparément, ou traiter l’ensemble. Le projet d’origine n’est modifié qu’après confirmation. Une vérification refuse l’application si un fichier concerné a changé depuis l’aperçu ; les modifications binaires ne sont pas prises en charge.

Limites de la copie et de l’aperçu : 1 Gio / 30 000 fichiers ; 32 Mio au total et 8 Mio par fichier dans l’aperçu. Les dossiers `.git`, `target`, `node_modules`, `.venv` et `venv` sont exclus. L’historique des conversations Studio IA est conservé localement sous `%LOCALAPPDATA%\Studio IA` et peut être exporté en Markdown ou JSON.

## Images copiées dans le presse-papiers

Dans la zone de chat, **Ctrl+V** ajoute une image du presse-papiers comme pièce jointe. Elle est enregistrée en PNG sous `%LOCALAPPDATA%\Studio IA\attachments` avec un nom `Pasted Image-<horodatage>.png`. Le chat conserve une référence locale à l’image ; on peut retirer la pièce jointe avant l’envoi.

Cette fonction enregistre l’image sur le disque et ajoute son nom comme marqueur au texte du chat. **Les octets et le chemin local de l’image ne sont pas transmis au fournisseur par l’application** : le modèle ne reçoit donc pas l’image à analyser. Après connexion à Supabase, les images attachées à la conversation active peuvent être téléversées manuellement vers le bucket privé depuis **Paramètres → Supabase**.

## LSP facultatif

À l’ouverture d’un fichier pris en charge, Studio IA tente de démarrer le serveur correspondant s’il est déjà installé et disponible dans `PATH` :

| Langage | Exécutable attendu |
| --- | --- |
| Rust | `rust-analyzer` |
| Python | `pyright-langserver` |
| JavaScript / TypeScript | `typescript-language-server` |
| Go | `gopls` |

Studio IA n’installe ni ne configure ces serveurs. L’intégration affiche les diagnostics reçus au-dessus de l’éditeur ; si un serveur manque, l’édition reste disponible. La complétion, les actions de code et le surlignage des plages diagnostiquées ne sont pas exposés dans l’interface. Les autres langages ne sont pas pris en charge par cette intégration.

## Extensions : limite de l’hôte

Studio IA est une application native `egui`, **pas un hôte d’extensions VS Code**. Il n’embarque pas Code-OSS, Theia ou une WebView, et ne peut donc pas exécuter des extensions arbitraires de VS Code ni installer des extensions depuis Open VSX.

L’extension située dans [`extensions/studio-ia-vscode`](https://github.com/7cf7231322/iastudio/tree/main/extensions/studio-ia-vscode) est destinée à **VS Code et Cursor uniquement**. Son existence ne signifie pas qu’elle s’exécute dans l’application Studio IA. L’intégration d’un runtime d’extensions compatible reste un chantier distinct.

## Supabase : état réel et étapes de migration

Le dépôt contient un module client et une migration SQL initiale (`supabase/migrations/20261209140100_studio_ia.sql`). La migration prépare des tables pour les profils, conversations, réglages et fichiers de projet, avec des règles RLS par utilisateur, ainsi qu’un bucket privé pour les pièces jointes.

**État réel : intégration partielle, pas de synchronisation cloud complète.** L’application sait lire une URL et une clé cliente publique depuis la configuration locale, proposer inscription/connexion par e-mail et mot de passe, et garder la session uniquement en mémoire. Après connexion, l’utilisateur peut envoyer manuellement l’historique local ou activer l’envoi automatique des nouveaux messages. La synchronisation des conversations est **à sens unique (local vers Supabase)** : elle ne recharge pas les conversations distantes et ne fusionne pas les modifications. Les images PNG attachées à la conversation active peuvent être téléversées manuellement vers le bucket privé. Les projets/fichiers, les réglages cloud et le temps réel ne sont pas raccordés. Le dépôt contient le SQL, mais son application sur le projet Supabase n’est pas confirmée ; il faut la vérifier avant usage. Ne pas traiter cette fonction comme une sauvegarde/restauration complète ou de la collaboration cloud.

Pour préparer l’intégration :

1. Dans les paramètres du projet Supabase, relever l’URL complète `https://<project-ref>.supabase.co` et une clé cliente **publique** (publishable/anon). Configurer localement `SUPABASE_URL` et `SUPABASE_ANON_KEY`, par exemple dans `%LOCALAPPDATA%\Studio IA\supabase.env` ou dans l’environnement de développement `.env`.
2. Dans le SQL Editor Supabase, examiner puis appliquer `supabase/migrations/20261209140100_studio_ia.sql` sur le bon projet. Vérifier les tables, les policies RLS et le caractère privé du bucket. Ne pas considérer le dépôt seul comme preuve que la migration a été appliquée.
3. Créer un compte ou se connecter depuis **Paramètres → Supabase**. La session ne persiste pas après fermeture de l’application. Vérifier l’authentification avec un compte de test.
4. Tester d’abord **Synchroniser l’historique local maintenant** avec des données non sensibles. Le mécanisme en place envoie les conversations locales ; une conversation ayant le même identifiant est écrite par upsert. Il n’existe pas de récupération/merge depuis le cloud : vérifier les effets avant d’activer l’envoi automatique.
5. Avant d’annoncer une synchronisation complète, concevoir puis tester le téléchargement et la fusion sans perte, les conflits, les reprises hors ligne et le cycle de vie des sessions.
6. Vérifier le téléversement manuel des images attachées au bucket privé avec un compte de test et confirmer l’isolation des chemins par utilisateur. Les projets/fichiers et réglages cloud restent à raccorder séparément.
7. Vérifier les scénarios avec plusieurs comptes, les règles RLS et l’absence de données sensibles dans les journaux ; documenter les limites et les comportements de sauvegarde/restauration.

Ne jamais mettre de secret, de jeton personnel, de clé de service ou de mot de passe dans le dépôt, la Wiki, un ticket ou une capture d’écran. N’utiliser que la clé cliente publique dans la configuration locale ; conserver les secrets côté serveur.

## Documentation et développement

- [README du dépôt](https://github.com/7cf7231322/iastudio#studio-ia)
- [Guide d’utilisation actuel](https://github.com/7cf7231322/iastudio/blob/main/site/documentation.html)
- [Migration Supabase](https://github.com/7cf7231322/iastudio/blob/main/supabase/migrations/20261209140100_studio_ia.sql)
- [Extension VS Code / Cursor](https://github.com/7cf7231322/iastudio/tree/main/extensions/studio-ia-vscode)
