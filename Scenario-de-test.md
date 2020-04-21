Campagne de test du 20/04/2020

☐  ☑ 
:white_check_mark: :white_medium_square: :ballot_box_with_check: :heavy_check_mark: :x: :negative_squared_cross_mark: 

# Préambule

- arrêt de girder et mongo
- suppression répertoire mongo + assestore girder
- désinstallation plugin vip
- installation plugin vip
  - `pip install git+https://github.com/axlbonnet/VIP-girder-plugin.git@useVipExternalStorage`
  - `girder build`
- démarage mongo
  - `mongod --dbpath ~/data/ &`
- démarage girder
  - `nohup girder serve &`
- création 1er compte admin
- création 2e compte non admin
- en tant qu'admin
  - création de 2 collections, publiques, avec droits transmis aux sous dossiers
- hiérarchie des collections :
  - folder-c-root1
    - folder-c-r1-level1-1
      - folder-c1-r1-l2-11
        - item without file
        - item with 1 file
        - item with 2 files
      - folder-c1-r1-l2-12
        - item
      - folder-c1-r1-l2-13
        - item
      - item
    - folder-c-r1-level1-2
      - folder-c1-r1-l2-21
        - item
      - folder-c1-r1-l2-22
        - item
    - item
  - folder-c-root2
    - item
- en tant qu'user
  - création d'une hiérarchie de fichier dans ses répertoires personnel `Private` et `Public`

# Scénario de test

## Configuration de la clé api vip -- base

### En tant user (pas de clé configuré)
- page d'accueil
  - pas de menu 'My executions' en haut à droite :heavy_check_mark:
- aller dans 'My account>VIP API Key'
  - onglet bien visible :heavy_check_mark:
- Faire F5
  - affichage sur le bon onglet :heavy_check_mark:
- avec une external storage mauvais dans la page de config du plugin (ce qui est le cas par défaut)
- saisie de la bonne clé api 
  - menu 'my execution' toujours absent :heavy_check_mark:
  - affichage erreur :heavy_check_mark:
- F5
  - clé vide :heavy_check_mark:
  - menu 'my execution' toujours absent :heavy_check_mark:
- bien configurer l'external storage dans la config du plugin (passer temporairement en admin)
- saisie d'une mauvaise clé api 
  - menu 'my execution' toujours absent :heavy_check_mark:
  - affichage erreur :heavy_check_mark:
- F5
  - clé vide :heavy_check_mark:
  - menu 'my execution' toujours absent :heavy_check_mark:
- saisie de la bonne clé api 
  - message succès :heavy_check_mark:
  - menu 'my execution' visible :heavy_check_mark:
- F5
  - la bonne clé toujours présente :heavy_check_mark:
  - menu 'my execution' toujours visible :heavy_check_mark:

## Configuration de la clé api vip -- gestion des problème

### En tant user, avec une configuration ok (suite tests précédents)
- mal configurer l'external storage dans la config du plugin (passer temporairement en admin)
- aller sur l'onglet de config de la clé api
  - affichage warning :heavy_check_mark:
- bien configurer l'external storage dans la config du plugin (passer temporairement en admin)
- supprimer la config de la clé girder sur vip
- aller sur l'onglet de config de la clé api
  - affichage warning, invitation à update :heavy_check_mark:
- cliquer update
  - succès :heavy_check_mark:
  - pas de message après F5 :heavy_check_mark:
- supprimer la clé girder dans l'onglet 'API Keys' (le 3e)
- F5 et aller sur l'onglet de config de la clé api
  - affichage warning, invitation à update :heavy_check_mark:
- cliquer update
  - succès :heavy_check_mark:
  - pas de message après F5 :heavy_check_mark:
- ajouter une 2e clé girder avec le même nom dans l'onglet 'API Keys'
- F5 et aller sur l'onglet de config de la clé api
  - pas de message (car la clé configurée sur vip est toujours ok) :heavy_check_mark:
- effacer la clé (champs vide)
  - menu 'my execution' disparait :heavy_check_mark:
  - aprés F5 
    - champs toujours vide :heavy_check_mark:
    - menu 'my execution' toujours absent :heavy_check_mark:
- reconfigurer la bonne clé
  - juste la bonne nouvelle clé dans l'onglet des clés girder (les autres ont été supprimés) :heavy_check_mark:
  - menu 'my execution' visible :heavy_check_mark:
  - toujours ok après F5 :heavy_check_mark:
- changer le nom de la clé girder dans l'onglet 'API Keys'
- F5 et aller sur l'onglet de config de la clé api
  - affichage warning, invitation à update :heavy_check_mark:
