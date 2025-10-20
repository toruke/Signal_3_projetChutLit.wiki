

# Constitution du jeu de données

### Datasets publics identifiés

#### **FallVision Dataset**
- **Contenu** : Vidéos de chutes depuis un lit, chaise et position debout
- **Annotations** : 17 points-clés du corps humain par frame
- **Avantages** : Spécifiquement adapté aux chutes depuis le lit

#### **SisFall et KFall** 
- **Type** : Données de capteurs inertiels (accéléromètres, gyroscopes)
- **Scénarios** : Chutes simulées et activités quotidiennes (ADL)
- **Utilité** : Référence pour les patterns de mouvement

#### **GMDCSA-24**
- **Format** : Dataset vidéo complet
- **Couverture** : Chutes et activités non-chute variées
- **Particularité** : Inclut différents angles de vue

### Collecte de données personnalisées

#### **Protocole de simulation des chutes**
- **Participants** : 20-30 volontaires jeunes adultes pour la phase de développement
- **Scénarios** : 15-20 types de chutes depuis le lit
  - Chute latérale gauche/droite
  - Chute avant depuis la position assise
  - Chute arrière lors du lever
  - Glissade depuis le bord du lit
- **Environnements** : Différents types de lits et configurations de chambre

#### **Activités quotidiennes de référence**
- **Nombre** : 16-20 activités normales enregistrées
- **Types** : 
  - Retournements dans le lit
  - Position assise au bord du lit
  - Lever normal avec station debout
  - Déplacements normaux autour du lit
  - Activités de préparation au coucher

#### **Volume de données cible**
- **Durée totale** : 100-200 heures d'enregistrement minimum
- **Répartition** : 60% chutes simulées, 40% activités normales
- **Annotations** : Marquage temporel précis des événements de chute

### Références bibliographiques
- [Fall Detection in Nighttime Infrared Videos by Multimodal Feature Fusion](https://www.sciencedirect.com/science/article/pii/S2352340924008552)
- [Vision-Based Fall Detection for the Elderly in the Home Care](https://www.frontiersin.org/journals/aging-neuroscience/articles/10.3389/fnagi.2021.692865/full)
- [A Comprehensive Review on Video-Based Fall Detection](https://www.sciencedirect.com/science/article/pii/S2352340925001726)

