# MyCustomView

![Plus maintenu](https://img.shields.io/badge/statut-PLUS%20MAINTENU-d1242f?style=for-the-badge)

> [!CAUTION]
> ## ⚠️ CE PLUGIN N'EST PLUS MAINTENU
>
> **Plus aucune version ni aucun correctif ne sera publié. Le code reste disponible tel quel, sans garantie de fonctionnement.**

![GLPI](https://img.shields.io/badge/GLPI-10%20%7C%2011%20%7C%2012-6e7781) ![Licence](https://img.shields.io/badge/licence-GPL%20v3%2B-6e7781)

MyCustomView est un plugin pour GLPI qui personnalise la page d'accueil par groupes : chaque utilisateur choisit les groupes qu'il suit et les tableaux qu'il veut voir, pour une page d'accueil tournée vers le travail de son équipe.

## Ce que fait le plugin

- **Vue par groupes** : la page d'accueil montre les tickets des groupes choisis par l'utilisateur.
- **Tableaux au choix** : tickets à traiter, en cours, en attente, observés, et tâches.
- **Préférence personnelle** : chaque utilisateur règle sa vue dans **Préférences > Vue groupe(s)**.
- **Limite réglable** : l'administrateur fixe le nombre de groupes qu'un utilisateur peut suivre.

## Versions

| GLPI | Branche | Version du plugin | Téléchargement |
|---|---|---|---|
| 12.0.x | [`GLPI_12`](https://jcd-forgejo.francecentral.cloudapp.azure.com/GLPI_PLUGIN_ARCHIVES_JORIS/mycustomview/src/branch/GLPI_12) | 1.2.0 | aucune release |
| 11.0 à 11.2 | [`GLPI_11`](https://jcd-forgejo.francecentral.cloudapp.azure.com/GLPI_PLUGIN_ARCHIVES_JORIS/mycustomview/src/branch/GLPI_11) | 1.1.2 | [MCV-GLPI_11-1.1.2](https://jcd-forgejo.francecentral.cloudapp.azure.com/GLPI_PLUGIN_ARCHIVES_JORIS/mycustomview/releases/tag/MCV-GLPI_11-1.1.2) |
| 10.x | [`GLPI_10`](https://jcd-forgejo.francecentral.cloudapp.azure.com/GLPI_PLUGIN_ARCHIVES_JORIS/mycustomview/src/branch/GLPI_10) | 1.0.5 | [MCV-1.0.5](https://jcd-forgejo.francecentral.cloudapp.azure.com/GLPI_PLUGIN_ARCHIVES_JORIS/mycustomview/releases/tag/MCV-1.0.5) |

Prenez la version qui correspond à votre GLPI : une version prévue pour une série de GLPI ne s'installe pas sur une autre.

## Prérequis

- GLPI : la série indiquée dans le tableau des versions, avec la version de PHP qu'elle demande.
- Aucune autre dépendance.

## Installation

1. Téléchargez l'archive de la version qui correspond à votre GLPI (tableau ci-dessus).
2. Décompressez-la dans le dossier `plugins` de GLPI : le dossier doit s'appeler `mycustomview`.
3. Dans GLPI, ouvrez **Configuration > Plugins**, cliquez sur **Installer**, puis sur **Activer**.

## Documentation

- Aucune documentation en ligne : ce README réunit l'essentiel.

## Licence

Distribué sous licence GNU GPL v3 ou ultérieure. Issu du plugin MyCustomView (© 2023 MyCustomView Development Team), adapté par Joris Reinert. Le texte complet est dans le fichier [LICENSE](LICENSE).