- cliquer update
  - succès :heavy_check_mark:
  - pas de message après F5 :heavy_check_mark:
- supprimer et recréer la clé girder dans l'onglet 'API Keys' (avec token d'un jour)
- F5 et aller sur l'onglet de config de la clé api
  - affichage warning, invitation à update :heavy_check_mark:
- cliquer update
  - succès :heavy_check_mark:
  - pas de message après F5 :heavy_check_mark:
- désactiver la clé girder dans l'onglet 'API Keys'
- F5 et aller sur l'onglet de config de la clé api
  - affichage warning, invitation à update :heavy_check_mark:
- cliquer update
  - succès :heavy_check_mark:
  - pas de message après F5 :heavy_check_mark:
- supprimer la durée de la clé girder dans l'onglet 'API Keys'
- F5 et aller sur l'onglet de config de la clé api
  - affichage warning, invitation à update :heavy_check_mark:
- cliquer update
  - succès :heavy_check_mark:
  - pas de message après F5 :heavy_check_mark:
- mettre une durée de 2 jours pour la clé girder dans l'onglet 'API Keys'
- F5 et aller sur l'onglet de config de la clé api
  - affichage warning, invitation à update :heavy_check_mark:
- cliquer update
  - succès :heavy_check_mark:
  - pas de message après F5 :heavy_check_mark:
- modifier les droits pour la clé girder dans l'onglet 'API Keys' : tout sauf read
- F5 et aller sur l'onglet de config de la clé api
  - affichage warning, invitation à update :heavy_check_mark:
- cliquer update
  - succès :heavy_check_mark:
  - pas de message après F5 :heavy_check_mark:
- modifier les droits pour la clé girder dans l'onglet 'API Keys' : tout sauf write
- F5 et aller sur l'onglet de config de la clé api
  - affichage warning, invitation à update :heavy_check_mark:
- cliquer update
  - succès :heavy_check_mark:
  - pas de message après F5 :heavy_check_mark:
- modifier les droits pour la clé girder dans l'onglet 'API Keys' : juste read and write
- F5 et aller sur l'onglet de config de la clé api
  - pas de message après F5 :heavy_check_mark:
- regénérer une clé api sur vip
- F5 sur girder et aller sur l'onglet de config de la clé api
  - affichage warning, invitation à changer la clé :heavy_check_mark:
- saisir la nouvelle clé cliquer update
  - succès :heavy_check_mark:
  - pas de message après F5 :heavy_check_mark:
  - la clé girder dans l'onglet 'API Keys' est toujours la même, juste les droits read and write :heavy_check_mark:

## Navigation / présence des fusées

### En tant qu'admin
- Configurer la collection n°1 avec son id dans la page de config du plugin
  - succès :heavy_check_mark:
  - id toujours présent après F5 :heavy_check_mark:
