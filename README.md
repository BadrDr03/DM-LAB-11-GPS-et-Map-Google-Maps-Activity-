# DM-LAB-11-GPS-et-Map-Google-Maps-Activity-

Objectif
Afficher une Google Map dans l’application
Demander la permission de localisation
Écouter les changements de position (Network/GPS)
Ajouter un marker à chaque nouvelle position
Si GPS désactivé : afficher une boîte de dialogue pour l’activer
Zoomer sur la position

---

Partie 1 : Création du projet “Google Maps Activity”
Étape 1 — Créer un nouveau projet Android
Android Studio → New Project
Choisir un projet vide (ou directement Maps Activity selon version)

Étape 2 — Choisir “Google Maps Activity”
Dans les templates : Google Maps Activity
Cliquer Next puis Finish

Étape 3 — Comprendre la structure générée
Après génération, on obtient généralement :
MapsActivity.java
activity_maps.xml (contient le fragment map)
google_maps_api.xml (clé API)
dépendances Gradle (maps)
✅ Checkpoint
Le projet compile (même sans clé, mais la map ne s’affiche pas correctement)


Partie 2 : Clé Google Maps API (google_maps_key)
Étape 4 — Récupérer le lien de génération
Ouvrir res/values/google_maps_api.xml
Lire le commentaire qui contient un lien vers la console Google pour générer une clé.
Étape 5 — Générer la clé
Ouvrir le lien
Créer ou sélectionner un projet Google Cloud
Activer Maps SDK for Android
Créer une API key

Partie 3 : Permissions (Manifest) + logique runtime
Étape 7 — Ajouter les permissions dans AndroidManifest.xml
Ajouter :
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.INTERNET" />
Pourquoi faut-il aussi “runtime permission” ?
Même si la permission est dans le Manifest, Android (6+) exige de demander la permission au moment de l’exécution :
sinon requestLocationUpdates ne fonctionnera pas
ou crash SecurityException
Étape 8 — Ajouter buildAlertMessageNoGps() dans MapsActivity
Ajouter exactement cette méthode :
private void buildAlertMessageNoGps() {
    final AlertDialog.Builder builder = new AlertDialog.Builder(this);
    builder.setMessage("Your GPS seems to be disabled, do you want to enable it?")
            .setCancelable(false)
            .setPositiveButton("Yes", new DialogInterface.OnClickListener() {
                public void onClick(final DialogInterface dialog, final int id) {
                    startActivity(new Intent(android.provider.Settings.ACTION_LOCATION_SOURCE_SETTINGS));
                }
            })
            .setNegativeButton("No", new DialogInterface.OnClickListener() {
                public void onClick(final DialogInterface dialog, final int id) {
                    dialog.cancel();
                }
            });
    final AlertDialog alert = builder.create();
    alert.show();
}
Explication 
setCancelable(false) : l’utilisateur ne peut pas fermer en cliquant ailleurs.
Bouton Yes : ouvre les paramètres de localisation.
Bouton No : ferme la boîte.


Remarque 
Cette boîte est déclenchée quand le provider est désactivé (onProviderDisabled).
Pour un contrôle plus propre, on peut aussi vérifier dès le début si le GPS est activé.

