## Data
- Moment
```kotlin
data class MomentEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0L,
    @Embedded val Place: PlaceEntity,
    @ColumnInfo(name = "thumbnail_id") val thumbnailId: Long,
    @ColumnInfo(name = "content") val content: String,
    @ColumnInfo(name = "date") val date: String,
)
```

- Place
```kotlin
data class PlaceEntity(
    val mainAddress: String,
    val detailAddress: String,
    val latitude: Double,
    val longitude: Double,
)
```

- Picture
```kotlin
data class PictureEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0L,
    @ColumnInfo(name = "bitmap") val bitmap: ByteArray,
)
```

- Location
```kotlin
data class LocationEntity(
    val latitude: Double,
    val longitude: Double,
)
```

## Domain
- Moment
``` kotlin
data class Moment(
    val id: Long,
    val place: Place
    val images: List<Picture>,
    val content: String,
    val globes: List<Globe>,
    val date: String
)
```

- Place
```kotlin
data class Place(
    val mainAddress: String,
    val detailAddress: String,
    val location: Location
)
```

- Location
```kotlin
data class Location(
    val latitude: Double,
    val longitude: Double,
)
```

- Picture
```kotlin
data class Picture(
    val bitmap: ByteArray
)
```

- Globe
```kotlin
data class Globe(
    val id: Long
    val name: String
)
```

## UI

- Moment
``` kotlin
data class MomentModel(
    val place: Place,
    val date: String,
    val content: String,
)
```

- Place
``` kotlin
data class PlaceModel(
    val mainAddress: String,
    val detailAddress: String,
    val location: LocatinoModel,
)
```

- Location
```kotlin
data class LocationModel(
    val latitude: Double,
    val longitude: Double,
)
```

- Picture
``` kotlin
data class PictureModel(
    val bitmap: Bitmap
)

```