# Installation de Thim Core System

## Prérequis

- Un serveur Nova-Life Amboise fonctionnel.
- Un accès au dossier `Plugins` du serveur.
- Le fichier `ThimCoreSystem.dll` téléchargé depuis une Release officielle.

## Installation

1. Arrêtez le serveur.
2. Placez `ThimCoreSystem.dll` directement dans le dossier `Plugins`.
3. Redémarrez le serveur.

Au premier lancement, le plugin crée automatiquement :

```text
Plugins/ThimouteCoreSystem/
```

## Fichiers générés

Le dossier contient notamment :

```text
Plugins/ThimouteCoreSystem/ThimouteCoreSystemConfig.json
Plugins/ThimouteCoreSystem/ThimouteCoreSystemConfig.exemple.json
```

`ThimouteCoreSystemConfig.json` est utilisé par le serveur et conserve les réglages actifs.

`ThimouteCoreSystemConfig.exemple.json` sert uniquement de référence. Le plugin ne le charge pas.

Un journal et un historique sont également créés dans le dossier du plugin.

## Configuration en jeu

Connectez-vous avec un compte disposant du niveau d'administration nécessaire, puis exécutez :

```text
/core panel
```

Le panneau donne accès à plus de 125 paramètres modifiables directement en jeu. Il permet d'activer les modules, modifier les permissions, régler les horaires, personnaliser les messages et configurer les différentes fonctions du plugin.

Les changements effectués depuis le panneau sont enregistrés automatiquement dans la configuration active.

Le panneau d'administration est disponible avec :

```text
/core admin
```

## Configuration par fichier

Pour modifier manuellement les réglages :

1. Ouvrez `ThimouteCoreSystemConfig.json`.
2. Modifiez uniquement les paramètres nécessaires.
3. Vérifiez la syntaxe du fichier JSON.
4. Enregistrez le fichier.
5. Exécutez `/core reload` en jeu.

Le serveur peut également être redémarré pour appliquer la configuration.

## Première vérification

Après l'installation :

1. Ouvrez `/core panel`.
2. Vérifiez les niveaux de permission.
3. Activez uniquement les modules nécessaires.
4. Configurez les messages et les horaires.
5. Exécutez `/core stats` et `/serverinfo`.
6. Vérifiez le journal du plugin.

## Mise à jour

1. Arrêtez le serveur.
2. Sauvegardez `Plugins/ThimouteCoreSystem/`.
3. Remplacez uniquement `ThimCoreSystem.dll`.
4. Redémarrez le serveur.
5. Consultez les notes de version avant d'ajouter de nouveaux blocs de configuration.

Ne supprimez pas la configuration active, le journal ou l'historique pendant une mise à jour.

## Désinstallation

1. Arrêtez le serveur.
2. Retirez `ThimCoreSystem.dll` du dossier `Plugins`.
3. Conservez ou supprimez `Plugins/ThimouteCoreSystem/` selon que vous souhaitez garder les données.
4. Redémarrez le serveur.

## Problèmes courants

### Le plugin ne démarre pas

- Vérifiez que `ThimCoreSystem.dll` se trouve directement dans `Plugins`.
- Consultez la console au démarrage.
- Vérifiez que la DLL provient d'une Release officielle.

### Le panneau ne s'ouvre pas

- Vérifiez que le module et le service administrateur sont actifs.
- Vérifiez le niveau d'administration du joueur.
- Vérifiez si le préfixe `core` a été modifié.

### La configuration ne se recharge pas

- Vérifiez la syntaxe de `ThimouteCoreSystemConfig.json`.
- Comparez le bloc concerné avec `ThimouteCoreSystemConfig.exemple.json`.
- Corrigez le fichier puis exécutez `/core reload`.

### Une modification n'est pas sauvegardée

- Vérifiez les droits d'écriture sur `Plugins/ThimouteCoreSystem/`.
- Vérifiez que la configuration active n'est pas vide ou illisible.
- Consultez le journal du plugin pour connaître le réglage refusé.

## Crédits

Développé par Thimoute.

Proposé et mis en avant par CookYourServ.

Support : https://discord.gg/4T2pZX9kYu
