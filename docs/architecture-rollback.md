# Architecture et stratégie de retour arrière

## Architecture

```mermaid
flowchart LR
    Dev[Développeur] --> PR[Pull request vers main]
    PR --> CI[GitHub Actions : checks]
    CI --> Build[Construction Docker]
    Tag[Tag vX.Y.Z] --> Release[Workflow Release]
    Release --> GHCR[Publication de l'image]
    GHCR --> Test[Compose temporaire : application PHP et MySQL]
    Test --> Validate[Migrations et contrôle HTTP]
    Validate --> Cleanup[Suppression de l'environnement]
    Manual[Workflow manuel : Rollback Test] --> Previous[Image publiée sélectionnée]
    Previous --> Test
```

- **Application :** conteneur PHP 8.3 ; les ressources front-end sont construites avec Node.js 22.
- **Base de données :** MySQL 8.0, gérée par Docker Compose.
- **CI :** les pull requests et les changements sur `main` déclenchent les vérifications ; la branche protégée exige les jobs `checks` et `build`.
- **Release :** un tag `vX.Y.Z` déclenche les validations, la publication dans GHCR et le déploiement temporaire de l’image publiée, identifiée par son digest.

## Test de retour à une version antérieure

Le workflow manuel **Rollback Test** reçoit le tag d’une image publiée, la redéploie dans un environnement Compose temporaire, exécute les migrations et vérifie la réponse HTTP. L’environnement et ses données sont ensuite supprimés.

Le test a utilisé `v1.0.1` après la publication réussie de `v1.0.2`. Il démontre la sélection et la validation d’une image antérieure. Il ne représente pas un rollback de production : aucun serveur permanent ni trafic utilisateur n’est basculé.

## Résultats et limites

Les releases `v1.0.1` et `v1.0.2` et le test manuel ont réussi. La tentative `v1.0.0` a échoué avant la publication à cause d’un nom d’image invalide ; le nom a été corrigé pour les releases suivantes.

**Conclusion :** la chaîne automatise l’intégration, la publication et le contrôle de santé d’une image. Le retour à une version antérieure est validé en environnement éphémère, mais le projet ne possède pas de plateforme de déploiement persistante.
