TOUCHLINE v28 - BUNDLED FACEPACK + LOGOPACK
===========================================

This project ZIP contains:
- Facepack Lite 19.0 images extracted to assets/faces/
- FM22 Mobile club logos (normal/clubs) extracted to assets/logos/
- assets/faces-index.json listing bundled face image filenames
- Patched index.html to show bundled portraits and club logos offline

Integration notes:
- Facepack source files are FM player-ID filenames, while Touchline v28's generated player database does not provide a verified FM ID/name cross-reference.
- To avoid claiming incorrect identity matching, the bundled portraits are assigned consistently per Touchline player using their game ID/name hash. These are visual portrait assignments, not verified real-player photo matches.
- Club logo rendering uses Touchline's existing club-name mapping to FM club IDs. Clubs not covered by the mapping continue to show the game's existing crest.
- The bundled media is included in the project; this is NOT a compiled APK. Build the Android APK from this project ZIP.