- Configurer l'id de l'utilisateur non admin dans la liste des collections dans la page de config du plugin (poun vérifier qu'il n'y a pas d'effet de bord)
  - succès :heavy_check_mark:
  - ids toujours présent après F5 :heavy_check_mark:

### En tant qu'anonyme (pas connecté)
- faire F5 pour recharger la conf
- Naviguer dans la collection n°1 
  - pas de fusée dans la vue collection>dossier :heavy_check_mark:
  - pas de fusée dans la vue dossier :heavy_check_mark:
  - pas de fusée dans la vue item :heavy_check_mark:
  - jamais d'erreur :heavy_check_mark:
- Naviguer dans la collection n°2
  - pas de fusée dans la vue collection>dossier :heavy_check_mark:
  - pas de fusée dans la vue dossier :heavy_check_mark:
  - pas de fusée dans la vue item :heavy_check_mark:
  - jamais d'erreur :heavy_check_mark:

### En tant qu'user (avec config ok)
- Naviguer dans la collection n°2 (pas configuré) 
  - pas de fusée dans la vue collection>dossier :heavy_check_mark:
  - pas de fusée dans la vue dossier :heavy_check_mark:
  - pas de fusée dans la vue item :heavy_check_mark:
  - jamais d'erreur :heavy_check_mark:
- Naviguer dans la collection n°1 (configuré) 
  - des fusées dans la vue collection>dossier :heavy_check_mark:
  - des fusées dans la vue dossier :heavy_check_mark:
  - des fusées dans la vue item :heavy_check_mark:
  - pas d'option 'application' en activant des checkboxs :heavy_check_mark:
  - jamais d'erreur :heavy_check_mark:
- Naviguer dans ses dossiers utilisateur (configuré mais pas supporté) 
  - pas de fusée dans la vue collection>dossier :heavy_check_mark:
  - pas de fusée dans la vue dossier :heavy_check_mark:
  - pas de fusée dans la vue item :heavy_check_mark:
  - jamais d'erreur :heavy_check_mark:

### En tant qu'user
- supprimer la clé api vip dans 'My Account'
- Naviguer dans la collection n°2 (pas configuré) 
  - pas de fusée dans la vue collection>dossier :heavy_check_mark:
  - pas de fusée dans la vue dossier :heavy_check_mark:
  - pas de fusée dans la vue item :heavy_check_mark:
  - jamais d'erreur :heavy_check_mark:
- Naviguer dans la collection n°1 (configuré) 
  - pas de fusée dans la vue collection>dossier :heavy_check_mark:
  - pas de fusée dans la vue dossier :heavy_check_mark:
  - pas de fusée dans la vue item :heavy_check_mark:
  - jamais d'erreur :heavy_check_mark:
- Naviguer dans ses dossiers utilisateur (configuré mais pas supporté) 
  - pas de fusée dans la vue collection>dossier :heavy_check_mark:
  - pas de fusée dans la vue dossier :heavy_check_mark:
  - pas de fusée dans la vue item :heavy_check_mark:
  - jamais d'erreur :heavy_check_mark:
- faire les même vérification après F5 :heavy_check_mark:

## Ouverture liste applications -- navigation vue collection>folder

### En tant qu'utilisateur avec config OK
- clicker sur une fusée sur un item sans fichier
  - affichage warning :heavy_check_mark:
- clicker sur une fusée sur un item avec plus d'un fichier
  - affichage d'une modal invitant à aller voir l'item :heavy_check_mark:
  - clicker cancel
    - fermeture modal :heavy_check_mark:
  - ré-ouvrir la modal, accepter
    - redirection vers l'item :heavy_check_mark:
- clicker sur une fusée sur un item avec 1 fichier dans une vue collection>folder
  - ouverture de la modal, avec la liste des pipelines, avec les versions triés :heavy_check_mark:
  - l'url est changée :heavy_check_mark:
- fermeture modal
  - modal fermée, bonne url, retour arriére ne renvoit pas sur la modale :heavy_check_mark:
- réouverture et clic à coté de la modale
  - modal fermée, bonne url, retour arriére ne renvoit pas sur la modale :heavy_check_mark:
- réouverture modale et F5
  - affichage modal, url ok :heavy_check_mark:
- fermeture modal
  - modal fermée, bonne url, retour arriére ne renvoit pas sur la modale :heavy_check_mark:
- réouverture modale
  - affichage modal, url ok :heavy_check_mark:
- Back
  - modal fermée, bonne url :heavy_check_mark:
- Forward
  - affichage modal, url ok :heavy_check_mark:
- fermeture modal
  - modal fermée, bonne url, retour arriére ne renvoit pas sur la modale :heavy_check_mark:
- réouverture
  - affichage modal, url ok :heavy_check_mark:
- saisi url home girder et back
  - affichage modal, url ok :heavy_check_mark:
- fermeture modal
  - modal fermée, bonne url :heavy_check_mark:
- Forward, Back
  - home girder puis vue dossier, pas de modal, urls ok :heavy_check_mark:
- saisi url google et back
  - affichage modal, url ok :heavy_check_mark:
- fermeture modal
  - modal fermée, bonne url :heavy_check_mark:
- Forward, Back
  - google puis vue dossier, pas de modal, urls ok :heavy_check_mark:

## Ouverture liste applications -- navigation vue folder

### En tant qu'utilisateur avec config OK

- idem précédent :heavy_check_mark:

## Ouverture liste applications -- navigation vue item

### En tant qu'utilisateur avec config OK

- idem précédent (sauf clic focément sur fichier ok) :heavy_check_mark:

## Ouverture liste applications -- cas d'erreur

### En tant qu'utilisateur avec config OK
- mal configurer l'exteral storage (en tant qu'admin)
- clicker sur la fusée sur un item valide
  - message d'erreur, pas de modal, bonne url :heavy_check_mark:
- bien configurer l'exteral storage (en tant qu'admin)
- faire F5 pour recharger la conf
- supprimer la configuration de la clé girder sur vip
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- faire update dans config de clé vip, puis supprimer la clé girder dans l'onglet des clés girder
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- créer une clé girder ok dans l'onglet des clés girder
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- faire update dans config de clé vip, puis changer le nom de la clé girder dans l'onglet des clés girder
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- faire update dans config de clé vip, puis désactiver la clé girder dans l'onglet des clés girder
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- réactiver puis enlever la durée de la clé girder dans l'onglet des clés girder
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- mettre une durée de 2 jour sur la clé girder dans l'onglet des clés girder
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- mettre une durée de 1 jour sur la clé girder dans l'onglet des clés girder, puis mettre tous les droits sauf read
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- mettre tous les droits sauf write
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- mettre juste les droits read et write
- clicker sur la fusée sur un item valide
  - modale s'ouvre bien :heavy_check_mark:

