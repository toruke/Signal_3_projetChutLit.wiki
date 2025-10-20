# Stratégie de validation

### Phase 1 : Validation initiale
- **Méthode** : Validation croisée (leave-one-out ou k-fold) sur le dataset simulé
- **Métriques** : 
  - Précision, rappel, F1-score
  - Temps de détection moyen
  - Taux de faux positifs/négatifs

### Phase 2 : Tests multi-contextes
- **Variabilité des lits** : Lits médicalisés, lits standards, hauteurs variables
- **Conditions lumineuses** : Éclairage nocturne, obscurité totale, lumière extérieure
- **Configurations spatiales** : Différents agencements de chambre
- **Types de matelas** : Fermes, moelleux, à mémoire de forme

### Phase 3 : Tests multi-utilisateurs
- **Diversité anthropométrique** : Personnes de différentes tailles et poids
- **Profils d'âge** : Validation avec participants âgés (phase avancée)
- **Conditions physiques** : Simulateurs de limitations motrices

### Phase 4 : Tests de robustesse à long terme
- **Durée** : Évaluation sur plusieurs semaines d'utilisation continue
- **Stabilité** : Surveillance de la dégradation des performances
- **Adaptation** : Capacité d'ajustement aux patterns individuels

### Phase 5 : Tests d'occlusion et conditions limites
- **Obstacles visuels** : Meubles partiellement masquants
- **Conditions de visibilité** : Faible luminosité, contre-jour
- **Artéfacts** : Couvertures, draps masquant partiellement la personne
- **Mouvements camera** : Vibrations mineures, ajustements de position

### Métriques de performance cibles
- **Sensibilité (recall)** : > 95% pour les chutes réelles
- **Précision** : > 90% pour éviter les faux positifs
- **Temps de réponse** : < 10 secondes entre chute et alerte
- **Disponibilité** : 99% du temps opérationnel

### Intégration avec l'application d'alerte
- **Tests d'end-to-end** : Validation du flux complet de détection à notification
- **Performance réseau** : Stabilité de la connexion pour l'envoi d'alertes
- **Interface utilisateur** : Clarté et rapidité des notifications reçues