Partie 4 : Implémentation complète de onMapReady()
Étape 9 — Modifier onMapReady() (version claire + robuste)
Ton code fonctionne, mais il manque un point : déplacer la caméra vers la position réelle (pas Sydney).
Voici une version détaillée très proche de la tienne, avec commentaires :
@Override
public void onMapReady(GoogleMap googleMap) {
    mMap = googleMap;

    // 1) LocationManager permet d'écouter la localisation
    LocationManager locationManager = (LocationManager) getSystemService(Context.LOCATION_SERVICE);

    // 2) Marker initial (exemple)
    LatLng sydney = new LatLng(-34, 151);
    mMap.addMarker(new MarkerOptions().position(sydney).title("Marker in Sydney"));
    Toast.makeText(getApplicationContext(), "Map Ready", Toast.LENGTH_SHORT).show();

    // 3) Vérifier permission runtime
    boolean permissionGranted =
            ActivityCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION)
                    == PackageManager.PERMISSION_GRANTED;

    if (permissionGranted) {

        // 4) Demander des mises à jour de position via NETWORK_PROVIDER
        // NETWORK_PROVIDER: utilise Wi-Fi/4G (souvent disponible en intérieur)
        locationManager.requestLocationUpdates(
                LocationManager.NETWORK_PROVIDER,
                1000,   // minTime = 1 seconde
                50,     // minDistance = 50 mètres
                new LocationListener() {

                    @Override
                    public void onLocationChanged(Location location) {
                        double latitude = location.getLatitude();
                        double longitude = location.getLongitude();

                        // 5) Afficher un toast (debug)
                        Toast.makeText(getApplicationContext(),
                                latitude + " " + longitude,
                                Toast.LENGTH_SHORT).show();

                        // 6) Ajouter un marker pour la nouvelle position
                        LatLng position = new LatLng(latitude, longitude);
                        mMap.addMarker(new MarkerOptions().position(position).title("Marker"));

                        // 7) Zoomer et centrer sur cette position (recommandé)
                        float zoomLevel = 15.0f;
                        mMap.moveCamera(CameraUpdateFactory.newLatLngZoom(position, zoomLevel));
                    }

                    @Override
                    public void onStatusChanged(String provider, int status, Bundle extras) {
                        // Optionnel (déprécié sur certaines versions)
                    }

                    @Override
                    public void onProviderEnabled(String provider) {
                        // Provider activé (réseau/GPS)
                    }

                    @Override
                    public void onProviderDisabled(String provider) {
                        // Si le provider est désactivé, proposer d'activer GPS
                        buildAlertMessageNoGps();
                    }
                }
        );

    } else {
        // 8) Si pas de permission : la demander
        ActivityCompat.requestPermissions(
                this,
                new String[]{Manifest.permission.ACCESS_FINE_LOCATION},
                200
        );
    }

    // 9) Mise en place caméra initiale (optionnel)
    mMap.moveCamera(CameraUpdateFactory.newLatLng(sydney));
}
Explication bloc par bloc
(1) LocationManager
Service Android qui permet d’écouter des sources de localisation (“providers”) : GPS, réseau.
(4) NETWORK_PROVIDER vs GPS_PROVIDER
NETWORK_PROVIDER : plus rapide, marche souvent en intérieur, moins précis.
GPS_PROVIDER : plus précis, lent, nécessite ciel ouvert.
(6) Marker à chaque update
Problème possible : trop de markers (pollution).
Solution : garder un seul marker et le déplacer.
(7) Zoom & camera
Sans moveCamera(newLatLngZoom), on ajoute un marker mais la carte peut rester ailleurs.

![Import OVA](https://github.com/user-attachments/assets/e2aea489-5c78-4fdf-848f-520aae17702b)


Partie 5 : Gestion de la réponse requestPermissions
Étape 9-bis — Ajouter onRequestPermissionsResult
Sans ça, si l’utilisateur accepte la permission, rien ne se passe tant que la map ne se recharge pas.
@Override
public void onRequestPermissionsResult(int requestCode, String[] permissions, int[] grantResults) {
    super.onRequestPermissionsResult(requestCode, permissions, grantResults);

    if (requestCode == 200) {
        if (grantResults.length > 0 && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
            Toast.makeText(this, "Permission accordée", Toast.LENGTH_SHORT).show();
            // Re-déclencher la logique (simple : relancer map)
            onMapReady(mMap);
        } else {
            Toast.makeText(this, "Permission refusée", Toast.LENGTH_LONG).show();
        }
    }
}


Étape 10 — Code zoom (Rappel et bonne pratique)
Tu as donné :
float zoomLevel = 15.0f; //This goes up to 21
mMap.moveCamera(CameraUpdateFactory.newLatLngZoom(position, zoomLevel));
Explication
zoomLevel = 15 : rue/quartier
zoomLevel = 18-20 : détails (bâtiments)
zoomLevel = 10-12 : ville
Remarque 
Au lieu de moveCamera, on peut utiliser animateCamera pour une transition fluide :
mMap.animateCamera(CameraUpdateFactory.newLatLngZoom(position, 15f));
