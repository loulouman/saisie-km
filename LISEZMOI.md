# Saisie km – mise en route

À chaque enregistrement, l'appli ajoute une ligne à la fin de la première feuille de `saisie_km.xlsx` :
- A : numéro de la voiture (le dernier numéro utilisé est retenu sur le téléphone, et les numéros déjà présents dans le fichier sont proposés) ;
- B : date et heure de la saisie (automatique, format jj/mm/aaaa hh:mm) ;
- C : kilomètres du compteur.

L'appli affiche le dernier relevé de la voiture et demande une confirmation si le nouveau kilométrage est plus bas.

## 1. GitHub
Créer un nouveau dépôt public `saisie-km`, y déposer ces fichiers, puis Settings → Pages → Branch `main` → Save.
Adresse : https://loulouman.github.io/saisie-km/

## 2. Entra ID (on réutilise l'appli « Heures sup »)
- Authentification → Application monopage → Ajouter un URI : `https://loulouman.github.io/saisie-km/`
- Autorisations de l'API → Ajouter → Microsoft Graph → Délégué → `Files.ReadWrite.All` → puis « Accorder un consentement d'administrateur ».

## 3. Partager le fichier
Dans OneDrive, partager `saisie_km.xlsx` en **modification** avec les salariés concernés. Dans l'appli, ils le trouvent avec le bouton « Partagés avec moi ».

## Bon à savoir
Comme pour Heures sup, l'appli ne peut pas écrire si le fichier est ouvert dans Excel 2016 sur un PC.
