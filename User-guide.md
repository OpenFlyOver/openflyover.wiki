# Make a flyover film

<a id="start"></a>
## Before you start

OpenFlyover lays a GPS track on 3D terrain covered with aerial photos, flies a camera along the track and records a video.

<table><thead><tr><th>You need</th><th>Detail</th></tr></thead><tbody><tr><td>A browser</td><td>A recent Chrome or Edge, or the desktop app (Windows, macOS, Linux). Firefox and Safari: see <a href="#faq">Fix a problem</a>.</td></tr><tr><td>A graphics card</td><td>It sets the export speed.</td></tr><tr><td>A connection</td><td>For the map tiles, except after an <a href="#offline">offline preparation</a>.</td></tr><tr><td>No account</td><td>The track stays on your device: see <a href="#privacy">Data and licences</a>.</td></tr></tbody></table>

- The interface exists in French, English, Spanish, Italian and German. This guide exists in English and in French.
- Change the language with the flag button of the top bar, or in "Réglages" (settings) › "Langue" (language).

<a id="first"></a>
## Make your first film

The "Débutant" (beginner) mode goes from the track to the video with a single tab, "Mon film" (my film).

1. Open OpenFlyover. At the question "Combien de réglages voulez-vous voir ?", choose "Débutant", then "Continuer".
2. Drop a track file into the window, or click "Choisir un fichier" (choose a file). No file: "Essayer avec l'exemple" (try the example).
3. Watch the film: the "Standard 1 min" template is applied. Start playback when you want.
4. Adjust the film in the "Mon film" tab.
5. Click "Exporter", then "Exporter la vidéo".
6. Click "Partager" (share) to send the video to another app, where the browser can share a file.

### Options of "Mon film"

<table><thead><tr><th>Setting</th><th>What it changes</th></tr></thead><tbody><tr><td>"Durée" (length)</td><td>"Court 30 s", "Standard 1 min" or "Long 1 min 30".</td></tr><tr><td>"Format"</td><td>"Paysage 16:9" (landscape) or "Vertical 9:16".</td></tr><tr><td>"Style"</td><td>The style of the overlay: see <a href="#titles">Titles, counters and a logo</a>.</td></tr><tr><td>"Activité"</td><td>The figure of the marker.</td></tr><tr><td>"Personnaliser"</td><td>Opens the full editor on the same film, in "Confirmé" mode. Back: "Réglages" › "Mode de l'interface" › "Débutant".</td></tr></tbody></table>

- In "Débutant", the tabs are "Mon film", "Projet" and "Réglages".
- A playback bar replaces the timeline.
- The film keeps the weather of the day. Its clouds are exported at "Rapide" (fast) quality.
- In every mode, the first track of a project gets the "Standard 1 min" film.
- "Annuler" (undo) in the message gives back the bare track.
- When the first film stops, a guided tour shows the import, the tabs, the timeline and the export. "Arrêter la visite" closes it.
- "Revoir la visite guidée" (replay the tour) is in the logo menu and in the help (<kbd>?</kbd>).

<a id="screen"></a>
## Find your way around the screen

The screen reads like a video editor: settings on the left, the picture in the middle, the film at the bottom.

