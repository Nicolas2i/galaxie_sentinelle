# Sentinelle Santé sur le PC : mode d’emploi

Cette aide est aussi dans l’application.

## Démarrer

Sentinelle Santé pour PC montre en grand les mesures prises avec le téléphone, les imprime et les exporte.

Il n’y a rien à installer : ouvrez **Sentinelle-Sante.exe**. Comme le programme n’est pas signé par un éditeur connu, Windows peut afficher un avertissement au premier lancement.

Le PC ne lit pas le tensiomètre : les mesures viennent du téléphone, par le Wi-Fi ou par un fichier.

## Relier le téléphone

1. Sur le téléphone : Sentinelle Santé, Réglages, partie **Ordinateur**, **Activer la synchronisation**. Un code s’affiche.
2. Sur le PC : page **Téléphone**, tapez ce code, puis **Relier**. Laissez l’application ouverte sur le téléphone.
3. Si le téléphone n’est pas trouvé, tapez aussi l’adresse affichée sous le code.

C’est à faire une seule fois. Ensuite, les mesures se copient toutes seules, environ toutes les 20 secondes, quand les deux applications sont ouvertes sur le même Wi-Fi.

La copie va du téléphone vers le PC : rien n’est modifié dans le téléphone.

Une mesure supprimée sur le téléphone est signalée ici, et n’est retirée du PC qu’avec votre accord.

## Importer un fichier

Sans Wi-Fi, passez par un fichier.

1. Sur le téléphone : Réglages, **Exporter toutes les mesures (CSV)**.
2. Copiez le fichier sur le PC avec le câble USB.
3. Déposez-le dans la fenêtre, ou page **Téléphone**, **Choisir le fichier**.

Une mesure déjà présente n’est pas ajoutée deux fois.

## Relevés

Choisissez la personne à gauche, puis la semaine, le mois ou l’année. Les flèches changent de période.

- **G** ou **D** après une tension indique le bras gauche ou droit.
- Un petit **numéro rouge** renvoie à la liste des notes, sous le tableau.
- Les mesures sont rangées en matin, midi et soir.

Toutes les mesures sont affichées. L’application ne calcule aucune moyenne.

## Séries et comparaison

Les séries se créent sur le téléphone. La page **Séries** en montre une à la fois, avec les dates, les heures, la tension et le pouls. Un tiret marque une mesure manquée.

La page **Comparer** place deux séries côte à côte, la plus ancienne à gauche.

## Imprimer et exporter

1. Dans Relevés, Séries ou Comparer, cliquez sur **Imprimer**. Un aperçu s’ouvre et rien n’est encore envoyé à l’imprimante.
2. Vérifiez les pages avec les flèches.
3. Cliquez sur **Imprimer** dans l’aperçu, puis choisissez l’imprimante. **Retour** ou la touche Échap ferme l’aperçu.

- **Courbe dans le PDF et à l’impression** : cochez la case si vous la voulez. Le choix est retenu.
- **Exporter en PDF** et **Exporter en CSV** enregistrent dans le dossier Téléchargements, sans écraser un fichier précédent.
- Le PDF utilise « Microsoft Print to PDF », l’imprimante PDF de Windows. Il ne faut pas la supprimer.

## Sauvegarde et vie privée

- Les mesures restent dans votre session Windows et ne sont jamais envoyées sur Internet.
- Elles ne sont pas chiffrées : une personne qui utilise votre session peut les lire.
- Elles sont dans le dossier `%LOCALAPPDATA%\Sentinelle_Sante`, avec les 20 dernières sauvegardes. Déplacer ou remplacer le programme ne les efface pas.
- Internet sert seulement à chercher les mises à jour.

## Mettre à jour

L’application cherche une nouvelle version une fois par jour, à l’ouverture. La page **Version**, en bas à gauche, permet de chercher tout de suite et de lire les nouveautés.

Rien ne s’installe sans votre clic. L’ancien programme est gardé à côté du nouveau, et le fichier garde son nom.

## En cas de problème

- **Le téléphone n’est pas trouvé** : gardez Sentinelle Santé ouverte à l’écran du téléphone, sur le même Wi-Fi que le PC, et coupez son VPN (WireGuard par exemple).
- **Le code est refusé** : s’il a été changé sur le téléphone, cliquez sur **Oublier ce téléphone**, puis tapez le nouveau.
- **Une ancienne version s’ouvre** : fermez toutes les fenêtres de Sentinelle Santé, puis relancez le bon fichier. Le numéro est en bas à gauche.
- **Le PDF n’est pas créé** : vérifiez que l’imprimante « Microsoft Print to PDF » est présente dans Windows.
- **Une mesure a une mauvaise personne ou une mauvaise note** : corrigez-la sur le téléphone, le PC suivra.

## À savoir

Cette application affiche des mesures. Elle ne donne ni diagnostic ni avis médical : c’est au médecin de les interpréter.

Sentinelle Santé n’est ni faite ni approuvée par Omron.
