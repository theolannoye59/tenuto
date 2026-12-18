# Tenuto

Bourdon pour le travail de la justesse des cuivres. La roue sélectionne la note écrite et le son tient compte de la tonalité de lecture (Si♭, Do, Fa ou Mi♭).

## Installation

Servir le dossier `public/` en HTTPS. Aucun build, serveur applicatif ou paquet externe requis.

Pour un essai local, lancer `python3 -m http.server 8080 --directory public` puis ouvrir http://localhost:8080.

Cette maquette interactive utilise Web Audio. La lecture démarre au toucher du bouton central. L’installation PWA et le cache hors connexion restent à intégrer.
