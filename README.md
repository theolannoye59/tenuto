# Tenuto

Bourdon pour le travail de la justesse des cuivres. La roue sélectionne la note écrite et le son tient compte de la tonalité de lecture (Si♭, Do, Fa ou Mi♭).

## Installation

Servir le dossier `public/` en HTTPS. Aucun build, serveur applicatif ou paquet externe requis.

Pour un essai local, lancer `python3 -m http.server 8080 --directory public` puis ouvrir http://localhost:8080.

Cette maquette interactive utilise Web Audio. La lecture démarre au toucher du bouton central. L’installation PWA et le cache hors connexion restent à intégrer.

## Roue et rythme

Toucher une note ou tourner la roue pour la placer sous le repère du haut. Les flèches gauche et droite fonctionnent aussi lorsque la roue a le focus. En demi-tons, le registre monte du Do écrit au Si puis revient au Do de départ.

Le bouton central lance et arrête le bourdon et les options rythmiques activées. Le métronome accepte 30 à 300 BPM et 1 à 16 temps par mesure. À un temps, tous les clics sont identiques. La rotation avance dans l’ordre choisi après le nombre indiqué de temps ou de mesures, même si le clic est désactivé. Un changement manuel de note ou de réglage rythmique relance le décompte.

Toucher le titre Rythme ou faire glisser sa poignée pour replier ou rouvrir le panneau sans arrêter la lecture. Pour régler le tempo, utiliser les boutons − et +, saisir les BPM ou battre au moins deux pulsations sur Tap. Les points indiquent le temps courant et l’anneau indique la progression avant la prochaine rotation.

Activer Métronome lance le clic même sans bourdon. Le bouton central démarre le bourdon sur un premier temps et son arrêt suspend les deux sons. Pour reprendre uniquement le clic, désactiver puis réactiver Métronome.
