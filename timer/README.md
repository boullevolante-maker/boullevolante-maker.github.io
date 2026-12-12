# Timer de boxe

Minuteur de salle de boxe plein écran, en une seule page HTML.

- **Boxe classique** : rounds de 3:00, repos de 1:00, claquoir à 30 s de la fin.
- **Rotation 3 boxeurs** : cycles de 4:00, changement chaque minute, bois à 10 s.
- Temps de préparation réglable avec bips 3-2-1, nombre de rounds réglable (ou illimité).
- Fond vert pendant le travail, rouge pendant le repos, orange en préparation.
- Écran maintenu allumé pendant la séance (si l'appareil le permet).
- Raccourcis clavier : `Espace` démarrer / pause / reprendre, `R` réinitialiser.

## Lancer

Ouvrir `index.html` via un petit serveur (les sons sont chargés par `fetch`) :

```sh
python3 -m http.server
```

puis aller sur http://localhost:8000. Sans serveur, le timer marche quand même avec des sons synthétisés.

## Sons

Freesound, licence CC0 : cloche Mateusz_Chenc, claves SamuelGremaud, bip AnthonyChan0, clochette SamsterBirdies.
