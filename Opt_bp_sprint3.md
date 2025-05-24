En búsqueda de satisfacer nuestro objetivo de la estrategia de pruebas, aplicamos las siguientes micro optimizaciones y buenas prácticas al código.

# Micro-optimizaciones

### RecyclerView

Siguiendo la documentación [Oficial de Android](https://developer.android.com/develop/ui/views/layout/recyclerview) implementamos recycler views al momento de hacer las HUs de Listar.

[PermaLink](https://github.com/galoryzen/vinilos/blob/cf90fa9d94025880e6bf3e18c52e377fc4f662da/app/src/main/java/com/example/vinilos/ui/album/AlbumAdapter.kt#L24-L45)
```kotlin
    inner class AlbumViewHolder(
        private val binding: AlbumListItemBinding,
        private val onItemClicked: (Album) -> Unit
    ) : RecyclerView.ViewHolder(binding.root) {
        fun bind(album: Album) {
            binding.albumNameText.text = album.name


            val artistName = album.performers?.firstOrNull()?.name ?: itemView.context.getString(R.string.unknown_artist)
            binding.albumArtistText.text = artistName


            itemView.setOnClickListener {
                onItemClicked(album)
            }


            Glide.with(binding.root.context)
                .load(album.cover)
                .placeholder(R.drawable.baseline_album_24)
                .error(R.drawable.ic_launcher_foreground)
                .into(binding.albumCoverImage)
        }
    }
```

Así como lo hacen en su [ejemplo](https://github.com/android/views-widgets-samples/tree/main/RecyclerViewKotlin/)

> [!IMPORTANT] 
> Esto también nos llevó a implementar otras optimizaciones como usar **ListAdapter** y **DiffUtil**.

### android:baselineAligned="false"

[Link al commit](https://github.com/galoryzen/vinilos/commit/10742df3ec5fa4e8bc5ee1c4b5786e55baddaa5e)

### Android Lint: Performance > Unused Resources

Eliminamos los recursos no utilizados y corregimos un recurso que si debía estar en uso.

![image](https://github.com/user-attachments/assets/d5f3257f-91cc-4a0d-be4c-a379447a6a41)

[Link al commit](https://github.com/galoryzen/vinilos/commit/bc71902feccaa355674a498343fafb865b41a19b)

### Mejorar el collector_comment_list_item.xml

[Link al commit](https://github.com/galoryzen/vinilos/commit/a88bee831c61a3bcdbda123e7ca0ff909dfa75dd)

Antes se contaba con un Linear Layout dentro de un constraint Layout, el cual no estaba haciendo nada. Asi quedó el Linear Layout como el root.

# Corrutinas

## ViewModelScopes

Previamente ya habíamos implementado corrutinas a los llamados en los ViewModels tal como puede verse aqui:

[PermaLink](https://github.com/galoryzen/vinilos/blob/cf90fa9d94025880e6bf3e18c52e377fc4f662da/app/src/main/java/com/example/vinilos/ui/album/AlbumViewModel.kt#L30-L47)

```kotlin
    private fun fetchAlbums() {
        viewModelScope.launch {
            _isLoading.value = true
            _error.value = null
            try {
                val result = repository.getAllAlbums()
                if (result != null) {
                    _albums.value = result
                } else {
                    _error.value = "Error al cargar los álbumes"
                }
            } catch (e: Exception) {
                _error.value = "Excepción: ${e.message}"
            } finally {
                _isLoading.value = false
            }
        }
    }
```

Donde seguimos lo proporcionado por la documentación de [Android Oficial de Google](https://developer.android.com/topic/libraries/architecture/coroutines)

Más específicamente asociamos la corrutina al scope del ViewModel, haciendo que cuando se destruya el fragmento también lo haga la corrutina.

## Suspend Functions

[PermaLink](https://github.com/galoryzen/vinilos/blob/cf90fa9d94025880e6bf3e18c52e377fc4f662da/app/src/main/java/com/example/vinilos/data/repository/AlbumRepository.kt#L11-L25)

```kotlin
    suspend fun getAllAlbums(): List<Album>? {
        try {
            val response = apiService.getAlbums()
            if (response.isSuccessful) {
                Log.d("AlbumRepository", "Data received: ${response.body()}")
                return response.body()
            } else {
                Log.e("AlbumRepository", "API Error Response: ${response.errorBody()?.string()}")
                return null
            }
        } catch (e: Exception) {
            Log.e("AlbumRepository", "Network Exception: ${e.message}", e)
            return null
        }
    }
```

También seguimos la documentación de [Android Oficial de Google](https://developer.android.com/kotlin/coroutines/coroutines-adv).


# Memoria

## Cache

Se implementó LRU Cache en la aplicación [Evidencia](https://github.com/galoryzen/vinilos/pull/45)

El cache presenta rendimientos muy notables, sobre todo porque los mismos recursos son presentados en diferentes vistas, lo que permite que la aplicación no tenga que hacer llamados a la API para obtener los mismos datos, lo que reduce el uso de datos y el tiempo de respuesta.