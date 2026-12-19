<p align="center"><img src="assets/banner.svg" width="100%" alt="Thim Core System"></p>

<p align="center"><a href="https://github.com/ThimDev/Thim-Core-System/releases/latest/download/ThimCoreSystem.dll"><img src="assets/download.svg" height="56" alt="Télécharger ThimCoreSystem.dll"></a></p>

Thim Core System est un plugin de gestion modulaire pour les serveurs Nova-Life Amboise. Il centralise l'administration, les annonces, les événements, les redémarrages, la maintenance, les statistiques et plusieurs outils de contrôle dans une seule interface.

<p align="center"><img src="assets/features.svg" width="100%" alt="Fonctionnalités"></p>

## Commandes principales

Le préfixe `core` est utilisé par défaut. Il peut être modifié depuis la configuration.

| Commande | Fonction |
| --- | --- |
| `/core panel` | Ouvrir le panneau complet de configuration |
| `/core admin` | Ouvrir le panneau d'administration |
| `/core annonce <message>` | Diffuser une annonce |
| `/core clearlag` | Nettoyer les objets au sol |
| `/core restart [secondes] [raison]` | Programmer un redémarrage |
| `/core maintenance on\|off [raison]` | Gérer le mode maintenance |
| `/core stats` | Afficher les statistiques |
| `/core heure <0-23>` | Régler l'heure de référence |
| `/core meteo <type>` | Modifier la météo |
| `/core reload` | Recharger la configuration |
| `/core aide` | Afficher l'aide et les exemples |
| `/pub [message]` | Publier une annonce d'entreprise |
| `/sondage` | Créer et gérer un sondage |
| `/vote [numéro]` | Participer au sondage actif |
| `/event` | Créer et gérer un événement |
| `/uptime` | Afficher le temps de fonctionnement |
| `/serverinfo` | Afficher l'état du serveur |

## Permissions

Les niveaux d'administration sont configurables séparément pour les commandes et les panneaux. Les commandes destinées aux joueurs peuvent rester publiques ou être limitées selon les besoins du serveur.

## Fichiers de configuration

Le plugin utilise les fichiers suivants :

```text
Plugins/ThimouteCoreSystem/ThimouteCoreSystemConfig.json
Plugins/ThimouteCoreSystem/ThimouteCoreSystemConfig.exemple.json
```

`ThimouteCoreSystemConfig.json` est la configuration active.

`ThimouteCoreSystemConfig.exemple.json` contient un exemple complet et n'est jamais chargé par le plugin.

## Installation

1. Arrête le serveur.
2. Place `ThimCoreSystem.dll` dans le dossier `Plugins`.
3. Redémarre le serveur.

La procédure complète est dans [INSTALLATION.md](INSTALLATION.md).

## Compatibilité

- Nova-Life Amboise
- Plugin serveur autonome, aucune dépendance

## Distribution

La DLL compilée est disponible dans les [Releases](../../releases). Le code source n'est pas publié.

---

<p align="center"><sub>Créé &amp; imaginé par Thimoute · Propulsé par CookYourServ · <a href="https://discord.gg/8DG7AsMDC">Support Discord</a></sub></p>