## Ouverture liste applications -- Saisie url -- vue collection>folder
- url format `collection/:id/folder/:id/item/:id/file/:id'?dialog=vip-pipelines`

### En tant qu'utilisateur avec config OK
- sans parametre dialog ou avec autre chose que "vip-pipelines"
  - erreur, pas de modal, vue ok :heavy_check_mark:
- si external storage mal configuré (en tant qu'admin)
  - erreur, pas de modal, vue ok :heavy_check_mark:
- re bien configurer external storage (en tant qu'admin)
- en tant que non connecté
  - erreur, pas de modal, vue ok :heavy_check_mark:
- se reconnecter avec user, supprimer la clé api vip
  - erreur, pas de modal, vue ok :heavy_check_mark:
- reconfigurer la clé api vip
- sur une collection qui n'existe pas
  - erreur girder :heavy_check_mark:
- sur une collection non configurée
  - erreur, pas de modal, vue ok :heavy_check_mark:
- sur un folder qui n'existe pas
  - erreur girder :heavy_check_mark:
- sur un item qui n'existe pas
  - erreur, pas de modal, vue ok :heavy_check_mark:
- sur un item d'une collection non configurée
  - erreur, pas de modal, vue ok :heavy_check_mark:
- sur un fichier que existe dans un autre item
  - erreur, pas de modal, vue ok :heavy_check_mark:
- sur un fichier que n'existe pas
  - erreur, pas de modal, vue ok :heavy_check_mark:
- si tout ok
  - modal s'affiche, url ok :heavy_check_mark:
- fermeture modal
  - modal fermée, bonne url, retour arriére ne renvoit pas sur la modale :heavy_check_mark:
  - les fusées sont bien là :heavy_check_mark:
- naviguer dans un autre item, ouvrir la modal sur un autre fichier 
  - pas d'erreur :heavy_check_mark:


## Ouverture liste applications -- Saisie url -- vue folder
- url format `folder/:id/item/:id/file/:id'?dialog=vip-pipelines`

### En tant qu'utilisateur avec config OK
- sans parametre dialog ou avec autre chose que "vip-pipelines"
  - erreur, pas de modal, vue ok :heavy_check_mark:
- si external storage mal configuré (en tant qu'admin)
  - erreur, pas de modal, vue ok :heavy_check_mark:
- re bien configurer external storage (en tant qu'admin)
- en tant que non connecté
  - erreur, pas de modal, vue ok :heavy_check_mark:
- sur un folder qui n'existe pas
  - erreur girder :heavy_check_mark:
- sur un folder d'une collection non configurée
  - erreur, pas de modal, vue ok :heavy_check_mark:
- sur un item qui n'existe pas
  - erreur, pas de modal, vue ok :heavy_check_mark:
- sur un fichier que existe dans un autre item
  - erreur, pas de modal, vue ok :heavy_check_mark:
- sur un fichier que n'existe pas
  - erreur, pas de modal, vue ok :heavy_check_mark:
- si tout ok
  - modal s'affiche, url ok :heavy_check_mark:
- fermeture modal
  - modal fermée, bonne url, retour arriére ne renvoit pas sur la modale :heavy_check_mark:
  - les fusées sont bien là :heavy_check_mark:
- naviguer dans un autre item, ouvrir la modal sur un autre fichier 
  - pas d'erreur :heavy_check_mark:


## Ouverture liste applications -- Saisie url -- vue item
- url format `item/:id/file/:id'?dialog=vip-pipelines`

### En tant qu'utilisateur avec config OK
- sans parametre dialog ou avec autre chose que "vip-pipelines"
  - erreur, pas de modal, vue ok :heavy_check_mark:
- si external storage mal configuré (en tant qu'admin)
  - erreur, pas de modal, vue ok :heavy_check_mark:
- re bien configurer external storage (en tant qu'admin)
- en tant que non connecté
  - erreur, pas de modal, vue ok :heavy_check_mark:
- sur un item qui n'existe pas
  - erreur girder :heavy_check_mark:
- sur un fichier que existe dans un autre item
  - erreur, pas de modal, vue ok :heavy_check_mark:
- sur un fichier que n'existe pas
  - erreur, pas de modal, vue ok :heavy_check_mark:
- si tout ok
  - modal s'affiche, url ok :heavy_check_mark:
- fermeture modal
  - modal fermée, bonne url, retour arriére ne renvoit pas sur la modale :heavy_check_mark:
  - les fusées sont bien là :heavy_check_mark:
- ouvrir la modal sur un autre fichier 
  - pas d'erreur :heavy_check_mark:



## execution pipeline -- vue collection>folder

### En tant qu'utilisateur avec config OK
- sur un pipeline avec un seul fichier sans valeur par défaut (Grep Test)
  - modale ok :heavy_check_mark:
  - dossier utilisateur avec bonne hiérarchie :heavy_check_mark:
  - onglets paramètres ok :heavy_check_mark:
  - url ok :heavy_check_mark:
  - bouton 'execute' activé :heavy_check_mark:
- sur un pipeline sans fichier et avec un espace dans le nom (Coil caracterization)
  - modale ok :heavy_check_mark:
  - dossier utilisateur avec bonne hiérarchie :heavy_check_mark:
  - onglets paramètres ok :heavy_check_mark:
  - bouton 'execute' activé :heavy_check_mark:
  - url ok :heavy_check_mark:
- sur un pipeline avec plusiers fichier sans valeur par défaut (epylepsie test)
  - modale s'affiche :heavy_check_mark:
  - message d'erreur :heavy_check_mark:
  - bouton 'execute' désactivé :heavy_check_mark:
  - url ok :heavy_check_mark:
- fermeture modal
  - modal fermée, bonne url, retour arriére ne renvoit pas sur la modale :heavy_check_mark:
- Back
  - modal sélection pipeline, bonne url :heavy_check_mark:
- Forward
  - vie dossier, url ok :heavy_check_mark:
- réouverture modale et F5
  - affichage modal, url ok :heavy_check_mark:
- fermeture modal
  - modal fermée, bonne url
- Back
  - modal sélection pipeline, bonne url :heavy_check_mark:
- Back
  - vue dossier, bonne url :heavy_check_mark:
- Forward
  - modal sélection pipeline, bonne url :heavy_check_mark:
- Forward
  - modal execution pipeline, bonne url :heavy_check_mark:

## execution pipeline -- navigation vue folder

### En tant qu'utilisateur avec config OK

- idem précédent :heavy_check_mark:

## execution pipeline -- navigation vue item

### En tant qu'utilisateur avec config OK

- idem précédent (sauf clic focément sur fichier ok) :heavy_check_mark:

## execution pipeline -- cas d'erreur

### En tant qu'utilisateur avec config OK
- mal configurer l'exteral storage (en tant qu'admin)
- clicker sur la fusée sur un item valide
  - message d'erreur, pas de modal, bonne url :heavy_check_mark:
- bien configurer l'exteral storage (en tant qu'admin)
- faire F5 pour recharger la conf
- supprimer la configuration de la clé girder sur vip
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- faire update dans config de clé vip, puis supprimer la clé girder dans l'onglet des clés girder
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- créer une clé girder ok dans l'onglet des clés girder
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- faire update dans config de clé vip, puis changer le nom de la clé girder dans l'onglet des clés girder
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- faire update dans config de clé vip, puis désactiver la clé girder dans l'onglet des clés girder
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- réactiver puis enlever la durée de la clé girder dans l'onglet des clés girder
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- mettre une durée de 2 jour sur la clé girder dans l'onglet des clés girder
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- mettre une durée de 1 jour sur la clé girder dans l'onglet des clés girder, puis mettre tous les droits sauf read
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- mettre tous les droits sauf write
- clicker sur la fusée sur un item valide
  - warning, pas de modal, bonne url :heavy_check_mark:
- mettre juste les droits read et write
- clicker sur la fusée sur un item valide
  - modale s'ouvre bien :heavy_check_mark:





























# Tests à effectuer

## Menu execution

- cle api configuré
  - => menu 'My executions' visible ☐ ☑
- pas de clé api
	=> menu absent
- pas d'utilisateur connecté
	=> menu absent

Dans 'my account'
##############
- le bon onglet s'affiche après un F5
** vérification de la config au moment de l'affichage
- si external storage mal configuré
	=> affichage erreur
- si exteral storage OK mais pas de clé configuré sur vip
	=> erreur, invitation update
- si clé vip ok mais pas de clé dans girder
	=> erreur, invitation update
- si clé vip ok et clé sur girder avec le bon nom mauvaise valeur
	=> erreur, invitation update
- si clé vip ok et clé sur girder mais avec le mauvais nom
	=> erreur, invitation update
- si clé vip ok et clé girder bon nom et bonne valeur
	- si clé pas active
		=> erreur, invitation update
	- si clé sans durée
		=> erreur, invitation update
	- si clé avec durée > 1 jour
		=> erreur, invitation update
	- si clé sans le droit read
		=> erreur, invitation update
	- si clé sans le droit write
		=> erreur, invitation update
	- si clé avec tous les droits
		=> OK, rien n'est affiché
	- si clé juste les droits read et write
		=> OK, rien n'est affiché
** effacement de clé
- champs vide (effacement de clé)
	=> menu 'my execution' disparait
	- aprés F5 
		=> champs toujours vide
		=> menu 'my execution' toujours absent
** ajout de clé
- si external storage mal configuré
	=> menu 'my execution' toujours absent
	=> affichage erreur
	=> clé pas changé après F5 (toujours pas menu 'my execution)
- si external storage ok mais clé api mauvaise
	=> menu 'my execution' toujours absent
	=> affichage erreur
	=> clé pas changé après F5 (toujours pas menu 'my execution)
- si external storage ok mais plusieurs clé api girder avec le bon nom
	=> juste la bonne nouvelle clé l'onglet de base girder (les autres ont été supprimés)
	=> cette clé est OK (tous les droits, token d'un jour)
	=> menu 'my execution' visible
	=> la clé est bien configuré dans VIP
	- après F5
		=> changement bien pris en compte (menu 'my execution' visible)
		=> juste la bonne nouvelle clé l'onglet de base girder

- si external storage ok et aucune clé api girder avec le bon nom
	=> idem précédent

- si external storage ok une clé api girder avec le bon nom mais pas active
- si external storage ok une clé api girder avec le bon nom mais sans durée
- si external storage ok une clé api girder avec le bon nom mais avec durée > 1 jour
- si external storage ok une clé api girder avec le bon nom mais sans le droit read
- si external storage ok une clé api girder avec le bon nom mais sans le droit write
	=> juste la bonne nouvelle clé l'onglet de base girder (la 1ere supprimée)
	=> cette clé est OK (tous les droits, token d'un jour)
	=> menu 'my execution' visible
	=> la clé est bien configuré dans VIP
	- après F5
		=> changement bien pris en compte (menu 'my execution' visible)
		=> juste la bonne nouvelle clé l'onglet de base girder
- si external storage ok une clé api girder OK (tous les droits, token d'un jour)
	=> la clé girder est restée la même
	=> la clé est bien configuré dans VIP
	=> menu 'my execution' visible
	- après F5
		=> changement bien pris en compte (menu 'my execution' visible)
		=> juste la bonne nouvelle clé l'onglet de base girder
- si external storage ok une clé api girder OK (juste droits read and write, token d'un jour)
	=> idem précédent


Exploration, liste d'item, vue collection>folder (les 2 dans l'url)
##############
- en tant qu'anonyme, pas de fusée sur une collection OK
- avec un utilisateur non admin avec la clé api
	- pas de fusée chez un utilisateur dont l'id est configuré dans les collections ok
	- pas de fusée sur une collection non configurée
	- fusée ok sur une collection ok, à différents niveaux
- avec un utilisateur non admin sans clé api clé api
	- pas de fusée chez un utilisateur dont l'id est configuré dans les collections ok
	- pas de fusée sur une collection non configurée
	- pas de fusée sur une collection ok, à différents niveaux


Exploration, liste d'item, vue juste folder (pas de collection dans l'url)
##############
idem précédent

Exploration d'un item
##############
idem précédent

Click fusée dans liste d'item
##############
- sur un item sans fichier
	=> message d'info
- sur un item avec + d'un fichier
	=> modal d'info
	- annuler d'abord puis accepter et vérifier la redirection
- sur un item avec un fichier (avec config des clés ok)
	=> affichage modal de liste des pipelines


Click fusée dans vue item avec liste de fichiers
##############
- avec config des clés ok
	=> affichage modal de liste des pipelines
	=> changement url
- fermeture modal
	=> modal fermée, bonne url, pas de retour arriére possible 
- réouverture et clic à coté de la modale
	=> modal fermée, bonne url, pas de retour arriére possible 
- F5
	=> affichage modal, url ok
	- fermeture modal
		=> modal fermée, bonne url, pas de retour arriére possible 
- Back
	=> ???	
- réouverture, back, forward
	=> modal fermée, bonne url, pas de retour arriére possible 
- réouverture, saisi url home girder et back
	=> ???
- réouverture, saisi url google et back
	=> ???
- si external storage mal configuré
	=> affichage erreur
- si exteral storage OK mais pas de clé configuré sur vip
- si clé vip ok mais pas de clé dans girder
- si clé vip ok et clé sur girder avec le bon nom mauvaise valeur
- si clé vip ok et clé sur girder mais avec le mauvais nom
- si clé vip ok et clé girder bon nom et bonne valeur
	- si clé pas active
	- si clé sans durée
	- si clé avec durée > 1 jour
	- si clé sans le droit read
	- si clé sans le droit write
		=> warning, modal fermée, bonne url, pas de retour arriére possible 

Click fusée dans liste d'item, vue collection>folder (les 2 dans l'url)
##############
- avec config des clés ok
	=> affichage modal de liste des pipelines
	=> changement url
- fermeture modal
	=> modal fermée, bonne url, pas de retour arriére possible 
- réouverture et clic à coté de la modale
	=> modal fermée, bonne url, pas de retour arriére possible 
- F5
	=> affichage modal, url ok
	- fermeture modal
		=> modal fermée, bonne url, pas de retour arriére possible 
- Back
	=> ???	
- réouverture, back, forward
	=> modal fermée, bonne url, pas de retour arriére possible 
- réouverture, saisi url home girder et back
	=> ???
- réouverture, saisi url google et back
	=> ???


Click fusée dans liste d'item, vue juste folder (pas de collection dans l'url)
##############
- avec config des clés ok
	=> affichage modal de liste des pipelines
	=> changement url
- fermeture modal
	=> modal fermée, bonne url, pas de retour arriére possible 
- réouverture et clic à coté de la modale
	=> modal fermée, bonne url, pas de retour arriére possible 
- F5
	=> affichage modal, url ok
	- fermeture modal
		=> modal fermée, bonne url, pas de retour arriére possible 
- Back
	=> ???	
- réouverture, back, forward
	=> modal fermée, bonne url, pas de retour arriére possible 
- réouverture, saisi url home girder et back
	=> ???
- réouverture, saisi url google et back
	=> ???


Saisie url 'item/:id/file/:id'?dialog=vip-pipelines
############
- sans parametre dialog ou avec autre chose que "vip-pipelines"
	=> erreur, verif url
- si external storage mal configuré
	=> affichage erreur
- en tant que non connecté
	=> erreur, verif url
- avec une clé non configurée
	=> erreur, verif url
- sur un item qui n'existe pas
	=> erreur, verif url
- sur un item d'une collection non configurée
	=> erreur, verif url
- sur un fichier que existe dans un autre item
	=> erreur, verif url
- sur un fichier que n'existe pas
	=> erreur, verif url
- si tout ok
	=> modal s'affiche, url ok
- fermeture modal
	=> modal fermée, bonne url, pas de retour arriére possible 
	=> les fusées sont bien là
- naviguer dans un autre item, ouvrir la modal sur un autre fichier 


Saisie url 'collection/:id/folder/:id/item/:id/file/:id'?dialog=vip-pipelines
############
- sans parametre dialog ou avec autre chose que "vip-pipelines"
	=> erreur, verif url
- si external storage mal configuré
	=> affichage erreur
- en tant que non connecté
	=> erreur, verif url
- avec une clé non configurée
	=> erreur, verif url
- sur une collection qui n'existe pas
	=> erreur, verif url
- sur une collection non configurée
	=> erreur, verif url
- sur un folder qui n'existe pas
	=> erreur, verif url
- sur un folder d'une autre collection
	=> erreur, verif url
- sur un item qui n'existe pas
	=> erreur, verif url
- sur un item d'un autre folder
	=> erreur, verif url
- sur un fichier que n'existe pas
	=> erreur, verif url
- sur un fichier d'un autre item
	=> erreur, verif url
- si tout ok
	=> modal s'affiche, url ok
- fermeture modal
	=> modal fermée, bonne url, pas de retour arriére possible 
- naviguer dans un autre item, ouvrir la modal sur un autre fichier 


Saisie url 'folder/:id/item/:id/file/:id'?dialog=vip-pipelines
############
- sans parametre dialog ou avec autre chose que "vip-pipelines"
	=> erreur, verif url
- si external storage mal configuré
	=> affichage erreur
- en tant que non connecté
	=> erreur, verif url
- avec une clé non configurée
	=> erreur, verif url
- sur un folder qui n'existe pas
	=> erreur, verif url
- sur un folder d'une collection non configurée
	=> erreur, verif url
- sur un item qui n'existe pas
	=> erreur, verif url
- sur un item d'un autre folder
	=> erreur, verif url
- sur un fichier que n'existe pas
	=> erreur, verif url
- sur un fichier d'un autre item
	=> erreur, verif url
- si tout ok
	=> modal s'affiche, url ok
- fermeture modal
	=> modal fermée, bonne url, pas de retour arriére possible 
- naviguer dans un autre item, ouvrir la modal sur un autre fichier 


Selection d'un pipeline
##############
- avec config des clés ok, et pipeline avec un seul fichier d'entrée
	=> affichage modal de lancement
	=> dossiers utilisateurs ok
	=> onglets paramètre ok
- avec config des clés ok, et pipeline avec plusieurs fichiers d'entrée
	=> affichage modal de lancement avec erreur


Selection d'un pipeline dans vue item avec liste de fichiers
##############
- config ok
- fermeture modal
	=> modal fermée, bonne url, pas de retour arriére possible 
- réouverture et clic à coté de la modale
	=> modal fermée, bonne url, pas de retour arriére possible 
- F5
	=> affichage modal, url ok
	- fermeture modal
		=> modal fermée, bonne url, pas de retour arriére possible 
- Back
	=> ???	
- réouverture, back, forward
	=> ???
- réouverture, saisi url home girder et back
	=> ???
- réouverture, saisi url google et back
	=> ???
- si external storage mal configuré
	=> affichage erreur
- si exteral storage OK mais pas de clé configuré sur vip
- si clé vip ok mais pas de clé dans girder
- si clé vip ok et clé sur girder avec le bon nom mauvaise valeur
- si clé vip ok et clé sur girder mais avec le mauvais nom
- si clé vip ok et clé girder bon nom et bonne valeur et pas active

Selection d'un pipeline dans liste d'item, vue collection>folder (les 2 dans l'url)
##############
- config ok
- fermeture modal
	=> modal fermée, bonne url, pas de retour arriére possible 
- réouverture et clic à coté de la modale
	=> modal fermée, bonne url, pas de retour arriére possible 
- F5
	=> affichage modal, url ok
	- fermeture modal
		=> modal fermée, bonne url, pas de retour arriére possible 
- Back
	=> ???	
- réouverture, back, forward
	=> ???
- réouverture, saisi url home girder et back
	=> ???
- réouverture, saisi url google et back
	=> ???


Selection d'un pipeline dans liste d'item, vue juste folder (pas de collection dans l'url)
##############
- config ok
- fermeture modal
	=> modal fermée, bonne url, pas de retour arriére possible 
- réouverture et clic à coté de la modale
	=> modal fermée, bonne url, pas de retour arriére possible 
- F5
	=> affichage modal, url ok
	- fermeture modal
		=> modal fermée, bonne url, pas de retour arriére possible 
- Back
	=> ???	
- réouverture, back, forward
	=> ???
- réouverture, saisi url home girder et back
	=> ???
- réouverture, saisi url google et back
	=> ???


Saisie url 'item/:id/file/:id'?dialog=vip-launch&dialogid=pipelineid
############
- sans parametre dialog ou avec autre chose que "vip-pipelines"
	=> erreur, verif url
- si external storage mal configuré
	=> affichage erreur
- sur un item qui n'existe pas
	=> erreur, verif url
- sur un fichier que n'existe pas
	=> erreur, verif url
- si tout ok
	=> modal s'affiche, url ok
- fermeture modal
	=> modal fermée, bonne url, pas de retour arriére possible 
	=> les fusées sont bien là
- naviguer dans un autre item, ouvrir la modal sur un autre fichier 


Saisie url 'collection/:id/folder/:id/item/:id/file/:id'?dialog=vip-launch&dialogid=pipelineid
############
- sans parametre dialogid 
	=> erreur, verif url
- si external storage mal configuré
	=> affichage erreur
- sur un item qui n'existe pas
	=> erreur, verif url
- sur un fichier que n'existe pas
	=> erreur, verif url
- sur un pipeline que n'existe pas
	=> erreur, verif url
- si tout ok
	=> modal s'affiche, url ok
- fermeture modal
	=> modal fermée, bonne url, pas de retour arriére possible 
- naviguer dans un autre item, ouvrir la modal sur un autre fichier 


Saisie url 'folder/:id/item/:id/file/:id'?dialog=vip-launch&dialogid=pipelineid
############
- sans parametre dialogid 
	=> erreur, verif url
- si external storage mal configuré
	=> affichage erreur
- sur un item qui n'existe pas
	=> erreur, verif url
- sur un fichier que n'existe pas
	=> erreur, verif url
- sur un pipeline que n'existe pas
	=> erreur, verif url
- si tout ok
	=> modal s'affiche, url ok
- fermeture modal
	=> modal fermée, bonne url, pas de retour arriére possible 
- naviguer dans un autre item, ouvrir la modal sur un autre fichier 

Lancement pipeline
##############

My execution
##############


















		