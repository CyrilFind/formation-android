# TP 5: Sujets d'exploration

Les étapes suivantes sont optionnelles et dépendent de chaque projet, je les utiliserai pour vous donner un point de départ: documentation, library, ... et plus d'aide si c'est utile.

## Injection de Dépendances

Implémentez de l'injection de dépendances:

- je recommande [Koin](https://insert-koin.io/) (à voir: [intégration avec Navigation3](https://insert-koin.io/docs/reference/koin-compose/navigation3/#after-navigation-3))
- vous pouvez aussi utiliser [Hilt](https://developer.android.com/training/dependency-injection/hilt-android)

[Documentation Android](https://developer.android.com/training/dependency-injection)

## Tests

<aside class="positive">

🧑‍🏫 Les tests unitaires sont très importants dans un contexte professionnel: ce sont des petites fonctions qui testent chacune une petite partiw

</aside>

Implémentez des tests unitaires:

[Documentation Android](https://developer.android.com/training/testing/local-tests)

## Permissions

Selon votre projet, vous pourriez avoir besoin d'accéder à certaines ressources nécessitant des permissions, notamment des "Runtime Permission"

[Documentation Android](https://developer.android.com/guide/topics/permissions)

## Caméra

Si vous voulez seulement capturer une image ou une vidéo, vous pouvez utiliser un `ActivityResultContract` avec l'intent système:

```kotlin
val takePicturePreview = rememberLauncherForActivityResult(TakePicturePreview()) { bitmap ->
  // récupère un bitmap directement (qualité faible)
}
takePicturePreview.launch()

private val uri by lazy {
    contentResolver.insert(MediaStore.Images.Media.EXTERNAL_CONTENT_URI, ContentValues())
}
val takePicture = rememberLauncherForActivityResult(TakePicture()) { success ->
    // écrit dans le fichier passé en URI (qualité potentiellement élevée)
}
takePicture.launch(uri)
```

[Documentation Android](https://developer.android.com/training/basics/intents/result#register)

Si vous voulez une intégration plus profond avec la caméra (ex: filtre snapchat), vous pourrez avoir besoin de permissions (voir section "Permissions") et d'utiliser [CameraX](https://developer.android.com/media/camera/camerax)

[Documentation Android](https://developer.android.com/media/camera/get-started-with-camera)

## Accès Fichiers

Si vous voulez accéder à des photos, vidéos "au cas par cas", vous pouvez utiliser [`PhotoPicker`](https://developer.android.com/training/data-storage/shared/photo-picker), par exemple pour une image:

```kotlin
// Registers a photo picker activity launcher in single-select mode.
val pickMedia = rememberLauncherForActivityResult(PickVisualMedia()) { uri ->
    if (uri != null) {
        Log.d("PhotoPicker", "Selected URI: $uri")
    } else {
        Log.d("PhotoPicker", "No media selected")
    }
}

// Launch the photo picker and let the user choose only images.
pickMedia.launch(PickVisualMediaRequest(PickVisualMedia.ImageOnly))
```

Pour des cas plus avancés vous aurez peut-être besoin de permissions (voir section "Permissions") et d'utiliser le [Storage Access Framework](https://developer.android.com/guide/topics/providers/document-provider)

## Stockage

Selon votre projet (si l'API permet seulement de GET par exemple), aidez vous de la documentation pour choisir une solution de stockage de données locale.

[Documentation Android](https://developer.android.com/training/data-storage)

Pour les cas simple, par exemple stocker un token, vous pouvez utiliser les [DataStore Preferences](https://developer.android.com/topic/libraries/architecture/datastore#preferences-datastore-dependencies) ([exemple Compose](https://developer.android.com/topic/libraries/architecture/datastore#compose))

Pour des données plus complexes, vous pouvez utiliser [Room](https://developer.android.com/training/data-storage/room)

// attention: Room crash quand on change un modele

## Location

[Documentation Android](https://developer.android.com/develop/sensors-and-location/location)

## Sensors

[Documentation Android](https://developer.android.com/develop/sensors-and-location/sensors/sensors_overview)

## Background

Selon votre projet, aidez vous de la documentation pour choisir une solution de travail en arrière-plan.

Vous pouvez par exemple:

- Envoyer des rappels avec une alarme: [AlarmManager](https://developer.android.com/develop/background-work/services/alarms)
- télécharger des données quand un wifi est disponible: [WorkManager](https://developer.android.com/develop/background-work/background-tasks/persistent)

[Documentation Android](https://developer.android.com/develop/background-work/background-tasks)

## Notifications

[Documentation Android](https://developer.android.com/develop/ui/views/notifications)

## Audio/Video

[Documentation Android](https://developer.android.com/media/audio-and-video)

## A11y

Gérer l'accessibilité (via `TalkBack`)

[Documentation Android](https://developer.android.com/guide/topics/ui/accessibility/apps)

## Graphs

[Library: Vico](https://github.com/patrykandpatrick/vico)

## Time

Si vous devez manipuler des dates/heures, vous pourrez avoir besoin de [KotlinX DateTime](https://github.com/Kotlin/kotlinx-datetime)

Par exemple si votre API renvoie des timestamps, vous pourrez les sérialiser/désérialiser en utilisant le type `Instant` ou `LocalDateTime` (voir selon le format)

## Autres

Pour toute autre sujets, voyez avec moi !

[Codelabs](https://developer.android.com/get-started/codelabs)

## Rendu et Barême approximatif

Il y aura une démo rapide chaque groupe lors de la dernière séance (5-10min max)

Vous aurez ensuite environ 1 semaine pour peaufiner votre projet avant que j'évalue le code et le reste.

Barême approximatif:

- TP1/TP3/TP3 /6 + bonus pour les étapes finales de chaque TP
- TP4/TP5: projet perso complet /10
- Qualité globale du code et architecture /3
- UI/UX correcte: joli, utilisable, navigation facile /1
- malus si je dois redemander un accès, de re-commiter des fichiers manquants, si je dois bricoler le code pour que ça compile / -1

⚠️ ⚠️ ⚠️ Pour éviter les malus: je vous conseille de tester de pull votre propre projet dans un nouveau dossier et de compiler pour être sûrs que tout ira bien quand je ferai de même ! ⚠️ ⚠️ ⚠️

Faites une capture video de présentation rapide de chacune de vos fonctionnalités en quelques minutes à mettre sur le repo git pour que je ne rate rien de ce que vous avez fait !

- Renseignez le document de suivi (google spreadsheet): soit en un seul projet soit en 2, sur un seul repo ou sur 2, comme vous préférez.

- Écrivez un README.md **COURT** (ne générez pas par IA) listant simplement ce que vous avez réalisé en résumé.

- Ajoutez aussi une courte vidéo de démonstration (moins d'une minute), l'outil de capture d'android studio est pratique pour ça: ![Capture Video](/assets/video_capture.png)
