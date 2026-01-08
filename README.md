# Estrutura do Projeto

1. Módulos:
   - `app`: Módulo principal do aplicativo.
   - `data`: Módulo responsável pela manipulação de dados (ex.: repositórios).
   - `domain`: Módulo onde a lógica de negócios reside (ex.: casos de uso).
   - `presentation`: Módulo responsável pela interface do usuário (ex.: atividades, fragmentos).

# Dependências

Adicione as seguintes dependências no `build.gradle` do seu projeto:

```groovy
// Hilt
implementation "com.google.dagger:hilt-android:2.40"
kapt "com.google.dagger:hilt-compiler:2.40"

// Retrofit para consumir a API
implementation 'com.squareup.retrofit2:retrofit:2.9.0'
implementation 'com.squareup.retrofit2:converter-gson:2.9.0'

// Coroutines para chamadas assíncronas
implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.5.2'

// ViewModel
implementation "androidx.lifecycle:lifecycle-viewmodel-ktx:2.4.0"
```

# Configuração do Hilt

No seu aplicativo, você precisará inicializar o Hilt:

```kotlin
@HiltAndroidApp
class MyApplication : Application()
```

# Estrutura de Módulos

# Módulo `data`

1. API Service:

```kotlin
interface MovieApiService {
    @GET("movie/popular")
    suspend fun getPopularMovies(@Query("api_key") apiKey: String): MovieResponse
}
```

2. Repository:

```kotlin
class MovieRepository @Inject constructor(private val apiService: MovieApiService) {
    suspend fun getPopularMovies(apiKey: String): List<Movie> {
        return apiService.getPopularMovies(apiKey).results
    }
}
```

# Módulo `domain`

1. Use Cases:

```kotlin
class GetPopularMoviesUseCase @Inject constructor(private val repository: MovieRepository) {
    suspend operator fun invoke(apiKey: String): List<Movie> {
        return repository.getPopularMovies(apiKey)
    }
}
```

# Módulo `presentation`

1. ViewModel:

```kotlin
@HiltViewModel
class MovieViewModel @Inject constructor(private val getPopularMoviesUseCase: GetPopularMoviesUseCase) : ViewModel() {

    private val _movies = MutableLiveData<List<Movie>>()
    val movies: LiveData<List<Movie>> get() = _movies

    fun fetchPopularMovies(apiKey: String) {
        viewModelScope.launch {
            _movies.value = getPopularMoviesUseCase(apiKey)
        }
    }
}
```

2. UI Components:

Você pode criar uma `Activity` ou `Fragment` que observa a lista de filmes e exibe as informações.

```kotlin
@AndroidEntryPoint
class MainActivity : AppCompatActivity() {
    private val viewModel: MovieViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        viewModel.movies.observe(this) { movies ->
            // Atualize sua UI aqui
        }
        
        viewModel.fetchPopularMovies("YOUR_API_KEY")
    }
}
```

# Configuração do Retrofit

No módulo `data`, configure o Retrofit para interagir com a API:

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    @Provides
    @Singleton
    fun provideRetrofit(): Retrofit {
        return Retrofit.Builder()
            .baseUrl("https://api.themoviedb.org/3/")
            .addConverterFactory(GsonConverterFactory.create())
            .build()
    }

    @Provides
    @Singleton
    fun provideMovieApiService(retrofit: Retrofit): MovieApiService {
        return retrofit.create(MovieApiService::class.java)
    }
}
```

# Conclusão

Esse guia fornece uma estrutura básica para o seu aplicativo "Explorador de Filmes", utilizando Clean Architecture, Hilt para Injeção de Dependência e modularização. Você pode expandir esse projeto adicionando mais funcionalidades, como detalhes do filme, pesquisa, e gerenciamento de estados de carregamento e erro. 
