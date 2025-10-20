# Cadre du projet

### Objectif principal
Développer un système automatisé de vision par ordinateur capable de détecter en temps réel les chutes d'une personne âgée depuis son lit pendant les levers nocturnes. Le système doit générer une alerte immédiate vers une application dédiée pour le personnel soignant, réduisant ainsi le temps d'intervention et minimisant les conséquences physiques et psychologiques des chutes.

### Contexte opérationnel
Le système traite des flux vidéo provenant de caméras USB positionnées dans la chambre pour analyser les mouvements lors des levers nocturnes. L'objectif du MVP est de différencier avec précision une sortie de lit normale d'une chute au sol.

### Personnes ciblées
- **Bénéficiaires directs** : Personnes âgées en institution (EHPAD, maisons de retraite) ou à domicile, particulièrement celles souffrant de troubles cognitifs (démence) ou de problèmes de mobilité.
- **Utilisateurs finaux** : Personnel soignant et aidants familiaux recevant les alertes via l'application mobile dédiée.

### Limites du système
- **Périmètre fonctionnel** : Détection exclusive des chutes liées au lever nocturne depuis le lit
- **Zone de couverture** : Zone définie autour du lit (rayon de 2-3 mètres)
- **Conditions d'utilisation** : Environnement de chambre standard avec éclairage nocturne minimal
- **Rôle complémentaire** : Le système ne remplace pas la surveillance humaine mais sert d'outil d'alerte précoce

### Contraintes techniques et éthiques
- **Respect de la vie privée** : Système non intrusif avec traitement local des données vidéo
- **Performance temps réel** : Détection et alerte en moins de 10 secondes après la chute
- **Robustesse** : Taux de faux positifs inférieur à 5% pour les levers normaux
- **Compatibilité** : Intégration avec l'application d'alerte existante via API dédiée
