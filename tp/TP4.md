# TP 4: Project perso

## À vous de jouer

<aside class="positive">

C'est le moment de commencer votre projet perso, inspirez vous de ce qu'on a fait jusqu'ici et demandez moi de vous aider !

</aside>

Créez un nouveau projet Compose: cette fois on va essayer de faire plus proprement même si au tout début ça pourra être un peu brouillon quand vous testerez l'API, quelques conseils:

- bien découper vos fichiers
- garder le code propre et simple, suivez l'archi Screen-VM-Repository
- utiliser des `@Preview` pour chaque composant (pour les composants "Screen", créez des sous composants "stateless" avec en en paramètre l'état directement et pas le ViewModel)

## Liste et Internet

- Dans un 1er temps, vous allez de voir afficher une liste d'éléments depuis une API
- Commencez par tester votre API (avec `curl` par exemple),
- Vous pouvez récupérer quasiment toute la logique dans `Api`: Copiez collez le fichier et renommez selon votre Api (ex: FacebookApi)
- Dans la plupart des cas vous aurez juste à changer la `baseUrl()` et le `TOKEN`
- Si la méthode d'authentification est différente je pourrai vous aider à adapter (voir section "Login")

## Navigation

- Créez une navigation avec `NavDisplay`
- Créez un nouvel écran de détails
- Dans celui ci, affichez des informations plus complètes sur vos éléments
- Faites en sorte de naviguer dans ce nouvel écran en cliquant sur un item dans la liste, en vous inspirant de ceci (en cas de conflit de nommage avec les écrans précédents, renommez les comme vous le souhaitez):

```kotlin
@Serializable
data object ListNavScreen : NavKey
@Serializable
data class DetailNavScreen(val id: String) : NavKey
```

<aside class="positive">

🧑‍🏫 Dans cet exemple, contrairement à précédemment, on passe un ID au lieu de l'objet entier.

C'est une meilleure pratique, un peu comme en web quand vous cliquez sur un profil le lien est `.../profile/1234`, il ne contient pas toutes les infos à afficher.

Donc ici pour gérer votre écran détail vous allez faire un autre ViewModel, un autre call réseau, etc...

[Documentation Navigation3](https://developer.android.com/guide/navigation/navigation-3)
[Samples Navigation3](https://github.com/android/nav3-recipes)

</aside>

## Images

Faire en sorte d'afficher des images en utilisant [Coil](https://coil-kt.github.io/coil/), dans la liste et/ou dans le détail si possible.

Si ça ne colle pas du tout à votre projet, ajoutez en au moins quelques unes pour habiller votre interface.

## Login

Si votre projet le permet, ajoutez un parcours de login à votre app pour remplacer le TOKEN en dur dans le code si c'est possible (ou autre méthode d'authentification)

[Library: OpenID Connect](https://github.com/kalinjul/kotlin-multiplatform-oidc)

[Library: AppAuth](https://github.com/openid/AppAuth-Android)

## Architecture

Respectez une architecture minimale:

- Écrans Compose: affichage seulement
- ViewModels:
  - map les données en états à afficher
  - remonte les events et adapte les états à afficher en fonction
- Repository:
  - lance les requête sur les web-services et/ou bases de données
  - map les données brutes en "objets métiers"

un exemple de squelette simplifié:

```kotlin
sealed interface UiState {
    object Loading : UiState
    data class Success(val items: List<MyData>) : UiState
    data class Error(val message: String) : UiState
}

class MyViewModel(private val repository: MyRepository) : ViewModel() {
    var uiState = MutableStateFlow(UiState.Loading)

    fun loadData() {
        viewModelScope.launch {
            val data = repository.getData()
            uiState.value = if (data.isEmpty()) {
                UiState.Error("No data found")
            } else {
                UiState.Success(data)
            }
        }
    }
}

class MyRepository(private val webService: MyWebservice) {
    suspend fun getData(): List<MyData> {
        return webService.fetchData()
            .map { rawData -> MyData(id = rawData.id, ...) }
    }
}

interface MyWebservice {
    @GET("data")
    suspend fun fetchData(): List<RawData>
}

@Composable
fun MyScreen(viewModel: MyViewModel) {
  val state = viewModel.uiState.collectAsState()
    when(val currentState = state.value) {
        is UiState.Loading -> CircularProgressIndicator()
        is UiState.Error -> Text(currentState.message)
        is UiState.Data -> MyDataList(currentState.items)
    }
}
```

essayez au maximum de combiner les données dans un seul objet `uiState` (plus complet que dans cet exemple simple avec juste une liste) à collecter depuis les écrans plutôt que d'avoir plusieurs flows à collecter

[Documentation Android](https://developer.android.com/topic/architecture)
