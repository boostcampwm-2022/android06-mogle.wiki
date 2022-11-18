## Data

## Domain

## UI

- Moment
``` kotlin
data class MomentModel(
    val location: Location,
    val date: String,
    val content: String,
)
```

- Location
``` kotlin
data class LocationModel(
    val mainAddress: String,
    val detailAddress: String,
    val latitude: Double,
    val longitude: Double,
)
```

- Picture
``` kotlin
data class PictureModel(
    val bitmap: ByteArray
)

```