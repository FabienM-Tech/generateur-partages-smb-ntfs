<h1 align="center">📁 Générateur de partages SMB/NTFS & droits (ACL)</h1>

<p align="center">
  <em>Créez un dossier partagé et appliquez automatiquement les bons droits à vos groupes, selon le principe du moindre privilège.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white"/>
  <img src="https://img.shields.io/badge/SMB-0078D6?style=flat&logo=windows&logoColor=white"/>
  <img src="https://img.shields.io/badge/NTFS_ACL-0078D6?style=flat&logo=microsoft&logoColor=white"/>
  <img src="https://img.shields.io/badge/Type-Outil_web_HTML-lightgrey?style=flat&logo=html5&logoColor=white"/>
</p>

---

## 📝 En bref

Outil web autonome (fichier `.html`) dédié à la création de **partages de fichiers propres et sécurisés**. Vous indiquez un nom de partage et une liste de **groupes de domaine local (GDL)** déjà existants, avec pour chacun un niveau de droit. L'outil génère un script PowerShell qui crée le dossier, publie le partage SMB et applique les **droits NTFS** correspondants.

Le principe appliqué : le modèle **SMB large + NTFS fin** — le partage SMB donne un accès général aux utilisateurs authentifiés, et ce sont les **droits NTFS** (précis, par groupe) qui portent réellement le contrôle d'accès. Résultat : une gestion des droits lisible, cohérente et respectant le **moindre privilège**.

## ✨ Fonctionnalités

- **Le partage** : nom du partage, préfixe NetBIOS (à défaut `$env:USERDOMAIN`), chemin du dossier sur le serveur (à défaut `C:\Partages\<nom>`), description.
- **Droits par groupe** : une ligne par GDL, au format `NomDuGDL;niveau`. Niveaux acceptés :
  - `lecture` (`r` / `read`)
  - `modification` (`rw` / `change` / `modify`) — valeur par défaut
  - `total` (`full` / contrôle total)
  - Les droits **SMB et NTFS sont alignés automatiquement**.
- Options cochables sur ce que le script doit faire :
  - Créer le **dossier** s'il n'existe pas.
  - Créer / mettre à jour le **partage SMB** (ou NTFS seul).
  - **Retirer « Tout le monde » (Everyone)** du partage SMB.
  - Appliquer le modèle **SMB large + NTFS fin** (ou SMB granulaire par GDL).
  - **Couper l'héritage NTFS** et repartir propre (SYSTEM + Administrateurs en contrôle total, puis les GDL).
- Boutons **Copier** et **Télécharger `.ps1`**.

## ✅ Prérequis

Pour **utiliser l'outil** : un navigateur web. Aucune installation.

Pour **exécuter le script généré** :

- Un serveur de fichiers **Windows Server**.
- Les **groupes de domaine local (GDL)** doivent déjà exister dans l'AD (l'outil ne les crée pas ; utilisez le [Générateur Active Directory](../01-Generateur-Active-Directory) pour cela).
- Une session **PowerShell en administrateur** sur le serveur.

## 🚀 Guide d'utilisation pas à pas

1. **Ouvrez** `Generateur-Partage-SMB-NTFS.html` dans votre navigateur.
2. Renseignez le **nom du partage**, le **préfixe NetBIOS** et, si besoin, le **chemin** et la **description**.
3. Dans la zone des groupes, ajoutez **une ligne par GDL** au format `NomDuGDL;niveau` (ex. `DL-Compta-RW;modification`).
4. Cochez les **options** souhaitées (retrait de Everyone, coupure de l'héritage, etc.).
5. **Copiez** le script ou **téléchargez-le en `.ps1`**.
6. Sur le serveur de fichiers, exécutez-le dans **PowerShell en administrateur**.

## ⚠️ Avertissement

Couper l'héritage NTFS et modifier des ACL peut **révoquer des accès existants**. Testez sur un dossier de test avant d'appliquer à un partage en production, et vérifiez les droits obtenus après exécution.

---

<p align="center"><em>Automatiser · Standardiser · Sécuriser</em></p>
