# Audit-code-IA

Un agent pour Claude qui audite la qualité d'une application et commente son code en français.

Il prend la forme d'une *skill* : un fichier d'instructions que Claude charge lorsqu'on lui demande une revue de code.

## Ce que fait l'agent

1. Il récupère le code : dépôt GitHub, pull request, commit, fichiers joints, archive ou extrait collé.
2. Il détecte le langage, la version et le framework.
3. Il vérifie les bonnes pratiques générales et celles du langage, puis classe les constats : critique, majeur ou mineur.
4. Il ajoute des commentaires en français là où ils sont utiles.

Les règles couvrent notamment Python, JavaScript, TypeScript, React, Java, Kotlin, C#, Go, Rust, PHP, Ruby, Swift, Dart, C, C++, SQL, Shell, HTML et CSS.

## Résultats

| Livrable | Quand |
| --- | --- |
| Résumé dans la conversation, avec une note sur 10 | Application, dépôt ou fichiers joints |
| Réponse courte avec le code commenté, sans note | Extrait collé |
| Rapport complet `audit-NOM-AAAA-MM-JJ.md` | Application, dépôt ou fichiers joints |
| Fichiers commentés | Application, dépôt ou fichiers joints, si des commentaires sont utiles |
| Fichier `.patch` des commentaires | Dépôt, si des commentaires sont utiles |

## Installation

### Application Claude

1. Téléchargez ce dépôt et décompressez-le.
2. Créez un ZIP du seul dossier `audit-qualite-code`.
3. Sur [claude.ai/plugins](https://claude.ai/plugins), cliquez sur « Add », puis « Upload plugin », et choisissez ce ZIP.

L'exécution de code doit être activée. Les menus peuvent changer : voir l'[aide officielle](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Claude Code

Sous macOS ou Linux :

```bash
git clone https://github.com/j-dubreuil/Audit-code-IA.git
mkdir -p ~/.claude/skills
cp -r Audit-code-IA/audit-qualite-code ~/.claude/skills/
```

La commande `/skills` permet de vérifier que `audit-qualite-code` apparaît dans la liste.

## Utilisation

```text
Audite https://github.com/proprietaire/depot
```

```text
Audite cette pull request : https://github.com/proprietaire/depot/pull/12
```

## Garde-fous

L'agent a pour consigne de :

- ne pas modifier le comportement du code pendant l'audit ;
- ne rien envoyer sur GitHub sans demande explicite ;
- ne pas exécuter l'application auditée sans accord ;
- masquer les secrets trouvés dans le rapport et le `.patch`.

## Limites

- Les fichiers commentés conservent les secrets déjà présents dans l'original. L'agent a pour consigne de le signaler : vérifiez-les avant de les partager.
- L'audit est réalisé par une IA : il peut contenir des erreurs ou des oublis et ne remplace ni une relecture humaine ni un audit de sécurité.
- La note est une appréciation, pas une mesure.
- Sur un gros dépôt, l'audit peut être partiel. Le rapport indique ce qui n'a pas été lu.
- Un dépôt privé nécessite d'autoriser l'accès GitHub dans Claude ou de joindre une archive ZIP.

## Versions

Le numéro de version figure en tête de `audit-qualite-code/SKILL.md`. Les changements sont décrits dans [CHANGELOG.md](CHANGELOG.md). Une skill déjà installée ne se met pas à jour automatiquement : réinstallez-la après chaque nouvelle version.

## Licence

Ce projet est distribué sous [licence MIT](LICENSE).
