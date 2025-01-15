# Utilisation du Boitier Midiflower sur téléphone Android
Pour pouvoir générer de la musique à partir du boîtier MidiFlower, vous avez besoin de transformer les paquets midi emits par le boitier en son générés par un synthétiseur. La réception des paquets midi est effectué en Bluetooth.

## Logiciels necessaires
- Bluetooth Midi Connect pour se connecter au boîtier MidiFlower et recevoir les paquets midi Bluetooth.
L'application est disponible dans le Play Store de Google : [https://play.google.com/store/apps/details?id=bluetooth.midi.connect&hl=fr&pli=1](https://play.google.com/store/apps/details?id=bluetooth.midi.connect&hl=fr&pli=1)
- FluidSynth Le synthetiseur pour lire la musique transmise par le boitier MidiFlower.
L'application est disponible dans le Play Store de Google : [https://play.google.com/store/search?q=fluidsynth&c=apps&hl=fr](https://play.google.com/store/search?q=fluidsynth&c=apps&hl=fr)

## Connection du téléphone au boitier Midiflower
Brancher le boitier sur une alimentation USB ou une Batterie de secours USB.
Connecter les electrodes sur la plantes, éventuellement une électrode dans la terre prêt de la plante.
Lancer l'application Bluetooth Midi Connect grace à l'icone : 

![bluetoothmidiconnect](https://github.com/user-attachments/assets/101531d5-af1e-4ef0-90ce-28a51b116e68)

L'application apparaît de la manière suivante : 

![Screenshot_20250104_195647_small](https://github.com/user-attachments/assets/a985452d-9372-497b-8332-6255bf497c3f)

Cliquer sur le bouton **Bluetooth Scan**, au bout de quelques secondes le boîtier doit apparaître.

![Screenshot_20250104_195703_small](https://github.com/user-attachments/assets/30a89374-c260-45a4-bd0a-eb0450c0235a)

Cliquer sur la ligne correspondant au capteur "biodata_xxxxxxx Midi Device"

![Screenshot_20250104_195652_small](https://github.com/user-attachments/assets/8186c0db-5d2a-4fef-8ac7-d767ad7c73b5)

Le téléphone reçoit désormais les paquets midi générés par le boîtier MidiFlower. Nous allons maitenant lancer l'application de synthétiseur **FluidSynth**. Au démarrage l'application vous indique qu'il n'y a pas de connexion Midi.

![Screenshot_20250104_195718_FluidSynth MIDI_small](https://github.com/user-attachments/assets/d2a50352-de46-4370-ab6d-863d26dc20a7)

Vous pouvez choisir la connexion midi en utilisant l'étiquette **MIDI** ou l'icône 
![midi_icon](https://github.com/user-attachments/assets/49aefeda-0ff2-4c7b-ae58-b1ac9257b934)


L'application affiche alors les connexions midi disponibles

![Screenshot_20250115_232500_FluidSynth MIDconnect_smallI](https://github.com/user-attachments/assets/17f0eea2-5550-411c-a21e-c097db24129a)

Sélectionner le port **Biodata_xxxxxx**. Le boîtier MidiFlower est désormais connecté avec l'application FluidSynth, vous pouvez désormais sélectionner des instruments pour les canaux 1 à 4 qui sont les canaux utilisés par le Boitier MidiFlower. Attention tous les instruments ne donne pas forcément un son agréable, dans un premier temps il vaut mieux sélectionner des instruments comme la batterie (Drum), le Celesta, Bowed Glass, Crystal.

![Screenshot_20250115_233353_FluidSynth MIDI_small](https://github.com/user-attachments/assets/6390919c-8390-4ef1-81b0-9014ad6d07e6)

Le synthétiseur va désormais jouer les sons transmis par le boîtier MidiFlower. Une fois que vous serez familier avec les manipulations de l'application FluidSYnth, vous pourrez sélectionner des instruments différents, télécharger des banques d'instruments est explorer les possibilités du synthétiseur. Evidemment, comme le Midi Bluetooth est un standard, vous pouvez parfaitement utiliser le boîtier avec d'autres applications compatible Midi.