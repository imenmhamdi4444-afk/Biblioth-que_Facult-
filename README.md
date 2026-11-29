# Chaîne DevOps — Application de gestion de bibliothèque

## Présentation

Ce dépôt contient une application Symfony de gestion de bibliothèque et la chaîne DevOps mise en place pour la valider, construire son image Docker et tester ses releases.

L’objectif est de rendre les changements vérifiables avant leur intégration, de publier des images versionnées et de vérifier qu’une image publiée peut démarrer dans un environnement contrôlé.

## Architecture

```mermaid
flowchart LR
    Dev[Développeur] --> PR[Pull request vers main]
    PR --> CI[GitHub Actions : checks]
    CI --> Build[Construction de l'image Docker]
    Tag[Tag vX.Y.Z] --> Release[Workflow de release]
    Release --> Checks[Validations]
    Checks --> GHCR[Publication sur GHCR]
    GHCR --> Compose[Déploiement Compose temporaire]
    Compose --> Test[Migrations et vérification HTTP]
    Test --> Cleanup[Destruction de l'environnement]
    Manual[Déclenchement manuel<br/>Rollback Test] --> Previous[Image déjà publiée]
    Previous --> Compose
```

L’application et MySQL sont exécutés comme services Compose. En local, l’application est accessible sur `http://127.0.0.1:8090`. Le service MySQL n’expose pas son port sur l’hôte.

## Intégration continue et gouvernance

Le workflow CI s’exécute sur les pull requests vers `main` et sur les pushs vers `main`. Il :

- installe les dépendances PHP et JavaScript ;
- construit les ressources front-end ;
- valide Composer et exécute l’audit des dépendances ;
- vérifie la syntaxe PHP, le conteneur Symfony et les templates Twig ;
- construit l’image Docker et conserve un rapport de validation.

La branche `main` est protégée : les changements doivent passer par une pull request et les vérifications `checks` et `build` doivent réussir.

## Publication et test de release

Un tag au format `v*.*.*` déclenche le workflow de release. Celui-ci exécute les validations, publie l’image versionnée dans GitHub Container Registry (GHCR), puis lance un test Compose temporaire.

Le test utilise le digest exact de l’image publiée, applique les migrations, vérifie la réponse HTTP de l’application et détruit ensuite les conteneurs et le volume de test. Des identifiants temporaires sont générés pour ce test.

Image publiée : `ghcr.io/imenmhamdi4444-afk/bibliotheque-faculte`.

## Test de retour à une version antérieure

Le workflow manuel **Rollback Test** accepte le tag d’une image déjà publiée. Il redéploie cette image dans un environnement Compose temporaire, exécute les migrations et vérifie la santé HTTP.

Ce mécanisme valide la possibilité de redémarrer une version antérieure. Il ne constitue pas un rollback d’un service de production permanent : le projet ne possède pas de serveur de déploiement persistant. L’environnement de test est détruit à la fin de chaque exécution.

## Exécution locale

Créer un fichier `.env.local` contenant `DB_PASSWORD`, `DB_ROOT_PASSWORD` et `APP_SECRET`. Ne pas ajouter ce fichier au dépôt.

```bash
docker compose --env-file .env.local up --build -d
docker compose --env-file .env.local exec app php bin/console doctrine:migrations:migrate --no-interaction --env=prod
```

Accéder à <http://127.0.0.1:8090>. Pour arrêter les services tout en conservant les données :

```bash
docker compose --env-file .env.local down
```

## Éléments de validation

- [Pull request de démonstration du pipeline en échec](https://github.com/imenmhamdi4444-afk/Biblioth-que_Facult-/pull/2)
- [Exécution réussie de la release v1.0.1](https://github.com/imenmhamdi4444-afk/Biblioth-que_Facult-/actions/runs/46296283586)
- [Historique du workflow Release](https://github.com/imenmhamdi4444-afk/Biblioth-que_Facult-/actions/workflows/release.yml)
- [Historique du workflow Rollback Test](https://github.com/imenmhamdi4444-afk/Biblioth-que_Facult-/actions/workflows/rollback-test.yml)

La tentative initiale `v1.0.0` n’a pas publié d’image à cause d’un nom d’image invalide. Le nom a été corrigé ; les releases `v1.0.1` et `v1.0.2` ont ensuite réussi.
