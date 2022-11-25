## Data

<img src="https://user-images.githubusercontent.com/54761791/203890758-6043f56e-052f-4767-9073-fbc509967fd7.png" width="750" height="500"/>

- Moment
```kotlin
data class MomentEntity(
    @PrimaryKey(autoGenerate = true) @ColumnInfo(name = "moment_id") val id: Long = 0L,
    @Embedded val place: PlaceEntity,
    @ColumnInfo(name = "thumbnail_id", index = true) val thumbnailId: Long?,
    @ColumnInfo(name = "content") val content: String,
    @ColumnInfo(name = "date") val date: Long,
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

- Location
```kotlin
data class LocationEntity(
    val latitude: Double,
    val longitude: Double,
)
```

- Picture
```kotlin
data class PictureEntity(
    @PrimaryKey(autoGenerate = true) @ColumnInfo(name = "picture_id") val id: Long = 0L,
    @ColumnInfo(name = "fileName") val fileName: String,
)
```

- Location
```kotlin
data class LocationEntity(
    val latitude: Double,
    val longitude: Double,
)
```

- Globe
```kotlin
data class GlobeEntity(
    @PrimaryKey(autoGenerate = true) @ColumnInfo(name = "globe_id") val id: Long = 0L,
    @ColumnInfo(name = "name") val name: String,
)
```

## Domain
- Moment
``` kotlin
data class Moment(
    val id: Long,
    val place: Place,
    val pictures: List<Picture>,
    val content: String,
    val globes: List<Globe>,
    val date: Long,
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
    val name: String,
)
```

## UI

- Moment
``` kotlin
data class MomentModel(
    val id: Long = 0,
    val place: PlaceModel,
    val pictures: List<PictureModel>,
    val content: String,
    val globes: List<GlobeModel>,
    val date: Long,
): Serializable
```

- Place
``` kotlin
data class PlaceModel(
    val mainAddress: String,
    val detailAddress: String,
    val location: LocationModel
) : Parcelable
```

- Location
```kotlin
data class LocationModel(
    val latitude: Double,
    val longitude: Double,
) : Parcelable
```

- Picture
```kotlin
data class PictureModel(
    val bitmap: Bitmap
)
```

- Globe
```kotlin
data class GlobeModel(
    val name: String,
)
```