![The interface: top bar, tabs on the left, 3D view of a hike in the Pyrenees, timeline at the bottom](https://raw.githubusercontent.com/OpenFlyOver/openflyover/master/docs/images/interface.jpg)

*The tabs on the left, the 3D view framed to the video format, the timeline below.*

<table class="wide"><thead><tr><th>Area</th><th>What you find there</th></tr></thead><tbody><tr><td>Top bar</td><td>The project name, undo and redo, "Ouvrir" (open), "Enregistrer" (save), the format, "Exporter".</td></tr><tr><td>Logo</td><td>The "Menu OpenFlyover": "Mes projets", "Nouveautés" (what's new), "Guide d'utilisation", "Raccourcis clavier" (shortcuts), "Revoir la visite guidée", "À propos et mises à jour" (about and updates).</td></tr><tr><td>Left column</td><td>Five families of tabs: "Trace" (track), "Scène" (Carte, Météo, Lumière), "Caméra" (Survol, Objectif), "Habillage" (overlay), "Projet".</td></tr><tr><td>Foot of the column</td><td>The magnifying glass searches a setting. The gear opens "Réglages". The last button folds the panel.</td></tr><tr><td>Status bar</td><td>The loading of the map and of the layers, the failures, the credits of the sources.</td></tr></tbody></table>

- A dot on the logo marks unread news. A dot on the save icon marks unsaved changes.
- Messages appear at the bottom of the view. An error stays until you close it.

### Find a setting

1. Click the magnifying glass at the bottom of the tab column, or press <kbd>Ctrl+K</kbd>. On a phone: "Plus d'actions" (⋯), "Rechercher un réglage".
2. Type the name of the setting or of the section.
3. Choose a result: the section opens. If the mode was hiding it, the mode that shows it is turned on and a message says so.

### Use a panel

<table class="wide"><thead><tr><th>Gesture</th><th>Effect</th></tr></thead><tbody><tr><td>Click the active tab, or <kbd>[</kbd></td><td>Folds or unfolds the panel.</td></tr><tr><td>Selector at the top of the panel</td><td>Goes from one tab of the family to another. A family reopens its last tab.</td></tr><tr><td>Click a section title</td><td>Opens or folds the section. Folded, it sums up its settings under its title.</td></tr><tr><td>Click a row, or <kbd>Enter</kbd></td><td>Shows the slider or the buttons of the setting, for example "Exposition · 0 IL ›".</td></tr><tr><td>Double-click a slider</td><td>Puts back the default value. A value in bold differs from the default.</td></tr><tr><td>↺ button of a section</td><td>Puts the whole section back to its defaults. <kbd>Ctrl+Z</kbd> undoes it. The imagery source is left alone.</td></tr><tr><td>Link at the end of a hint</td><td>Opens the section the hint names.</td></tr></tbody></table>

- At the bottom of each panel, a note says what the mode hides: see [The three modes](#modes).

### Read the status bar

<table class="wide"><thead><tr><th>Message</th><th>Meaning</th></tr></thead><tbody><tr><td>"Chargement de la carte… 72 %"</td><td>The view waits for map tiles. Once it is gone, the preview plays without blurred areas.</td></tr><tr><td>"Chargement : Météo, Repères"</td><td>Layers are coming: weather, landmarks, region, water, forests, glaciers.</td></tr><tr><td>"N images de carte en erreur"</td><td>In yellow. The tiles are loaded again automatically.</td></tr><tr><td>"Échec du chargement : Forêts"</td><td>Hover to read the reason. "Réessayer" (retry) asks the layer again at once. Otherwise it is asked again on its own, after 10 s then less and less often, and as soon as the network is back.</td></tr><tr><td>Credits, on the right</td><td>The sources in short. The licences, the date of the IGN update and the performance figures are in "À propos et mises à jour".</td></tr></tbody></table>

<a id="import"></a>
## Import a track

A track comes from a file, from Strava or from a route drawn on the map.

### From a file

1. Drag one or more files into the window, or click "Choisir un fichier".
2. Wait for the framing: the camera frames the track and the aerial photos of the country are chosen.
3. Add more tracks in the "Trace" tab: "Ajouter" (add) › "Fichiers GPX, FIT, IGC ou KML…".

- Formats: `.gpx`, `.fit`, `.igc`, `.kml`, `.kmz`. A file over 64 MB is refused with a message.
- "Ouvrir" (<kbd>Ctrl+O</kbd>) takes a track or a saved project.
- With a project open, "Que faire de ce fichier ?" offers "Ajouter la trace à ce projet" (add it), "Commencer un nouveau projet" (start a new one) or "Annuler".
- The home screen, "Votre sortie, vue du ciel", also offers "Ouvrir un projet…", "Récents" and "Nouveau en …", which opens "Nouveautés".

### From Strava

OpenFlyover ships no Strava key: you create your own Strava application once, for free.

1. Create an application at [strava.com/settings/api](https://www.strava.com/settings/api). In "Authorization Callback Domain", enter `localhost` or the address of your site.
2. Open "Ajouter" › "Activités Strava…", or "Importer depuis Strava" on the home screen.
3. Paste the **Client ID** and the **Client Secret**. They stay on this device and are sent to Strava only.
4. Click "Se connecter" (sign in) and allow the reading of your activities.
5. Tick the activities, then "Importer". "Plus" loads older ones.

- Access is read-only. It includes private activities and the full track, privacy zones included.
- "Déconnecter Strava" forgets the connection.

### By drawing on the map

1. Open "Ajouter" › "Tracer sur la carte…" (draw on the map).
2. Choose the activity: "Randonnée" (hiking), "Trail" or "Vélo" (cycling).
3. Click the points of the outing: the line follows the paths between two points.
4. Choose "Ligne droite" (straight line) to cross a stretch with no path.
5. Click "Créer la trace" (create the track).

- Drag to move the map, the wheel zooms. "Annuler le dernier point" and "Tout effacer" correct the route.
- The elevation is read from the terrain. The track has no times: ["Prévoir la sortie"](#plan) gives it some.

<a id="plan"></a>
## Prepare or fix a track

The card of each track, in the "Trace" tab, gives it times, an elevation, correct figures or a retouch.

### Fly over an outing to come

1. Import the planned route (Komoot, Visorando, IGNrando…) like any track.
2. Open "Prévoir la sortie" (plan the outing) in its card.
3. Choose the date, the start time, the activity and the pace.
4. Click "Calculer les horaires" (compute the times).

- The sun, the counters and the weather forecast follow the planned outing. Forecasts go up to 16 days ahead.
- A track with no elevation gets it from the terrain on import, or with "Calculer l'altitude". The "altitude complétée" chip says so.
- "Effacer l'altitude" goes back to the track of the file, even when only its gaps had been filled.
- Bridges and tunnels follow the ground. Compute the elevation before the times so that climbs count.

### Correct the figures

1. Open "Corriger les chiffres" in the card of the track. With several tracks, unfold "Chiffres et outils" (figures and tools) first.
2. Enter the distance, the ascent, the highest point, the duration (as 5:30) or the top speed.
3. Click "Appliquer" (apply).

- The opening and closing cards and the poster show your figures. The card of the track says "chiffres corrigés".
- "Revenir aux chiffres du GPX" removes them. The 3D flight and the records do not change.

### Retouch the track

1. Click "Outils de la trace…" (track tools) in the card of the track. With several tracks, unfold "Chiffres et outils" (figures and tools) first.
2. Choose a tool on the left.
3. Set it on the right and read the effect: distance, ascent, duration and points before → after.
4. Click "Appliquer". "Annuler", in the window or in the message, puts the track back.

<details><summary>Show the details (10 rows)</summary>

<table class="wide"><thead><tr><th>Tool</th><th>What it does</th></tr></thead><tbody><tr><td>"Rogner le début et la fin" (trim)</td><td>Cuts before the real start or after the finish. Drag on the profile or use the two sliders. The remaining times are kept.</td></tr><tr><td>"Retirer une section" (remove a section)</td><td>Removes a stretch in the middle. "Relier en ligne droite" joins both sides. "Couper en deux morceaux" draws and counts nothing between them.</td></tr><tr><td>"Supprimer les pics GPS" (remove spikes)</td><td>Removes points thrown far away: at least 100 m, more than 4 times your usual speed. "Seuil" makes it stricter or more tolerant.</td></tr><tr><td>"Retirer les pauses" (remove pauses)</td><td>Removes the stops (within 15 m for more than 2 minutes), lists them and brings the later times forward. Needs times.</td></tr><tr><td>"Simplifier"</td><td>Removes aligned points, within 2 m by default. A warning appears beyond 8 m.</td></tr><tr><td>"Inverser le sens" (reverse)</td><td>Runs the track backwards. Times stay increasing.</td></tr><tr><td>"Décaler l'heure" (shift the time)</td><td>Shifts every time, or sets a new start date and time. Weather and snow follow. Needs times.</td></tr><tr><td>"Recaler l'altitude sur le relief" (set the elevation on the terrain)</td><td>Replaces the recorded elevation with the terrain's under each point, when the device read a wrong elevation. Nothing to type: the ascent is computed again and a track recorded too high is no longer drawn in the air. Needs a connection or an offline pack.</td></tr><tr><td>"Découper en étapes" (split into stages)</td><td>Makes several tracks of one: see <a href="#multi">Several tracks</a>.</td></tr><tr><td>"Exporter la trace en GPX"</td><td>Saves the retouched track, with heart rate, cadence, power and temperature if it had them.</td></tr></tbody></table>

</details>

- A tool retouches the track of the project, never the original file. A tool that would change nothing says so.
- Stops, camera keyframes and speed sections follow the track.
- What stood on a removed part is deleted, and the window says how many.

<a id="multi"></a>
## Several tracks, stages, year in review

From two tracks on, "Plusieurs traces" (several tracks), in the "Trace" tab, chooses how the film plays them.

<details><summary>Show the details (5 rows)</summary>

<table class="wide"><thead><tr><th>Choice</th><th>The film</th></tr></thead><tbody><tr><td>"La première" (the first)</td><td>Flies over the first track and draws the others. This is the default.</td></tr><tr><td>"À la suite" (one after another)</td><td>Flies over every track in the order of the list. Each is a stage, with its colour, its name and its figures.</td></tr><tr><td>"En parallèle" (side by side)</td><td>Replays the tracks together, like a ghost race.</td></tr><tr><td>"Bilan" (year in review)</td><td>Draws the outings of a season one after another, seen from above.</td></tr><tr><td>"Enchaîner en une seule trace" (chain)</td><td>Merges the tracks in the order of their start time: one colour, one set of figures. "Annuler" in the message.</td></tr></tbody></table>

</details>

- The flyover, the weather, the landmarks and the climbs follow the first track.
- The arrow of another track makes it the first. Its colour chip changes its colour.

### Split a long track into stages

1. Click "Outils de la trace…" (track tools) in the card of the track, then "Découper en étapes" (split into stages).
2. Choose the split: "Par jour" (each day), "Par pause" (by pause, set "Durée minimale d'une pause") or "Manuel" (manual: drag on the profile, then "Couper ici").
3. Check the list of stages and their length (the top view shows each in its colour), then click "Appliquer".
4. In the list of tracks, choose for each stage its colour (the dot) and its activity: swimmer, cyclist, runner…

- The film plays "À la suite" (one after another): the same flight, with a card and a transition between the stages.
- The activity gives the figure of the marker during the stage. Choosing one sets the marker to "Figurine".
- Stops, keyframes, texts and photos stay at the same place of the route. The time of a night or a pause where you cut no longer counts.
- Figures corrected by hand are cleared. Stage cards replace the day cards.
- "Annuler" (undo), in the message, or Ctrl+Z puts the whole track back.

### Make a film in stages

1. Import the tracks, then choose "À la suite".
2. Order the tracks: drag them by their handle, or click "Ordonner par date" (order by date).
3. Set in "Plusieurs traces" the transition and the card shared by all stages.
4. Click a block of the "Étapes" (stages) track, or a card of the "Textes" track, to set that one apart.

<details><summary>Show the details (8 rows)</summary>

<table class="wide"><thead><tr><th>Setting</th><th>What it changes</th></tr></thead><tbody><tr><td>"Passage"</td><td>"Coupe" (cut), "Fondu au noir" (fade to black, the default) or "Fondu au blanc" (fade to white). The film stops for its "Durée", 1.5 s by default.</td></tr><tr><td>"Passer la nuit" (spend the night)</td><td>On by default. Shows the night between two stages of two different days, with dusk and dawn.</td></tr><tr><td>"Revoir l'étape finie" (review the stage)</td><td>The camera rises for a few seconds at the end of the stage to show all of it.</td></tr><tr><td>"Une carte au début de chaque étape"</td><td>Shows or hides every card. "Automatique": the name, "Étape 2 sur 3" and the ticked figures (date, distance, ascent, duration, start time, weather).</td></tr><tr><td>"Mon texte" (my text)</td><td>Your text, with {name} {n} {count} {date} {distance} {ascent}. Position, size, colours and duration are set in the same place.</td></tr><tr><td>"Réglage commun…", "Réglage propre…"</td><td>Says whether a block follows the shared setting. "Reprendre le réglage commun" brings it back to it.</td></tr><tr><td>"Utiliser pour toutes les transitions"</td><td>Makes one transition the shared transition.</td></tr><tr><td>"Durée du survol" of a stage</td><td>Fixes the duration of that stage. The others keep their share. "Durée automatique" undoes it.</td></tr></tbody></table>

</details>

- Other ways to order: <kbd>Alt</kbd> <kbd>↑</kbd> <kbd>↓</kbd>, the up arrow of a track, or dragging a stage block on the timeline.
- With a finger, press the handle for a moment first.
- <kbd>Del</kbd> hides a card. "Régler la carte de l'étape n", in the panel of the transition, finds it again.
- The counters, the profile and the minimap are those of the stage.
- Weather and clouds follow the first track, the sun follows each stage.
- The seconds of dusk, night and dawn are set in ["Lumière" › "Jours et nuits"](#weather).

### Compare tracks

<table class="wide"><thead><tr><th>Setting of "En parallèle"</th><th>Choices</th></tr></thead><tbody><tr><td>"Synchronisation"</td><td>Same elapsed time, same clock time or same distance.</td></tr><tr><td>"Caméra sur" (camera on)</td><td>The first track, another track (it becomes the first), "Celle en tête" (the leader) or "Toutes les traces" (all of them).</td></tr><tr><td>Ranking</td><td>Shown and set in "Habillage" › "Compteurs". Each marker keeps the colour of its track.</td></tr><tr><td>Activity</td><td>Chosen for each track in the list of tracks, it gives the marker its figure.</td></tr></tbody></table>

### Sum up a season

1. Import every track: several files at once, or the "Activités Strava…" of a period.
2. Choose "Bilan" in "Plusieurs traces".
3. Set the "Durée du survol" (flyover duration): it is shared between the outings, 2 s each at least.
4. Turn the overlay on to show the counters adding up.

- Outings are drawn in date order.
- An outing with no date comes after the others of its region.
- The list cannot be reordered by hand.
- Tracks more than 50 km apart form separate regions: one high view per region, a fade to black between two regions.
- "Une carte au début de chaque région" shows "Région 2 sur 3", its outings, the distance, the ascent and the months.
- A single region has no card.
- The counters "Sorties", "Distance", "Dénivelé positif" and "Temps" add up the outings drawn. The others are greyed.
- The camera stays still over the region ("Fixe en mode Bilan"). The opening and closing shots add their seconds.
- Not shown: landmarks, water, forests, glaciers, start and finish pins, weather. Snow follows its manual line only.
- The light follows the time of each outing. Choose "Heure fixe" (fixed time) for a constant light.

<a id="view"></a>
## Look around and play

The 3D view is handled with the mouse and the film plays from the timeline.

<details><summary>Show the details (8 rows)</summary>

<table><thead><tr><th>Action</th><th>How</th></tr></thead><tbody><tr><td>Orbit, pan, zoom</td><td>Left drag, right drag, wheel.</td></tr><tr><td>Back to the overview</td><td>Crosshair button at the top right of the view, or <kbd>F</kbd>.</td></tr><tr><td>Play or pause</td><td>▶ in the timeline, or <kbd>Space</kbd>. ■ goes back to the start.</td></tr><tr><td>Move in time</td><td>Click or drag on the profile. <kbd>←</kbd><kbd>→</kbd>: 1 s, 5 s with <kbd>Shift</kbd>. <kbd>Home</kbd>, <kbd>End</kbd>.</td></tr><tr><td>Go to a place</td><td>Click the track in the 3D view.</td></tr><tr><td>Change the playback speed</td><td>From ×0.5 to ×4.</td></tr><tr><td>Mute</td><td>Speaker button. It mutes playback only, the export keeps the sound.</td></tr><tr><td>Open the menu of the view</td><td>Right click: "Ajouter un arrêt ici" (stop), "Ajouter un texte ici" (text), "Point d'intérêt ici" (point of interest), "Accélérer / ralentir ici" (speed).</td></tr></tbody></table>

</details>

- While paused, you orbit freely around the marker.
- "Revenir à la vue du film" (the clapperboard) puts the camera back where the film places it.
- The button appears once you have turned the view while paused.
- "Capturer cette image" (the picture icon) saves the preview at the size of the format, with the overlay. Absent in the "Libre" format.
- The dashed button, or <kbd>G</kbd>, shows the [safe zones](#format).

<a id="autofilm"></a>
## Automatic film and duration

A template sets the duration, the camera, the titles and the export format in one go. Everything stays editable afterwards.

1. Open the "Survol" (flyover) tab, section "Film automatique", and click "Choisir un gabarit…" (choose a template).
2. Click one of the three cards.
3. Click "Appliquer". "Annuler" in the message puts everything back.

<table class="wide"><thead><tr><th>Template</th><th>Format</th><th>Content</th></tr></thead><tbody><tr><td>"Court 30 s"</td><td>9:16, for Reels, TikTok, Shorts</td><td>Title with the name and the date. At the end, three figures: distance, ascent, highest point.</td></tr><tr><td>"Standard 1 min"</td><td>16:9, for YouTube HD</td><td>Title, counters, one card per day or per stage, four figures at the end.</td></tr><tr><td>"Long 1 min 30"</td><td>16:9, for YouTube HD</td><td>Title, counters, day or stage cards, four figures at the end.</td></tr></tbody></table>

- All three start from the "Cinéma" motion, the "Drone haut" height and the "Cinéma" overlay.
- In 16:9, the camera is tilted at 18°.
- Applying another template replaces the choices of the first, never your words: title, subtitle, lines, credits, free text, logo.
- Your stops and the place you gave the cards on the timeline are kept.
- An empty opening title takes the name of the track.

### Set the duration of the film

1. Open "Survol" › "Durée et rythme" (duration and pace).
2. Choose "Régler par" (set by): "Durée" or "Vitesse du marqueur" (marker speed).
3. Move the slider, or type the value below.
4. Read the detail under the duration, for example "Film : 44 s · 1 arrêt".

<details><summary>Show the details (4 rows)</summary>

<table class="wide"><thead><tr><th>Setting</th><th>What it changes</th></tr></thead><tbody><tr><td>"Durée"</td><td>The "Durée du survol", from 15 s to 10 min, to the second.</td></tr><tr><td>"Vitesse du marqueur"</td><td>The average speed of the marker, as "× votre allure réelle" (times your real pace) or in km/h. A track with no times has km/h only.</td></tr><tr><td>"Garder la durée du survol"</td><td>Ticked by default: stops and speed sections are taken out of the duration. Unticked, they come on top.</td></tr><tr><td>"Durée des changements de vitesse"</td><td>How gently the marker slows down and starts again around stops, pauses and speed sections.</td></tr></tbody></table>

</details>

- "× votre allure réelle" counts the time spent moving.
- Pauses (within 15 m for 2 minutes), bivouacs and nights are left out.
- Nights shown as pauses and transitions between stages always come on top.
- The panel details: "Ouverture 5 s + survol 33 s + clôture 6 s".

<a id="camera"></a>
## Change the camera

Two questions set the flyover camera: its motion and its height.

1. Open the "Survol" tab, section "Caméra".
2. Choose a "Mouvement" (motion) among the six thumbnails.
3. Set the "Hauteur" (height) on one of its six notches.
4. Start playback to judge the result.

<details><summary>Show the details (6 rows)</summary>

<table class="wide"><thead><tr><th>"Mouvement"</th><th>The camera</th></tr></thead><tbody><tr><td>"Suivre" (follow)</td><td>Stays behind the marker.</td></tr><tr><td>"Balancer" (sway)</td><td>Sways towards the outside of bends.</td></tr><tr><td>"Tourner autour" (orbit)</td><td>Turns around the marker. "Tours d'orbite" sets the number of turns, 1 by default.</td></tr><tr><td>"Cinéma"</td><td>Stands further away, with a slow sideways move.</td></tr><tr><td>"Du dessus" (from above)</td><td>Looks almost straight down.</td></tr><tr><td>"Libre" (free)</td><td>Follows nothing: still on the whole track, or from one keyframe to the next. "Hauteur" and framing are hidden.</td></tr></tbody></table>

</details>

- Notches of "Hauteur", from nearest to farthest: "Au ras", "Proche" (the default), "Hélicoptère", "Drone haut", "Avion", "Satellite".
- The height sets the distance and the tilt together. It reads "Personnalisé" (custom) when they match no notch.

### Camera options

<details><summary>Show the details (8 rows)</summary>

<table class="wide"><thead><tr><th>Setting</th><th>What it changes</th></tr></thead><tbody><tr><td>"Distance", "Inclinaison" (tilt)</td><td>The detail of the height, from "Confirmé" mode on.</td></tr><tr><td>"Visée" (aim)</td><td>The direction of the camera relative to the track.</td></tr><tr><td>"Lissage des virages"</td><td>The length of track that gives the direction. "Auto" by default.</td></tr><tr><td>"Lissage de la visée"</td><td>In seconds: stops and speed changes do not shake the picture.</td></tr><tr><td>"Lissage de la caméra"</td><td>In seconds: the camera anticipates bends and ignores GPS noise.</td></tr><tr><td>"Fin en douceur" (soft ending)</td><td>The camera slows down in the last seconds and watches the marker finish.</td></tr><tr><td>"Espace devant" (lead room)</td><td>15% by default: the marker sits behind the centre. It comes back to it when stopped.</td></tr><tr><td>"Inclinaison dans les virages" (banking)</td><td>0° by default, 10° at most: the horizon leans in bends.</td></tr></tbody></table>

</details>

### Force a view at one moment of the film

1. Pause the film at the place you want.
2. Frame the 3D view: orbit, zoom, pan.
3. Click ◇ in the header of the "Plans" (shots) track: a keyframe ◆ is placed.
4. Refine its "Distance", its "Inclinaison" and its "Visée" in the panel of the keyframe.

- The film shows this view at this point of the track.
- It gets there in about 3 seconds and glides from one keyframe to the next.
- "Interpolation", in the panel of a keyframe, picks the way to the next keyframe: "Lissage" (easy ease), "Linéaire" (linear, no pause at the keyframe), "Lissage à l’éloignement" (ease out), "Lissage à l’approche" (ease in) or "Maintien" (hold). A "Maintien" keyframe is a square ■ on the timeline. On the last keyframe, this choice is greyed out.
- Playhead on a keyframe: moving the view rewrites the keyframe, and ◇ deletes it.
- ◀ and ▶, or <kbd>Alt+←</kbd> and <kbd>Alt+→</kbd>, go from one keyframe to another. Drag a ◆ to move it.
- "Cadrer la caméra pendant cet élément", in the panel of a text or a photo, places a keyframe for its duration.

### Set the opening and the closing

1. Click the "Ouverture" or "Clôture" block of the "Plans" track.
2. Choose the style of the shot under "Plan de caméra".
3. Set its durations, its framing and its sun.

<details><summary>Show the details (11 rows)</summary>

<table class="wide"><thead><tr><th>Setting</th><th>What it changes</th></tr></thead><tbody><tr><td>Style</td><td>"Depuis la région" starts very high and dives to the track. "Balayage" turns the overview before coming down. "Aucune" removes the shot.</td></tr><tr><td>"Transition"</td><td>"Enchaîné" (continuous), "Coupe", "Fondu au noir" or "Fondu au blanc". Except with "Enchaîné", the shot stays still.</td></tr><tr><td>"Hauteur de départ"</td><td>"Région" or "Pays" (country), while "Distance" is on "Auto".</td></tr><tr><td>"Mettre en avant la région"</td><td>Frames the administrative region of the outing: outside darkened, border glowing, name in the middle, a dot pulsing on the outing.</td></tr><tr><td>"Région"</td><td>Another area that holds the track: national park, protected area, regional park, island, massif, another administrative level. "Automatique" by default.</td></tr><tr><td>"Maintien", "Plongée"</td><td>"Maintien" holds the view still, then "Plongée" ("Remontée" at the closing) is the move.</td></tr><tr><td>"Distance"</td><td>From "Auto" to 12,000 km. From 500 km on, the Earth looks round.</td></tr><tr><td>"Inclinaison" (tilt), "Marge haute" (headroom)</td><td>The angle of the view and the room above the place.</td></tr><tr><td>"Cap" (heading)</td><td>"Libre" (the side of the flight) or "Boussole" (north up, turned by "Orientation").</td></tr><tr><td>"Capturer la vue actuelle"</td><td>Takes the tilt, the distance and the heading of the 3D view.</td></tr><tr><td>"Soleil" (sun)</td><td>"Plein jour" (full daylight), "Heure du survol" (time of the flyover) or "Accéléré" (time-lapse). "Heures de soleil": 1 to 12 h, 4 by default. Shown with the atmosphere only.</td></tr></tbody></table>

</details>

- The "Ouverture" panel holds the start of the film, the opening title and the camera shot. "Début du film" chooses between "Carte", "Horizon" and "Relief": [see the details](#film-start-options).
- The "Clôture" panel holds the end of the film and the closing shot. "Fin du film" chooses between "Carte" (card) and "Profil" (profile): [see the details](#overlay-card-options).
- "Hauteur", "Distance", "Inclinaison", "Cap", "Marge haute" and the capture are in the "Cadrage" (framing) row.
- "Modifier", in "Survol" › "Durée et rythme", opens the same panel.

### Add lens effects

The "Objectif" (lens) tab, in "Expert" mode, adds four effects. All are on "Non" by default and identical in the preview and the export.

<details><summary>Show the details (4 rows)</summary>

<table class="wide"><thead><tr><th>Effect</th><th>What it does</th></tr></thead><tbody><tr><td>"Flou de bougé (obturateur)" (motion blur)</td><td>The edges streak along the motion, the centre stays sharp. None while stopped. The export computes up to 8 renders per frame and takes longer.</td></tr><tr><td>"Halo lumineux" (bloom)</td><td>A glow on the sun, the snow and the water. "Rayon du halo" sets its size.</td></tr><tr><td>"Reflet d'objectif" (lens flare)</td><td>Flares when the sun is in the picture. Needs the atmosphere.</td></tr><tr><td>"Profondeur de champ" (depth of field)</td><td>Sharp on the marker, blurred in front and behind.</td></tr></tbody></table>

</details>

<a id="map"></a>
## Choose the map and the terrain

The "Carte" (map) tab chooses the pictures laid on the terrain and what comes on top: water, forests.

1. Open the "Carte" tab.
2. Choose a basemap under "Photos aériennes" (aerial photos) or "Cartes" (maps).
3. Turn on water or forests as the film needs.
4. Set the terrain exaggeration if the outing looks flat.

<details><summary>Show the details (10 rows)</summary>

<table class="wide"><thead><tr><th>Setting</th><th>What it changes</th></tr></thead><tbody><tr><td>Basemap chosen on import</td><td>The open photos of the country of the track: IGN (France), swisstopo (Switzerland), PNOA (Spain), Czechia, the Netherlands, Luxembourg, North Rhine-Westphalia, Bavaria, Austria, Japan, the United States.</td></tr><tr><td>Esri World Imagery</td><td>The basemap elsewhere in the world. A warning recalls that Esri's terms reserve its photos for its customers.</td></tr><tr><td>Sentinel-2 2016 (EOX)</td><td>For distant views. Blurred up close: choosing it sets the camera to "Satellite".</td></tr><tr><td>"Ne couvrent pas la trace"</td><td>The national sources that show nothing where the track is.</td></tr><tr><td>"Date des photos"</td><td>With the IGN or Esri, "Chercher les dates disponibles ici" lists older photos. Where they are missing, the latest fill in.</td></tr><tr><td>"Couleurs de l'imagerie" (imagery colours)</td><td>Brightness, contrast, saturation, temperature, tint and "Verdure" (greenery) of the aerial and satellite images of the relief, with every source. Not the sky, the track or the imported photos. The sliders start at 0. The IGN photos also lose their grey veil, on their own. A double click on a slider puts it back to 0. For images that are too yellow: temperature to the left, or "Verdure" to turn dry grass green.</td></tr><tr><td>"Reflets sur les lacs et rivières" (reflections on lakes and rivers)</td><td>The lakes, rivers and streams of OpenStreetMap reflect the sky and the relief. "Intensité des reflets" sets their strength.</td></tr><tr><td>"Forêts"</td><td>Off by default. 3D trees where OpenStreetMap has forests. "Densité des arbres": 20 to 150 per hectare.</td></tr><tr><td>Terrain exaggeration</td><td>Stresses the heights.</td></tr><tr><td>"Nettoyer le relief en mer"</td><td>Off by default. Removes lone spikes on the sea. "Ramener la mer à 0 m" also flattens real depressions.</td></tr></tbody></table>

</details>

- Water, forests and glaciers need a connection once per track.

<a id="landmarks"></a>
## Show landmarks and records

"Repères et points d'intérêt" (landmarks and points of interest), in the "Carte" tab, finds the summits, passes, huts, lakes, towns and villages along the track.

1. Open "Carte" › "Repères et points d'intérêt".
2. Choose the "Types" and the "Densité".
3. Set each landmark to "Auto", "Toujours" (always) or "Jamais" (never).
4. Tick "Arrêt" (stop) for the film to stop there, and type the duration in seconds.

<details><summary>Show the details (10 rows)</summary>

<table class="wide"><thead><tr><th>Setting</th><th>What it changes</th></tr></thead><tbody><tr><td>"Types"</td><td>The families shown. The "Villes", "Villages" and "Hameaux" chips choose the places.</td></tr><tr><td>"Densité"</td><td>"Peu" (few), "Normal" or "Beaucoup" (many): how many landmarks are kept, the most important first. A lake or a place counts by its size: a village comes before a pond.</td></tr><tr><td>"Distance à la trace"</td><td>The width of the band where landmarks are searched.</td></tr><tr><td>"Auto", "Toujours", "Jamais"</td><td>The density decides. Or the landmark is always kept: neither the relief nor another label hides its label. Or it has neither label nor stop.</td></tr><tr><td>Arrows of a landmark</td><td>Rank it. The best ranked keeps its label when two overlap.</td></tr><tr><td>"Garder les « Toujours »"</td><td>Sets all the others aside from the list.</td></tr><tr><td>"Relancer la recherche"</td><td>Asks OpenStreetMap again and brings back the landmarks set aside.</td></tr><tr><td>"Tout masquer", "Tout remettre en auto"</td><td>Sets everything to "Jamais", or clears every choice.</td></tr><tr><td>"Records de la sortie"</td><td>Shows or hides all the records, without deleting anything.</td></tr><tr><td>"Recalculer les records"</td><td>Reads the track again and aligns the automatic stops with the records, without touching your stops. A single undo step.</td></tr></tbody></table>

</details>

- Your own points of interest are in the list. Create one with a right click on the view: "Point d'intérêt ici".

### Choose on the map and the profile

1. Click "Choisir sur la carte et le profil".
2. Choose what "Un clic sur un repère" does: "Régler" (set), "Masquer" (hide) or "Choisir une zone" (choose an area).
3. Click a landmark, on the map or on the profile.

- "Régler" opens the landmark. <kbd>M</kbd> hides it and goes to the next.
- "Masquer" hides a landmark at each click, or shows a hidden one again.
- "Choisir une zone": draw a rectangle on the map or drag on the profile, then "Masquer" or "Afficher".

### Draw a boundary on the relief

1. Click "Limites sur le relief" (boundaries on the relief). The window of the map opens on the "Limites" tab.
2. Click a boundary, on the map or in the list: country, region, department, park or protected area.
3. Under "Dans le film" (in the film), change its name, its colour or "Tirets" (dashes). An empty name shows no label.

- "Chercher une limite" finds one by its name. "Importer un fichier" reads one from a GeoJSON, GPX or KML file.
- The film keeps the part within 20 km of the track, simplified: that is the relief of the film, left clear on the map. A boundary therefore stops at the edge of that zone. It holds 8 boundaries at most.
- The boundaries are saved in the project: the film shows them offline too.

### Records

- They are computed from the track: steepest climb ("18 % sur 400 m"), fastest descent, highest and lowest points.
- Add the fastest and slowest kilometres, the longest climb, the maximum heart rate and power.
- There is no record under 1 km, nor without the elevations, times or sensors needed.
- A flight (paragliding) has its own records: "Meilleur thermique" (best thermal), in m/s over about thirty seconds, and "Plus haut au-dessus du sol" (highest above ground).
- The [automatic stops](#edit) keep the steepest climb, the highest point, the fastest descent and the best thermal.

<a id="weather"></a>
## Weather, snow and light

By default, the film shows the weather and the sun of the day of the outing. The "Météo" and "Lumière" tabs change them.

### Choose a look

1. Open "Lumière" (light) › "Ambiance" (look).
2. Choose "Naturel" (natural), "Heure dorée" (golden hour), "Matin doux" (soft morning), "Plein midi" (midday), "Hiver" (winter) or "Nuit claire" (clear night).
3. Then change a setting if needed: the look becomes "Personnalisé" (custom).

- A look sets the sun, the clouds, the snow, the colours, the exposure, the bloom and the lens flare together. It replaces your values.
- "Naturel" goes back to the light and the weather of the day of the outing. <kbd>Ctrl+Z</kbd> puts your settings back.

### Set the weather and the clouds

1. Open the "Météo" (weather) tab.
2. Keep or turn off "Météo du jour de la sortie" (weather of the day).
3. Choose the clouds: "Météo", "Manuel" or "Mer de nuages" (sea of clouds).

<details><summary>Show the details (6 rows)</summary>

<table class="wide"><thead><tr><th>Setting</th><th>What it changes</th></tr></thead><tbody><tr><td>"Météo de la sortie"</td><td>Two lines: the outing, then the moment at the marker. It feeds the haze, the veil on the sun and the clouds.</td></tr><tr><td>"Vent", "Direction du vent"</td><td>How fast the clouds drift (0: still) and where the wind comes from. In "Météo" mode, tick "Choisir le vent à la main".</td></tr><tr><td>"Mer de nuages"</td><td>A sea of low clouds that fills the valleys. "Sommet de la mer de nuages" sets its top.</td></tr><tr><td>"Rendu de la mer de nuages"</td><td>"Volumétrique" (in volume, costlier) or "Nappe" (a surface, lighter).</td></tr><tr><td>"Ombres des nuages" (cloud shadows)</td><td>In "Lumière" › "Atmosphère". On by default.</td></tr><tr><td>"Pluie et brume" (rain and haze)</td><td>Rain, snow and haze in the picture, and their strength. In "Expert" mode.</td></tr></tbody></table>

</details>

### Put snow on the terrain

<table class="wide"><thead><tr><th>Choice of "Neige" (snow)</th><th>Effect</th></tr></thead><tbody><tr><td>"Selon la météo du jour"</td><td>The default. The snow line is the elevation where the mean temperature of the day reaches 0 °C, if there is snow on the ground or snow falling.</td></tr><tr><td>"Manuelle"</td><td>"Limite de la neige" (snow line), from 0 to 4,500 m.</td></tr><tr><td>"Aucune" (none)</td><td>Keeps the photo as it is and also removes the glaciers.</td></tr></tbody></table>

- With "À la suite", each stage follows its own weather. A track with no elevation has the manual line only.
- By day, the snow is white and the sun shades its slopes, as those of the glaciers.
- The glaciers of OpenStreetMap are always white, even in summer. The status bar names "Glaciers" while they load.

### Choose the time of the sun

1. Open "Lumière" (light) and keep "Atmosphère" on.
2. In "Soleil", choose the "Source de la lumière": "Heure de la trace" (time of the track) or "Heure fixe" (fixed time).
3. With "Heure fixe", click "Lever" (sunrise), "Matin", "Midi", "Heure dorée" (golden hour), "Coucher" (sunset) or "Nuit".

- "Jour" lights the scene on another date: the season changes the height of the sun.

### Show the nights of a multi-day outing

1. Open "Lumière" › "Jours et nuits" (days and nights) and turn on "Montrer les nuits".
2. Set the seconds of "Crépuscule" (dusk), "Nuit" and "Aube" (dawn).
3. Under "Pause à chaque nuit", tick or untick each night.
4. Turn on "Cartes de jour" for a card at the start of each day.

<details><summary>Show the details (9 rows)</summary>

<table class="wide"><thead><tr><th>Setting</th><th>What it changes</th></tr></thead><tbody><tr><td>"Pause à chaque nuit"</td><td>Lists the nights and the distance covered at night. In automatic: a pause for a night of rest, a flight in the dark for a night on the move.</td></tr><tr><td>"Tout remettre en automatique"</td><td>Undoes your night-by-night choices.</td></tr><tr><td>"Cartes de jour" (day cards)</td><td>One card per day, drawn from the track, the nights and the weather.</td></tr><tr><td>"Informations"</td><td>The chips of the card: date, distance, ascent, duration, start time, weather.</td></tr><tr><td>"Titre"</td><td>"Jour {n}" by default. {n}: number of the day, {count}: number of days, {date}: date.</td></tr><tr><td>"Couleurs et polices"</td><td>Colours, fonts, background or shadow of the text, for all days at once.</td></tr><tr><td>"Vue haute pendant la nuit"</td><td>The camera rises during the night to show the route of the day, then comes back to the marker at dawn.</td></tr><tr><td>"Clarté des nuits" (night brightness)</td><td>In "Lumière" › "Atmosphère": from 0 EV (very dark) to +4 EV. Changes nothing by day.</td></tr><tr><td>"Lumières la nuit" (lights at night)</td><td>At dusk and at night, lights up the villages within 3 km of the track. Needs the landmarks. Changes nothing by day.</td></tr></tbody></table>

</details>

- A night with a pause is a block of the "Nuits" track.
- <kbd>Del</kbd>, or "Supprimer cette nuit", removes its pause.
- Each day card is a block of the "Textes" track. Drag its right edge for the duration. <kbd>Del</kbd> turns the cards off.
- "À la suite" tracks have their stage cards and transitions instead: see [Several tracks](#multi).

### Grade the colours

- "Couleurs", in the "Lumière" tab, offers "Naturel", "Lumineux", "Doux", "Contrasté", "Chaud du soir", "Froid d'altitude", "Noir et blanc".
- A new project starts on "Naturel" (no grading): the look of the map images is set in "Carte" › "Couleurs de l'imagerie".
- Nine rows refine: "Exposition", contrast, saturation, vibrance, temperature, tint, shadows, highlights, vignette.

<a id="line"></a>
## Change the line and the marker

The "Trace" tab sets how the line is drawn ("Style de la trace") and what travels along it ("Marqueur").

1. Open the "Trace" tab.
2. In "Style de la trace", set "Ligne", then "Halo".
3. In "Marqueur", choose the "Forme" (shape): a ball, a figure or your photo in a circle.
4. Open "Plus d'options" for the text and the figure shown.

### Line options

<details><summary>Show the details (11 rows)</summary>

<table class="wide"><thead><tr><th>Setting</th><th>What it changes</th></tr></thead><tbody><tr><td>"Trace qui se dessine"</td><td>On in a new project: only the part already covered is drawn.</td></tr><tr><td>"Traînée" (trail)</td><td>Keeps the last stretch only, over its "Longueur de la traînée". Useful for a loop or an out-and-back.</td></tr><tr><td>"Comète"</td><td>A bright tail behind each marker. "Longueur de la comète", "Intensité de la comète".</td></tr><tr><td>"Colorer selon" (colour by)</td><td>Speed, slope, elevation, heart rate, cadence, power, temperature. "Vitesse verticale" (vertical speed) for a track with times.</td></tr><tr><td>"Ruban de données" (data ribbon)</td><td>A translucent wall along the track. "Mesure du ruban" chooses the quantity, "Hauteur du ruban" its height.</td></tr><tr><td>"Afficher la légende"</td><td>Shows the legend of the colour and of the ribbon. "Position de la légende": nine places, or "Position libre".</td></tr><tr><td>"Lissage de la trace"</td><td>Averages the positions over a distance, when the track zigzags or the camera shakes.</td></tr><tr><td>Width, "Trait", colour</td><td>The thickness, the dashes and the colour of the line. A thin dark edging, always there, detaches it from the snow.</td></tr><tr><td>"Halo de la trace" (glow)</td><td>On in a new project. "Intensité du halo", "Largeur du halo", "Couleur du halo" (that of the track by default).</td></tr><tr><td>"Rideau sous le vol" (curtain)</td><td>For a flight: a veil from the line down to the terrain. "Longueur du rideau": 20 m to 1000 m, or "Jusqu'au sol".</td></tr><tr><td>"Ombre au sol du vol"</td><td>For a flight: a soft shadow on the terrain, under the line.</td></tr></tbody></table>

</details>

- The legend is part of the picture: it is in the video, even with no overlay.
- The "Vol" (flight) part only appears when a track holds a flight: paraglider, kite, cable car. Its two settings are on by default.

### Marker options

<details><summary>Show the details (11 rows)</summary>

<table class="wide"><thead><tr><th>Setting</th><th>What it changes</th></tr></thead><tbody><tr><td>"Style", "Couleur"</td><td>For the ball: Disque, Halo or Pulsation, and a free colour or "Celle de la trace" (that of the track).</td></tr><tr><td>Figure</td><td>"Selon l'activité" (by activity) by default, or hiker, runner, cyclist, skier, paraglider, trail runner, e-bike, ski touring, swimmer, kayak, rider…</td></tr><tr><td>"Couleur du badge"</td><td>The colour of the badge of the figure, and that of its rim.</td></tr><tr><td>"Modèle 3D"</td><td>A 3D character instead of the badge. Bikes appear with no rider.</td></tr><tr><td>"Animer la figurine (pas et balancement)"</td><td>The figure walks in step with the marker and stops with it.</td></tr><tr><td>"Taille du marqueur"</td><td>Its size. The marker has a real size: small from afar, it grows as the camera comes down.</td></tr><tr><td>"Tige et ombre au sol"</td><td>Stands the marker on a stem. With or without it, the ball and the badge have a soft shadow on the ground.</td></tr><tr><td>"Badge"</td><td>Rond, Épingle, Carré arrondi or Silhouette. Next to its colours, in "Expert" mode.</td></tr><tr><td>"Texte sous le marqueur"</td><td>None, the name of the track or a free text.</td></tr><tr><td>"Donnée au-dessus du marqueur"</td><td>One value of the counters as a large figure: elevation, slope, speed, heart rate, time…</td></tr><tr><td>"Couleur d'accent de la voile"</td><td>With the 3D paraglider: the colour of the tips of the wing.</td></tr></tbody></table>

</details>

### Change the marker during the film

1. Switch to "Expert" mode and place the playhead.
2. Click ◉ in "Marqueur", under "Changements de marqueur".
3. Choose in the inspector the shape, the figure or a picture, and if needed its colours and its size.

- "Un marqueur par jour" or "Un marqueur par étape" places a keyframe at each junction.
- "Transition", in the panel of the keyframe, picks how the look changes: "Fondu enchaîné" (cross dissolve) or "Coupe franche" (hard cut, at once).
- The keyframes are on the "Marqueur" track. ◀ and ▶ go from one to another. Drag to move, <kbd>Del</kbd> to delete.

<a id="edit"></a>
## Edit on the timeline

The timeline carries the shots, the stops, the texts, the media and the music of the film, each as a block.

![A stop selected in the timeline, its settings in the right-hand panel](https://raw.githubusercontent.com/OpenFlyOver/openflyover/master/docs/images/montage.jpg)

*A selected block opens its settings in the right-hand panel.*

1. Click a block: its settings open on the right, in the inspector.
2. Drag the block to move it, or its edges to stretch it.
3. Press <kbd>Del</kbd> to delete it, <kbd>Esc</kbd> to close the inspector.

<details><summary>Show the details (6 rows)</summary>

<table class="wide"><thead><tr><th>To add</th><th>How</th></tr></thead><tbody><tr><td>A stop</td><td>The "+" of the "Plans" track, or <kbd>S</kbd>, at the marker.</td></tr><tr><td>A text</td><td>The "+" of the "Textes" track, or <kbd>T</kbd>, at the playhead. "Style du texte" (text style), in its settings, chooses its colour and its font.</td></tr><tr><td>A photo, a video</td><td>The "+" of the "Médias" track, or a drop on the timeline.</td></tr><tr><td>A music</td><td>The "+" of the "Musique" track, or a drop of the file.</td></tr><tr><td>A speed section</td><td>The "+" of the "Vitesse" track, or right click on the track › "Accélérer / ralentir ici".</td></tr><tr><td>A camera keyframe</td><td>The ◇ of the "Plans" track: see <a href="#camera">Change the camera</a>.</td></tr></tbody></table>

</details>

### Add a stop

1. Place the playhead where you want it.
2. Click the "+" of the "Plans" track: a stop at the marker, or at a highlight.
3. Set in the inspector its duration and the "Caméra pendant l'arrêt" (camera during the stop).

<details><summary>Show the details (7 rows)</summary>

<table class="wide"><thead><tr><th>Setting</th><th>What it changes</th></tr></thead><tbody><tr><td>"Caméra pendant l'arrêt"</td><td>"Comme le film" (like the film), "Tour lent" (slow turn), "Vue large" (wide view), "Fixe" (still), "Panorama 360°" or "Vue du sommet" (view from the summit).</td></tr><tr><td>"Panorama 360°"</td><td>A full turn that shows the labels of the landmarks displayed. Allow 10 seconds or more.</td></tr><tr><td>"Vue du sommet"</td><td>The camera comes down above the point, looks around the horizon, then resumes the flight. The summits in view are named, up to 40 km away, when "Repères" is on. The stop is lengthened to 30 seconds.</td></tr><tr><td>"Tour d'horizon"</td><td>For "Vue du sommet". The coloured sector of the compass, north up, is the part of the horizon the camera looks at, from 30° to 360°, clockwise. The two handles set the start and the end (the end has an arrow); drag the sector to change its direction. The dots around it are the main summits in sight: point at one or touch it to read its name. "Vue actuelle" (current view) centres the sector on the direction of the 3D view, "Tour complet" (full turn) or a double click brings 360° back. The duration of the stop does not change.</td></tr><tr><td>"Inclinaison"</td><td>From −40° to +40°: lowers or raises the camera during the stop. Not for "Vue du sommet", which looks at the horizon.</td></tr><tr><td>"Arrêts automatiques"</td><td>In "Options du film". Unticked by default. Stops at passes, summits and records, at most one per 15 s of film.</td></tr><tr><td>"Aussi aux lieux traversés"</td><td>Unticked by default. Adds villages, huts, lakes, waterfalls and viewpoints. Passes and summits come first.</td></tr></tbody></table>

</details>

- Automatic stops are chosen among the [landmarks displayed](#landmarks). Two close landmarks make a single stop.
- Turning them on replaces the stops you made by hand. A message says how many, and its "Annuler" (undo) button brings them back.
- Your first change to an automatic stop freezes them. An automatic film does not touch these two boxes.

### Speed up or slow down a stretch

1. Place the marker at the start of the stretch.
2. Click the "+" of the "Vitesse" (speed) track.
3. Choose the speed in the inspector, from ×0.25 to ×4.
4. Drag the edges of the block to set its length.

### Timeline tools

<details><summary>Show the details (10 rows)</summary>

<table class="wide"><thead><tr><th>Tool</th><th>Use</th></tr></thead><tbody><tr><td>Zoom</td><td>The zoom slider, "Ajuster" (fit), or <kbd>Ctrl</kbd> + wheel. <kbd>Z</kbd> zooms on the selection, else on the play area, else on the whole film.</td></tr><tr><td>Snapping</td><td>A dragged block aligns with the edges and centres of other blocks, keyframes, transitions, the playhead and the ruler marks. The magnet button turns it off, <kbd>Alt</kbd> inverts it.</td></tr><tr><td>Play area</td><td><kbd>I</kbd> and <kbd>O</kbd> set its start and its end: the preview loops between the two. <kbd>Shift+X</kbd> removes it.</td></tr><tr><td>Fold, lock</td><td>Point at the name of a track: the chevron folds it, the padlock locks its blocks.</td></tr><tr><td>Several blocks</td><td><kbd>Ctrl</kbd> + click on texts, photos or music. They move and are deleted together.</td></tr><tr><td>Close the gap</td><td><kbd>Shift+Del</kbd>, or "Supprimer et fermer l'espace". <kbd>Shift</kbd> + dragging the end of a block moves the next ones.</td></tr><tr><td>Several keyframes</td><td><kbd>Ctrl</kbd> + drawing a rectangle on the background of a track. <kbd>Ctrl</kbd> + click adds or removes one.</td></tr><tr><td>Right click</td><td>"Ajouter une image clé ici", "Supprimer", "Couper ici", "Dupliquer", "Copier", "Coller ici", "Zoomer sur ce bloc".</td></tr><tr><td>Size of the timeline</td><td>Drag the bar between the view and the timeline. Double-click: original size. Not on a phone.</td></tr><tr><td>"Attaché à" (attached to)</td><td>Ties a text, a photo or a video to a stop: it follows it, and is free again if the stop is deleted.</td></tr></tbody></table>

</details>

- The play area is not saved in the project. It changes the export only when you pick "Zone de lecture" under "Étendue", at the top of the export panel: "Exporter l’extrait", in the bar of the timeline and in its "⋯" menu, leads there. Drag its ends to move it.
- Texts, photos and videos that are not attached keep their place on the route when the speed, a stop or the duration change.

### Vary a setting during the film

In "Expert" mode, keyframes ◆ vary a setting along the track.

1. Place the playhead.
2. Click ◇ under the slider of the setting: a keyframe keeps the current value.
3. Move the playhead and change the value: another keyframe is created.
4. Select a keyframe to set its value in the inspector.

<details><summary>Show the details (5 rows)</summary>

<table class="wide"><thead><tr><th>Track</th><th>What varies</th><th>Where ◀ ◇ ▶ are</th></tr></thead><tbody><tr><td>"Vitesse"</td><td>The speed of the marker.</td><td>Header of the "Vitesse" track; ◇ alone, next to the "+", while it is empty.</td></tr><tr><td>"Exposition", "Soleil"</td><td>The exposure, the time of the sun.</td><td>"Lumière" tab.</td></tr><tr><td>"Saturation", "Contraste", "Température", "Vignettage", "Vibrance", "Teinte", "Ombres", "Hautes lumières"</td><td>The colours.</td><td>"Lumière" › "Couleurs".</td></tr><tr><td>"Étiquettes"</td><td>The opacity of the 3D labels.</td><td>"Carte" › "Étiquettes 3D".</td></tr><tr><td>"Météo"</td><td>The share of weather visible, from 0 to 100%: sky, clouds in "Météo" mode, weather panel.</td><td>"Météo", under "Météo de la sortie".</td></tr></tbody></table>

</details>

- The value glides from one keyframe to the next. "Interpolation", in the panel of a keyframe, picks how, as for the [camera](#camera).
- It holds before the first and after the last, and does not move during a stop.
- Once a setting has a keyframe, its slider writes into the keyframe at the playhead.
- ◇ on a keyframe deletes it, and so does <kbd>Del</kbd>. The track disappears with its last keyframe.

<a id="media"></a>
## Add photos, videos and music

Photos, videos and music are saved in the project and placed on the timeline.

### Add photos or videos

1. Click the "+" of the "Médias" track, or drop the files on the timeline.
2. Check their place: a geolocated photo taken along the track is placed at the moment the marker passes there.
3. Click a block to choose card or full screen, its position and its duration.
4. For a video filmed during the outing, accept "Caler sur la trace" (sync with the track).

<details><summary>Show the details (6 rows)</summary>

<table class="wide"><thead><tr><th>Setting</th><th>What it changes</th></tr></thead><tbody><tr><td>"Caler sur la trace"</td><td>Places the video where the marker passes at the time it was filmed.</td></tr><tr><td>"Décalage de l'horloge"</td><td>Corrects a wrong camera clock.</td></tr><tr><td>"Suivre la vitesse du survol"</td><td>Plays the video at the pace of the marker. It is then silent.</td></tr><tr><td>"Photos sur le relief"</td><td>In "Carte" › "Étiquettes 3D". On by default: each media stands on the terrain as a pin with a thumbnail.</td></tr><tr><td>"Photos, là où elles ont été prises"</td><td>Only places a name on the map, at the GPS position of the photo.</td></tr><tr><td>"Position libre"</td><td>Places a photo or a text shown as a card to the percent.</td></tr></tbody></table>

</details>

- Other media are added at the playhead.
- Videos keep their sound, are added over 30 s at most and can be trimmed.
- The pin is at the GPS position of the file, if it is within 2 km of the track and within 500 m of the marker when the photo appears.
- About 15 seconds before the photo, the camera turns towards the pin. The pin lights up, then the camera comes back in six seconds.

### Add music

1. Click the "+" of the "Musique" track, or drop the file.
2. Click the block to set its volume and its fades.
3. Under "Tout le film", click "Caler la durée du film sur la fin de la musique" if the film must end with it.

- "Caler sur le rythme" aligns the stops, the titles and the speed sections with the beats of the music.
- "Baisser toutes les musiques sous les vidéos" lowers the music by 10 dB under videos with sound.
- It is also in "Options du film".
- Formats and sizes: see [Formats and limits](#limits).

<a id="titles"></a>
## Add titles, counters and a logo

The overlay draws on the film the titles, the counters, the profile, the minimap, the weather, a logo and a text.

1. Open the "Habillage" tab and turn on "Afficher l'habillage" (show the overlay).
2. Choose a "Style".
3. Turn on the elements you want: counters, profile, minimap, weather, logo, text.
4. Place each element: click a cell of its 3 × 3 frame, or drag it on the preview while paused.
5. In "Titres", turn on "Titre d'ouverture" (opening title) and "Carte de clôture" (closing card).
6. Click their block, on the "Textes" track, to write the text and choose the figures.

<details><summary>Show the details (5 rows)</summary>

<table class="wide"><thead><tr><th>"Style"</th><th>Look</th></tr></thead><tbody><tr><td>"Éditorial", "Diffusion", "Application"</td><td>Three styles with panels.</td></tr><tr><td>"Néon nuit"</td><td>A coloured glow. "Couleur du néon" changes it, cyan by default.</td></tr><tr><td>"Cinéma"</td><td>Figures on a subtitle line, on black bars or on the darkened picture: "Bords de l’image" (edges of the picture), "Bandes noires" or "Fondu" (fade). Until you choose, "Fondu" in a portrait film, "Bandes noires" otherwise.</td></tr><tr><td>"Journal de bord"</td><td>A sheet of paper on the left: figures in a list, map, profile.</td></tr><tr><td>"Tableau sportif"</td><td>A dark band with large figures above the profile.</td></tr></tbody></table>

</details>

- The last three styles place the elements themselves. You can move them afterwards.
- Each style also applies to the poster, with its own layout.
- "Animation des textes" (text animation) sets how the titles, the cards and the texts come in and go out: "Aucune" (none), "Fondu" (fade), "Fondu et glissement" (fade and slide) or "Révélation" (reveal). For a single text, click its block.

### Overlay options

<details><summary>Show the details (8 rows)</summary>

<table class="wide"><thead><tr><th>Element</th><th>Settings</th></tr></thead><tbody><tr><td>"Harmonie de couleurs" (colour harmony)</td><td>Eight sets of matching colours for the track, its glow, the marker, the labels and the overlay. With several tracks or stages, each takes one colour of the harmony, in the order of the list. "Origine" gives back the colours of the style. "Personnalisée" (custom) shows as soon as one of these colours is changed.</td></tr><tr><td>"Compteurs" (counters)</td><td>Distance, elevation, ascent, slope, elapsed time, clock time, speed, pace in min/km, heart rate, power, temperature. The side-by-side ranking is set here.</td></tr><tr><td>Profile, minimap</td><td>The position dot of each has its colour, that of the marker by default.</td></tr><tr><td>Logo</td><td>"Ajouter un logo": up to four. "Opacité" in its "Style" tab. "Supprimer ce logo".</td></tr><tr><td>"Fond du texte" (text background)</td><td>For styles with no panel: "Cadre en verre dépoli" (frosted glass), "Ombre du texte seulement" (shadow), "Contour du texte seulement" (outline).</td></tr><tr><td>Colours and fonts</td><td>Force a colour or a font on the style. In "Expert" mode.</td></tr><tr><td>"Position libre"</td><td>Two fields in percent of the safe zone, for example "Depuis la gauche", "Depuis le bas".</td></tr><tr><td>"Crédits des sources"</td><td>"Dans le film": "Discrets" (the default), "Complets" or "À la fin seulement". See <a href="#privacy">Data and licences</a>.</td></tr></tbody></table>

</details>

- A counter the track does not record is greyed.
- The opening title and the closing card show even when the overlay is off. So do the texts and photos of the timeline.
- On the preview, the white dot at the corner of an element changes its size. The profile and the legend have no size.
- An element keeps the same place in every format. The overlay adapts by itself: an element that touches another is shifted, then shrunk.

<a id="film-start-options"></a>
### Start of the film

"Début du film" (film start), at the top of the "Ouverture" panel, has three choices.

- "Carte" (card): the opening title, over the camera shot of your choice. New and saved films start this way.
- "Horizon": the title rises behind the mountains, then the camera goes to the start. The sky is clear while the title shows. "Police" chooses the font of the title. This needs relief around the start.
- "Relief": the film starts on the IGN map, seen from above. The track draws itself, the photo replaces the map and the mountains rise, under the sun of the flight. This works for tracks in France.
- A choice that cannot be used is greyed, with the reason. A film that had it starts with "Carte".

<a id="overlay-card-options"></a>
### Options of the opening title and the closing card

<details><summary>Show the details (6 rows)</summary>

<table class="wide"><thead><tr><th>Setting</th><th>What it changes</th></tr></thead><tbody><tr><td>"Titre", "Sous-titre"</td><td>The texts of the card. Without a title of yours, the name of the track.</td></tr><tr><td>"Informations"</td><td>Date, distance, ascent, descent, highest and lowest elevations, duration, top and average speeds, pace. "Météo" (weather), on the closing card, once the weather is loaded. What the track does not record is not offered.</td></tr><tr><td>"Éléments"</td><td>The title, the elevation profile and the mini-map of the whole outing.</td></tr><tr><td>"Début (s)", "Durée (s)"</td><td>Place the card like a text. You can also drag the block or its edges.</td></tr><tr><td>"Générique" (credits)</td><td>On the closing card: one line per name, rolling under the card.</td></tr><tr><td>"Apparence" (appearance)</td><td>Position, size, picture above the title, colours and fonts. The stage and day cards have the same row.</td></tr></tbody></table>

</details>

- "Fin du film" (film end), at the top of the "Clôture" panel, chooses "Carte" (card) or "Profil" (profile). With "Profil", the track leaves the relief and becomes the elevation profile, under the name and the figures. The panel then keeps the texts, the figures, the colours and the fonts; the other settings come back with "Carte".
- "Profil" needs a track with elevation and a closing shot of 3 s or more. Without them, the film ends on the card. A film saved before this setting keeps its card.
- <kbd>Del</kbd> turns the card off. Its switch in "Habillage" brings it back with its settings.

### Options of the 3D labels

- "Étiquettes 3D", in the "Carte" tab, chooses what shows: named GPX points, start and finish, photos, "Photos sur le relief".
- "Bornes kilométriques" adds a label at each kilometre.
- The size goes from ×0.6 to ×3 (a new project starts at ×1, or about ×2.4 on a phone held upright; the figure is the size on screen, larger in a vertical film), and the range is adjustable.
- A town, a large lake or a summit above 3,000 m is written larger, a hamlet or a pond smaller. A thin line joins each name to its point on the ground.
- During playback, a label fades in and fades out.
- In vertical formats, labels are enlarged by themselves: ×1.5 in 9:16, ×1.2 in 4:5.
- "Couleurs des étiquettes" chooses a kind of label, then its colour. Labels take the font and the panel of the style.
- Keyframes hide or show them during the film: see [Edit on the timeline](#edit).

<a id="format"></a>
## Choose the picture format

The 3D view is framed like the video: what you see is what you export.

1. Click a format icon in the middle of the top bar: 16:9, 9:16, 1:1, 4:5 or 21:9.
2. Check the framing and the overlay in the preview.
3. Press <kbd>G</kbd> to show the safe zones.

<table class="wide"><thead><tr><th>Setting</th><th>What it changes</th></tr></thead><tbody><tr><td>"Libre" (free)</td><td>The view fills the screen, for looking around. This choice is not saved.</td></tr><tr><td>Safe zones</td><td>"Action 93 %" and "Titres 90 %" in landscape and square. In 9:16 and 4:5: the parts hidden by Reels, TikTok and Shorts.</td></tr><tr><td>"Marges de sécurité" (safe margins)</td><td>In the export. Ticked: the overlay stays 5% from the edges and out of the social-network zones. Unticked: 2% from the edges.</td></tr></tbody></table>

- Safe zones never appear in the export.
- "Marges de sécurité" is ticked for you when you choose a platform. In vertical formats, the credits of the sources move to the edge.
- On a phone held upright, the format is chosen in "Plus d'actions" (⋯), at the top of the screen, or in the export drawer.

<a id="export"></a>
## Export and share

The export drawer makes a video, a picture, a poster or several files at once.

![The film with its overlay and the export drawer open](https://raw.githubusercontent.com/OpenFlyOver/openflyover/master/docs/images/habillage.jpg)

*The export drawer: format, resolution, estimated duration and size.*

1. Click "Exporter" (<kbd>Ctrl+E</kbd>): the drawer opens on the right.
2. Choose a platform under "Pour une plateforme", or set "Format", "Résolution" and "Images par seconde" (frames per second).
3. Read the summary: duration, frames, codec, estimated size.
4. Click "Exporter la vidéo". In Chrome, Edge and the desktop app, first choose where to save.
5. Wait for the end: the panel says "Enregistrée dans…" (saved in). Elsewhere, the file is downloaded at the end.
6. Click "Partager" to send it to another app.

- Keep the tab open. During the export, the panels and the timeline are greyed and locked, and the preview stays frozen.
- The top button shows the progress, for example "42 % · Annuler". A click stops the export.
- "Partager" exists where the browser can share a file: Chrome and Edge on Android and Windows, Safari.

### Video options

<details><summary>Show the details (13 rows)</summary>

<table class="wide"><thead><tr><th>Setting</th><th>What it changes</th></tr></thead><tbody><tr><td>"Pour une plateforme"</td><td>YouTube 4K, YouTube HD, Reels / TikTok / Shorts, Instagram / Facebook, Square: format, size, frame rate, codec and margins.</td></tr><tr><td>"Résolution"</td><td>From 720p to 4K.</td></tr><tr><td>"Images par seconde"</td><td>24, 30 or 60.</td></tr><tr><td>"Qualité de rendu" (render quality)</td><td>"Standard", "Haute" or "Maximale": how fine the clouds and the motion blur are, and the bitrate.</td></tr><tr><td>"Débit vidéo" (bitrate)</td><td>"Selon la qualité" (from the quality), or "Manuel" from 1 to 80 Mbit/s.</td></tr><tr><td>"Codec et conteneur"</td><td>H.264, HEVC, VP9, AV1: only those the device can encode. "Automatique" takes H.264 first.</td></tr><tr><td>"Intervalle d'images clés (codec)" (keyframe interval)</td><td>One every 0.5 to 10 s, in the video file. Not related to the keyframes of the timeline.</td></tr><tr><td>"Son" (sound)</td><td>From 96 to 320 kbit/s.</td></tr><tr><td>"Normaliser le volume"</td><td>Sets the loudness to −14 LUFS (web), −16 or −23 LUFS (television), never above −1 dB peak.</td></tr><tr><td>"Modèle du nom de fichier"</td><td>For example <code>{project}-{format}-{resolution}</code>. Variables: <code>{project}</code>, <code>{track}</code>, <code>{format}</code>, <code>{resolution}</code>, <code>{fps}</code>, <code>{date}</code>.</td></tr><tr><td>"Copier les crédits"</td><td>Copies the credits and their links, to paste into the description of the video.</td></tr><tr><td>"Étendue" (range)</td><td>"Film entier" (whole film), or "Zone de lecture" (play area) once an area is set on the timeline (<kbd>I</kbd> and <kbd>O</kbd>, or "Début ici" and "Fin ici" in the "⋯" menu). The area gives an extract, with the sound that goes with it, without the still frames at the start and at the end. The choice also applies to "Plusieurs formats" and "File d'exports" (the export queue). File "… extrait".</td></tr><tr><td>"Brouillon rapide" (quick draft)</td><td>The whole film at 360p, 15 frames per second and "Standard" quality, ready fast, to check the framing, the pacing and the texts. File "… brouillon"; your settings do not change.</td></tr></tbody></table>

</details>

- The video adds 1 s at the start and 2 s at the end.
- An "Imposé par Haute" chip marks a setting fixed by the quality. Your own choice wins.
- "Revenir à « Selon la qualité de l'export »" gives this choice back to the quality.
- After a first film, the summary estimates the export time: "≈ … d'export". Forests and snow make it longer.
- Target: 10 minutes per minute of film on a phone or tablet, 30 on a computer. Beyond that, buttons lower the quality or the size.
- Without direct writing to disk, the video is built in memory, about twice its size. A warning appears beyond 1.5 GB.

### If the export stops

<details><summary>Show the details (4 rows)</summary>

<table class="wide"><thead><tr><th>Situation</th><th>What to do</th></tr></thead><tbody><tr><td>An error shows</td><td>"Réessayer" (retry) starts the export again. "Reprendre à l'image N" (resume at frame N) starts from the frames already encoded.</td></tr><tr><td>A tile server fails</td><td>After a few minutes of retries, the export stops and names the server. Try again later or change the basemap.</td></tr><tr><td>Locked screen, closed tab, crash</td><td>When the project is reopened, "Reprendre l'export" starts from the last frame kept. "Abandonner" deletes it.</td></tr><tr><td>A step does not finish</td><td>The export stops with a message after a few minutes. "Annuler" works at any time.</td></tr></tbody></table>

</details>

- The frames kept stay three days in the private storage of the browser. Resuming starts two seconds at most before the stop.
- No resuming without this storage, nor for the desktop app with ffmpeg, the frame sequence and the overlay alone. A "Boucle" resumes after an error, not after the app was closed.
- After an interruption, the next start says so. "Détails" opens the "Rapport de diagnostic".

### Other outputs

<details><summary>Show the details (8 rows)</summary>

<table class="wide"><thead><tr><th>Output</th><th>What you get</th></tr></thead><tbody><tr><td>"Image fixe" (still)</td><td>In the "Affiche" mode. The frame at the playhead, at the size of the video, overlay included. "Type d'image": PNG or JPEG.</td></tr><tr><td>"Affiche" (poster)</td><td>A4 or A3 at 300 dpi, portrait or landscape, or square. Title, date, key figures, profile, weather, credits.</td></tr><tr><td>"Habillage seul (fond transparent)"</td><td>Counters, profile, map, titles and credits on a transparent WebM, with no sound, matched frame by frame to the video.</td></tr><tr><td>"Séquence d'images PNG"</td><td>One numbered PNG per frame (<code>Name_00001.png</code>…) in a folder, with no sound. Chrome, Edge or the desktop app.</td></tr><tr><td>"Boucle" (loop)</td><td>12 s that repeat without a cut: one turn around the track, from dawn to evening, under a clear sky. The preview shows the first frame; "Distance" and "Inclinaison" (tilt) set the framing, automatic at first. Format and resolution from "Vidéo", no sound.</td></tr><tr><td>"Plusieurs formats" (several formats)</td><td>Several format × resolution pairs in one go, plus the still and the poster. "Tout exporter".</td></tr><tr><td>"Un film par trace"</td><td>"Choisir le dossier des traces…": one film per track file of the folder.</td></tr><tr><td>"File d'exports" (export queue)</td><td>Several projects rendered one after another.</td></tr></tbody></table>

</details>

- Poster: several tracks each keep their colour. "Carte à plat" gives a map seen from above.
- Poster: "Vue 3D" chooses "Vue d'ensemble" (overview) or "Vue actuelle de la caméra" (current view).
- Poster: "Journée entière" (full day) lights the view from dawn, on the left, to evening, on the right, under a clear sky. "Vue d'ensemble" then looks south. The export takes longer.
- For the current view, place the camera by hand first.
- Sequence: no held frame at the start or the end. If you cancel, the frames written stay. ProRes is not offered.
- One film per track: texts, photos and videos are not carried over, the music is.

### Render several projects in a row

1. Open a project and tick its formats in "Plusieurs formats".
2. Click "Ajouter ce projet à la file" (add this project to the queue).
3. Open the next project and add it too. The queue takes 20 waiting projects.
4. Click "Lancer la file" (start the queue) and choose the folder.

- A project is copied when you add it: changing it afterwards does not change its film.
- The list shows each project, its formats and its state: "en attente", "en cours…", "fait" or "échec".
- The arrows of a waiting project change its rank. "Retirer" removes a project that is not being rendered.
- A project that fails is reported and the queue goes on. "Annuler l'export en cours" stops the queue.
- In the desktop app, the queue runs in a separate window: you keep editing.
- After a close, the interrupted project shows "interrompu : reprendra au début" and the button becomes "Reprendre".
- The browser asks for the folder again. The desktop app keeps it. "Changer de dossier" forgets it.

### Find the settings of an export again

- "Historique des exports", at the bottom of the drawer, lists your latest films: done, cancelled or failed.
- "Réutiliser ces réglages" puts them back in one undoable step.

<a id="offline"></a>
## Work offline

"Hors ligne" (offline), in the "Projet" tab, downloads the map tiles of the track once. The view and the export then work with no connection.

1. Choose the "Largeur du couloir" (corridor width) around the track: 2, 5 or 10 km.
2. Read the estimate: number of tiles and size.
3. Click "Préparer hors ligne".
4. Use "Pause", "Reprendre" or "Annuler" during the download.

- Allow several hundred MB for 20 km. Outside the corridor, the terrain stays coarser.
- The pack is for the track, the terrain source, the imagery and the level of detail chosen at that moment.
- Running "Préparer hors ligne" again with the same settings completes an unfinished pack.
- With an older "Date des photos" of the IGN, the pack keeps the photos of that year.
- Where it is missing, the latest ones need a connection.
- Esri photos are never kept. "Supprimer" frees the space.
- Some sources cap the downloads per day: see the [data sources](Data-sources#attributions-licenses-and-offline-use).

<a id="save"></a>
## Save and reopen a project

A project gathers the tracks, the photos, the videos, the music and every setting in one `.opnflvr` file.

1. Click the project name, in the top bar, to name it.
2. Click "Enregistrer" (<kbd>Ctrl+S</kbd>) and choose the place.
3. Reopen it with "Ouvrir" (<kbd>Ctrl+O</kbd>), or from "Mes projets".

<details><summary>Show the details (8 rows)</summary>

<table class="wide"><thead><tr><th>Function</th><th>What it does</th></tr></thead><tbody><tr><td>"Enregistrer"</td><td>Then rewrites the same file without asking (Chrome, Edge, desktop app). Firefox, Safari and the iPhone download a new copy.</td></tr><tr><td>"Enregistrer sous…" (save as)</td><td><kbd>Ctrl+Shift+S</kbd>, or "Projet" tab. Always asks where to save.</td></tr><tr><td>"Mes projets" (my projects)</td><td>"Projet" tab. Keeps by itself any project with a track and saves it a few seconds after each change.</td></tr><tr><td>"Versions"</td><td>"Enregistrer une version" keeps the project as it is. "Revenir à cette version" goes back to it, and keeps the project from before as a version.</td></tr><tr><td>"Nouveau projet"</td><td>Closes the project, then asks for the track files to import.</td></tr><tr><td>"Préréglages" (presets)</td><td>Save under a name all the settings or one family, with no tracks or photos.</td></tr><tr><td>"Exporter les préréglages…", "Importer des préréglages…"</td><td>Take all your presets from one device to another in a <code>.json</code> file. An imported preset replaces the one with the same name, "Annuler" puts it back.</td></tr><tr><td>Undo, redo</td><td><kbd>Ctrl+Z</kbd>, <kbd>Ctrl+Shift+Z</kbd> or <kbd>Ctrl+Y</kbd>, for every setting and the colour of the tracks. One slider drag counts as one step.</td></tr></tbody></table>

</details>

- With no name, the project takes that of the first track. Old `.json` projects still open.
- "Mes projets" shows a thumbnail of the 3D view and reopens a project in one click.
- "Renommer" and "Supprimer définitivement" are there.
- On start-up, the home screen shows your latest projects: click one to reopen it.
- A project opens in one tab or window at a time.
- "Mes projets", in the logo menu, goes back to the home screen.
- The kept project is saved first and appears under "Récents".
- If your changes are saved nowhere, you are asked: "Enregistrer", "Fermer sans enregistrer" (close without saving) or "Annuler".
- Removing the last track (the cross of its card) closes the project. "Annuler" in the message puts it back, without the undo history.
- Families of presets: "Tous les réglages", "Carte et ambiance", "Trace et marqueur", "Habillage et étiquettes 3D", "Prise de vue".
- Applying a preset keeps the title, the lines, the credits, the logos, the date of the sun and the hidden or pinned landmarks of the project.

<a id="mobile"></a>
## On a phone or tablet

The website installs like an app: full screen, no browser bar, and it starts with no connection.

### Install the app

1. Open the site in Chrome (Android) or in Safari (iPhone, iPad).
2. Android: open the <kbd>⋮</kbd> menu, then "Install app" or "Add to Home screen".
3. iPhone, iPad: tap "Share", then "Add to Home Screen".

- When "Nouvelle version disponible" appears, "Recharger" (reload) moves to that version.

### Send a track to the app

- Android, app installed: in Strava, Garmin Connect, Komoot or Files, tap "Share" and choose OpenFlyover.
- iPhone: first save the file with "Save to Files", then tap "Choisir un fichier" in OpenFlyover.

### Save the film

- With no save dialog (iPhone, iPad, older Android), the buttons open the "Partager / Enregistrer" sheet.
- "Save Video" puts the film in Photos. "Save to Files" puts it elsewhere.

### What changes

- The 3D view is lighter: coarser clouds, "Nappe" for the sea of clouds, imagery up to "Fin", full sharpness when still.
- Films come out at 1080p at most on a phone, 1440p on a tablet. A larger choice comes out at that size.
- The export saves memory: thinner forests, slightly coarser shadows and terrain. The export drawer says so.
- On iPhone and iPad, sound needs Safari 26. Before that, the film comes out "sans le son" (without sound).
- Firefox for Android exports no video: use Chrome. The still works everywhere.
- Keep the screen on and the app in front during an export.
- The app targets Safari on iOS 16.4 or later and Chrome on Android.

### Layout

<details><summary>Show the details (8 rows)</summary>

<table class="wide"><thead><tr><th>Area</th><th>On a phone held upright</th></tr></thead><tbody><tr><td>3D view</td><td>Always at the top. In the column of buttons on the right, "Plein écran" shows it on the whole screen, "✕" leaves. "Outils de la vue" (view tools) holds "Zones de sécurité" (safe zones) and "Capturer cette image" (capture this image). Turning the phone during playback does the same.</td></tr><tr><td>Playback row</td><td>Play, time, "Images clés", "Ajouter" and "⋯" ("Options du film").</td></tr><tr><td>"Options du film"</td><td>Playback speed, sound (when there is some), snapping, "Zone de lecture" (work area: "Début ici", "Fin ici", "Exporter l'extrait", "Retirer") and "Arrêts automatiques" (automatic stops).</td></tr><tr><td>Timeline</td><td>The playhead stays in the middle. Drag the tracks under it. Pinch to zoom.</td></tr><tr><td>Tapped block</td><td>The tab bar offers "Modifier" (edit), "Couper" (split), "Dupliquer", "Supprimer" and "Terminé" (done).</td></tr><tr><td>Tabs</td><td>Settings open in a half-height panel, over the timeline. "Terminé" (done) or a swipe down closes it, "Agrandir" (the arrow) gives it the whole height.</td></tr><tr><td>Top bar</td><td>Project name, "Annuler", "Rétablir", "Plus d'actions" (⋯) and "Exporter".</td></tr><tr><td>"Plus d'actions"</td><td>The entries of the OpenFlyover menu, then "Format de sortie" (output format), "Rechercher un réglage" (search settings), "Ouvrir…" and "Enregistrer".</td></tr></tbody></table>

</details>

- The logo is not in the bar: the entries of the OpenFlyover menu are at the top of "Plus d'actions", without "Raccourcis clavier".
- The panels are always dark: the choice of the theme is not offered there.
- The language is chosen in "Réglages".
- Phone held sideways: tabs stay on the left, the panel opens beside them, the format has its button in the top bar, and "Déplier les pistes" opens the timeline over the view.
- Tablet: tabs on the left, panel and export drawer over the view, timeline open below.

### Gestures in the 3D view

<details><summary>Show the details (5 rows)</summary>

<table><thead><tr><th>Gesture</th><th>Effect</th></tr></thead><tbody><tr><td>One finger</td><td>Orbit around the scene.</td></tr><tr><td>Two fingers</td><td>Pinch to zoom, drag to pan.</td></tr><tr><td>Tap the track</td><td>Move the playhead there.</td></tr><tr><td>Double tap</td><td>"Recadrer la vue" (reframe the view).</td></tr><tr><td>Long press</td><td>The right-click menu: "Ajouter un arrêt ici", "Ajouter un texte ici", "Point d'intérêt ici"…</td></tr></tbody></table>

</details>

<a id="desktop"></a>
## With the desktop app

The desktop app is the same application, with the file dialogs of the system and batch rendering.

<details><summary>Show the details (6 rows)</summary>

<table class="wide"><thead><tr><th>Feature</th><th>Detail</th></tr></thead><tbody><tr><td>Files</td><td>A double-click on an <code>.opnflvr</code> file opens it, on a <code>.gpx</code>, <code>.fit</code>, <code>.igc</code>, <code>.kml</code> or <code>.kmz</code> track imports it. Offline packs and "Mes projets" are in the folder of the app.</td></tr><tr><td>Title bar</td><td>The top bar. Drag an empty part to move the window, double-click to maximise it. The three buttons are after "Exporter", on the left on a Mac.</td></tr><tr><td>Result of an export</td><td>"Ouvrir le dossier" shows the file in the file manager.</td></tr><tr><td>Updates</td><td>Logo menu › "À propos et mises à jour" › "Rechercher une mise à jour". Nothing is checked or installed automatically.</td></tr><tr><td>Windows</td><td>The installer offers the current user or all users (administrator prompt).</td></tr><tr><td>Linux</td><td>Video is encoded by the <code>ffmpeg</code> of the system (<code>sudo apt install ffmpeg</code>). Without it, only stills can be exported.</td></tr></tbody></table>

</details>

### Render one film per track of a folder, with no click

1. Put the track files directly in a folder.
2. Run the command below with your folders.
3. Wait for the window to close, then read `rendu-en-lot.txt` next to the films.

```
openflyover --rendu ~/Tracks/2026 --sortie ~/Films --prereglage "Mountain" --formats 16:9@1080p,9:16@1080p
```

<details><summary>Show the details (4 rows)</summary>

<table><thead><tr><th>Option</th><th>Meaning</th></tr></thead><tbody><tr><td><code>--rendu</code></td><td>The folder of the tracks. Subfolders are not read.</td></tr><tr><td><code>--sortie</code></td><td>The output folder, created if missing. By default, the folder of the tracks.</td></tr><tr><td><code>--prereglage</code></td><td>A preset saved in the app. Otherwise, the current settings.</td></tr><tr><td><code>--formats</code></td><td>format@resolution, comma-separated: <code>16:9</code>, <code>9:16</code>, <code>1:1</code>, <code>4:5</code>, <code>21:9</code> and <code>720p</code>, <code>1080p</code>, <code>1440p</code>, <code>4k</code>.</td></tr></tbody></table>

</details>

Exit code 0: everything is done. 1: a film failed. 2: the command could not run.

<a id="settings"></a>
## Set up the app

The "Réglages" tab gathers the preferences of the app. They apply to this device, not to the project.

<details><summary>Show the details (6 rows)</summary>

<table class="wide"><thead><tr><th>Section</th><th>Settings</th></tr></thead><tbody><tr><td>"Apparence"</td><td>"Thème": "Clair" (light), "Sombre" (dark) or "Système" (except on a phone, always dark). Accent colour. Colour of the bar and the rail. "Rétablir l'apparence par défaut".</td></tr><tr><td>"Langue"</td><td>The language of the interface and of the texts drawn into films.</td></tr><tr><td>"Mode de l'interface"</td><td>"Débutant", "Confirmé" or "Expert": see <a href="#modes">The three modes</a>.</td></tr><tr><td>"Timeline"</td><td>"Afficher l'heure enregistrée" (recorded time, except on a phone held upright), "Timecode à l'image" (frame timecode), and what the snapping catches.</td></tr><tr><td>"Aperçu 3D"</td><td>"Qualité de l'aperçu" (preview quality): "Auto", "Légère" (light) or "Complète" (full).</td></tr><tr><td>"Diagnostic"</td><td>"Afficher le rapport", "Mesurer le coût des couches", "Export de test sans encodage".</td></tr></tbody></table>

</details>

- The diagnostic report describes the device, the settings and the last export.
- It holds no position, nor any track, place or project name.
- "Mesurer le coût des couches" renders a few frames without each layer and shows the time saved. The project is not changed.

<a id="faq"></a>
## Fix a problem

<details><summary>The export is slow.</summary>

Each frame waits for the visible terrain to load, then is rendered at the size of the video.

A graphics card, a good connection or an offline pack speed it up.

Lower the "Qualité de rendu" or the resolution.

</details>

<details><summary>The export stopped or was interrupted.</summary>

Click "Réessayer", or "Reprendre à l'image N".

After a close, reopen the project: "Reprendre l'export" is offered.

See [Export and share](#export).

</details>

<details><summary>Import or export does nothing on my hosted site.</summary>

The site must be served over **HTTPS**. Outside `localhost`, browsers reserve the video encoder and the storage for secure pages.

</details>

<details><summary>My track file is refused.</summary>

Accepted formats are `.gpx`, `.fit`, `.igc`, `.kml` and `.kmz`, up to 64 MB per file.

The message names the file and the reason.

</details>

<details><summary>Can I use Firefox or Safari?</summary>

The view works.

Video export is less proven there and long videos are built in memory.

Prefer Chrome, Edge or the desktop app to export.

</details>

<details><summary>Part of the terrain looks blurred or flat.</summary>

Detail loads around the camera as the map tiles arrive.

During the export, each frame waits for them.

Offline, the terrain stays coarse outside the prepared corridor.

</details>

<details><summary>Weather, water, forests or landmarks do not appear.</summary>

The status bar shows "Échec du chargement" and names the layer.

"Réessayer" (retry), next to it, asks it again at once. Otherwise it is asked again on its own, after 10 s then less and less often, and as soon as the network is back.

</details>

<details><summary>My video has no sound.</summary>

If the browser cannot encode sound, the video comes out silent and the result says so.

A video set to "Suivre la vitesse du survol" is always silent.

</details>

<details><summary>Where are my presets and projects kept?</summary>

In the storage of the browser, or in the folder of the desktop app.

To move to another machine, use "Enregistrer" and copy the `.opnflvr` file.

</details>

<details><summary>Part of the screen shows "Cette partie n'a pas pu s'afficher".</summary>

Only that area failed, the rest works.

"Réessayer" shows it again.

If the message offers "Recharger", a part of the app could not be loaded: save the project, then reload.

</details>

<details><summary>A message reports an unexpected error.</summary>

The message stays until you close it.

If the whole app is interrupted, click "Enregistrer le projet", then "Recharger".

Attach the report of "Réglages" › "Diagnostic" to a bug report.

</details>

<a id="keys"></a>
## Reference: keyboard shortcuts

The same list opens in the app with <kbd>?</kbd>, or from the logo menu. On a Mac, <kbd>Cmd</kbd> replaces <kbd>Ctrl</kbd>. Shortcuts are inactive while you type a text.

<table class="wide"><thead><tr><th>Keys</th><th>Action</th></tr></thead><tbody><tr><td><kbd>Ctrl+K</kbd></td><td>Search a setting.</td></tr><tr><td><kbd>Space</kbd> or <kbd>K</kbd></td><td>Play or pause.</td></tr><tr><td><kbd>←</kbd><kbd>→</kbd></td><td>Step back or forward one second. With a block selected: nudge it by one second, a tenth with <kbd>Shift</kbd>.</td></tr><tr><td><kbd>Shift+←</kbd><kbd>Shift+→</kbd></td><td>Step back or forward five seconds.</td></tr><tr><td><kbd>J</kbd><kbd>L</kbd></td><td>Step back or forward one frame, ten with <kbd>Shift</kbd>.</td></tr><tr><td><kbd>Home</kbd><kbd>End</kbd></td><td>Go to the start or the end of the film.</td></tr><tr><td><kbd>Alt+←</kbd><kbd>Alt+→</kbd></td><td>Previous or next keyframe.</td></tr><tr><td><kbd>I</kbd>, <kbd>O</kbd>, <kbd>Shift+X</kbd></td><td>Set the start, the end of the play area, remove it. No effect in "Débutant" (beginner) mode, which has no timeline.</td></tr><tr><td><kbd>Z</kbd></td><td>Zoom the timeline on the selection, the play area or the whole film.</td></tr><tr><td><kbd>Ctrl</kbd> + wheel</td><td>Zoom the timeline. The wheel alone scrolls a zoomed timeline.</td></tr><tr><td><kbd>S</kbd>, <kbd>T</kbd></td><td>Add a stop at the marker, a text at the playhead.</td></tr><tr><td><kbd>Del</kbd>, <kbd>Shift+Del</kbd></td><td>Delete the selected blocks or keyframes; delete them and close the gap.</td></tr><tr><td><kbd>Ctrl+C</kbd>, <kbd>Ctrl+V</kbd></td><td>Copy the selected texts, photos and music; paste them at the playhead.</td></tr><tr><td><kbd>Ctrl+D</kbd>, <kbd>X</kbd></td><td>Duplicate the selected text or photo; split it at the playhead. A video or a music cannot be split.</td></tr><tr><td><kbd>Ctrl</kbd> + click</td><td>Add a block or a keyframe to the selection, or remove it.</td></tr><tr><td><kbd>Ctrl</kbd> + drag on a track</td><td>Select the keyframes inside the rectangle.</td></tr><tr><td><kbd>Alt</kbd> + drag</td><td>Invert the snapping, on the timeline and on the preview.</td></tr><tr><td><kbd>Alt</kbd><kbd>↑</kbd><kbd>↓</kbd></td><td>Move a track in the list.</td></tr><tr><td><kbd>M</kbd></td><td>In the landmark window: hide the landmark and go to the next.</td></tr><tr><td><kbd>Ctrl+Z</kbd>, <kbd>Ctrl+Shift+Z</kbd> or <kbd>Ctrl+Y</kbd></td><td>Undo, redo.</td></tr><tr><td><kbd>Ctrl+O</kbd>, <kbd>Ctrl+S</kbd>, <kbd>Ctrl+Shift+S</kbd></td><td>Open, save, save as.</td></tr><tr><td><kbd>Ctrl+E</kbd></td><td>Open or close the export drawer.</td></tr><tr><td><kbd>F</kbd>, <kbd>G</kbd></td><td>Reframe the view on the track; show the safe zones.</td></tr><tr><td><kbd>[</kbd></td><td>Fold or unfold the panel.</td></tr><tr><td><kbd>?</kbd></td><td>Show the shortcuts.</td></tr><tr><td><kbd>Esc</kbd></td><td>Close the dialog, then the export drawer, then the selection.</td></tr></tbody></table>

<a id="limits"></a>
## Reference: formats and limits

<table class="wide"><thead><tr><th>Item</th><th>Formats</th><th>Limit</th></tr></thead><tbody><tr><td>Track</td><td>GPX, FIT, IGC, KML, KMZ</td><td>64 MB per file.</td></tr><tr><td>Project</td><td><code>.opnflvr</code>, old <code>.json</code></td><td>One project open at a time.</td></tr><tr><td>Photo, logo</td><td>JPEG, PNG, WebP</td><td>Four logos at most.</td></tr><tr><td>Video added</td><td>MP4, WebM, MOV</td><td>50 MB per file.</td></tr><tr><td>Music</td><td>MP3, M4A, AAC, OGG, Opus, WAV, FLAC</td><td>30 MB per file.</td></tr><tr><td>Video exported</td><td>H.264, HEVC, VP9 or AV1; MP4 or WebM</td><td>720p to 4K; 24, 30 or 60 fps; 1 to 80 Mbit/s.</td></tr><tr><td>Picture format</td><td>16:9, 9:16, 1:1, 4:5, 21:9</td><td>"Libre" is not exported.</td></tr><tr><td>Still, poster</td><td>PNG or JPEG</td><td>Poster: A4 or A3 at 300 dpi, or square.</td></tr><tr><td>Flyover duration</td><td></td><td>From 15 s to 10 min.</td></tr><tr><td>Speed section</td><td></td><td>From ×0.25 to ×4. Playback: from ×0.5 to ×4.</td></tr><tr><td>Export queue</td><td></td><td>20 waiting projects.</td></tr><tr><td>Export resuming</td><td></td><td>Frames kept three days.</td></tr><tr><td>Offline</td><td></td><td>Corridor of 2, 5 or 10 km.</td></tr><tr><td>Weather forecast</td><td></td><td>16 days ahead.</td></tr><tr><td>Strava</td><td></td><td>100 requests per quarter of an hour, 1,000 per day.</td></tr><tr><td>Phone, tablet</td><td></td><td>Export at 1080p at most, 1440p on a tablet.</td></tr></tbody></table>

<a id="modes"></a>
## Reference: the three modes

The mode sets how many settings are shown. It is chosen on first run, then in "Réglages" › "Mode de l'interface".

- A mode hides settings, it does not change the film. A hidden setting keeps its value.
- A setting you changed stays visible in every mode, with the ↺ mark.
- The search (<kbd>Ctrl+K</kbd>) also finds hidden sections and the settings of the export drawer.
- "Débutant" only has "Mon film", "Projet" and "Réglages": see [Make your first film](#first).

<table class="wide"><thead><tr><th>Tab</th><th>"Confirmé" (intermediate)</th><th>"Expert" adds</th></tr></thead><tbody><tr><td>Trace</td><td>List of tracks, line, marker, "Prévoir la sortie", "Corriger les chiffres", track tools.</td><td>Advanced options and marker keyframes.</td></tr><tr><td>Carte</td><td>Terrain exaggeration, choice of imagery, water, forests, landmarks, 3D labels.</td><td>Date and detail of the pictures, terrain source, terrain clean-up, label keyframes.</td></tr><tr><td>Météo, Lumière</td><td>Look, weather of the outing, clouds, snow, sun, days and nights, colours.</td><td>Rain and haze, atmosphere, cloud shadows, night brightness.</td></tr><tr><td>Survol</td><td>Automatic film, motion, height, duration, distance, tilt, transitions.</td><td>Aim, lead, smoothings.</td></tr><tr><td>Objectif</td><td>Hidden.</td><td>The lens effects.</td></tr><tr><td>Habillage</td><td>Style, colour harmony, titles, counters, profile, minimap, weather, logo, text.</td><td>Forced colours and fonts, credits.</td></tr><tr><td>Timeline</td><td>Texts, media, music, shots, speed, play area.</td><td>Stages, keyframe tracks, marker.</td></tr><tr><td>Export</td><td>Platforms, format, resolution, frames per second, quality, loop, several formats, poster.</td><td>Encoding, PNG sequence, overlay alone, direct writing.</td></tr></tbody></table>

<a id="privacy"></a>
## Reference: data and licences

<table class="wide"><thead><tr><th>Subject</th><th>What to know</th></tr></thead><tbody><tr><td>Your track</td><td>It never leaves your device. There is no account.</td></tr><tr><td>What the services see</td><td>The area of the map tiles, a few points rounded to 1 km for the weather, the rectangle around the track for the landmarks.</td></tr><tr><td>Turning requests off</td><td>Weather and landmarks are on by default. Turned off, they send nothing more.</td></tr><tr><td>Strava</td><td>Your credentials stay on the device and are sent to Strava only.</td></tr><tr><td>Updates</td><td>The desktop app only asks GitHub when you click "Rechercher une mise à jour".</td></tr><tr><td>Map tiles</td><td>IGN, swisstopo, PNOA and other open national photos; Esri World Imagery elsewhere; Sentinel-2 (EOX); topographic maps.</td></tr><tr><td>Other data</td><td>OpenStreetMap: landmarks, water, forests, glaciers, regions, paths. Open-Meteo: weather and snow.</td></tr><tr><td>Commercial use</td><td>Open-Meteo forbids it. OpenTopoMap requires the same licence for derived works. Check before you publish.</td></tr></tbody></table>

- Exported videos, pictures and posters carry the credits of the sources.
- "Discrets": the names of the sources in small capitals in a corner. "Complets": the whole sentence.
- "À la fin seulement" (at the end only): nothing during the film, except Open-Meteo while the weather is shown, and Esri.
- The film always ends with the full credits, under the closing card or the profile. The poster carries them in full.
- Mapterhorn and OpenStreetMap ask for a link to their page: "Copier les crédits" provides it for the description of the video.
- Full sources and licences: "À propos et mises à jour", and the [data sources](Data-sources#attributions-licenses-and-offline-use).

<a id="glossary"></a>
## Reference: glossary

<table class="wide"><thead><tr><th>Word</th><th>Meaning</th></tr></thead><tbody><tr><td>Track ("trace")</td><td>The recorded or planned route: a series of GPS points.</td></tr><tr><td>Marker ("marqueur")</td><td>The ball, the figure or the photo that travels along the track.</td></tr><tr><td>Flyover ("survol")</td><td>The part of the film where the camera follows the marker, between the opening and the closing.</td></tr><tr><td>Shot ("plan")</td><td>A camera moment: opening, flyover, stop, closing.</td></tr><tr><td>Stop ("arrêt")</td><td>A pause of the marker while the film goes on.</td></tr><tr><td>Stage ("étape")</td><td>One track of an "À la suite" film.</td></tr><tr><td>Block ("bloc")</td><td>An item of the timeline: stop, text, media, music, speed section.</td></tr><tr><td>Keyframe ("image clé")</td><td>A ◆ (or ■) point of the timeline that fixes a view or a value at one moment.</td></tr><tr><td>Inspector ("inspecteur")</td><td>The right-hand panel, with the settings of the selected block.</td></tr><tr><td>Overlay ("habillage")</td><td>What is drawn over the picture: titles, counters, profile, minimap, logo.</td></tr><tr><td>Template ("gabarit")</td><td>An automatic film ready to apply.</td></tr><tr><td>Landmark ("repère")</td><td>A named place along the track: summit, pass, hut, lake, village.</td></tr><tr><td>Map tile ("image de carte")</td><td>A square of aerial photo or terrain, downloaded on demand.</td></tr><tr><td>D+, D−</td><td>The total ascent and the total descent.</td></tr></tbody></table>
