# Sillon — téléchargements

Sillon est l'outil de rendez-vous et de suivi des conseillers : budget du client,
simulateurs, synthèse, PowerPoint et suivi des affaires en cours.
Ce dépôt ne contient **que les applications à télécharger**.

## Le plus simple : dans le navigateur, sans rien installer

**→ [Ouvrir Sillon dans le navigateur](https://favereaukevin-creator.github.io/patrimoine-web/)**

Fonctionne sur Mac et sur Windows. Les dossiers restent dans le navigateur de
l'ordinateur utilisé.

## Installer sur Mac

L'application n'est pas signée par un certificat Apple payant : téléchargée
par le navigateur, le Mac la bloque. La méthode ci-dessous évite ce blocage.

1. Ouvrir l'application **Terminal** (touche Cmd + Espace, taper « Terminal », Entrée).
2. Copier la ligne ci-dessous, la coller dans le Terminal, puis appuyer sur Entrée :

```bash
curl -fsSL https://github.com/favereaukevin-creator/patrimoine-telechargements/releases/latest/download/Patrimoine_universal.app.tar.gz | tar xz -C /tmp && rm -rf /Applications/Sillon.app /Applications/Patrimoine.app && mv /tmp/Patrimoine.app /Applications/Sillon.app && open /Applications/Sillon.app
```

Sillon se télécharge, s'installe dans le dossier **Applications** et s'ouvre.
C'est à faire une seule fois : ensuite, Sillon se lance comme n'importe quelle
application et propose ses mises à jour tout seul.

<details>
<summary>Autre méthode : le fichier .dmg</summary>

1. Télécharger le fichier `.dmg` de la **[dernière version](../../releases/latest)**.
2. L'ouvrir et glisser l'application dans le dossier **Applications**.
3. L'ouvrir une première fois : le Mac la bloque. Cliquer sur **Terminé**.
4. Aller dans **Réglages Système → Confidentialité et sécurité**, descendre
   jusqu'au message sur l'application bloquée, cliquer sur **Ouvrir quand même**
   et confirmer.

Si le Mac affiche « l'application est endommagée », utiliser la méthode du
Terminal ci-dessus.
</details>

## Installer sur Windows

1. Télécharger le fichier `.exe` de la **[dernière version](../../releases/latest)**.
2. Le lancer. Si Windows affiche « Windows a protégé votre ordinateur »,
   cliquer sur **Informations complémentaires**, puis **Exécuter quand même**.
3. Suivre l'installation. Dans le menu Démarrer, le raccourci s'appelle
   « Patrimoine » : c'est bien Sillon.

## Les données

Tout reste sur l'ordinateur de chacun. Rien n'est envoyé sur internet,
rien n'est partagé entre postes.

## Les outils

Budget · Une pierre deux coups · SCPI avec versements programmés ·
Épargne immobilier · Résidence principale · Assurance vie · PER ·
Épargne salariale · Fiche client, synthèse et suivi des affaires en cours.

Chaque écran se termine par un encadré « Hypothèses retenues » : il est
fait pour être lu, et au besoin montré au client. Ces projections ne
constituent ni une promesse de rendement, ni un conseil en
investissement personnalisé.
