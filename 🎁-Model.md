## Data
- Moment
```kotlin
data class MomentEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0L,
    @Embedded val location: LocationEntity,
    @ColumnInfo(name = "thumbnail_id") val thumbnailId: Long,
    @ColumnInfo(name = "content") val content: String,
    @ColumnInfo(name = "date") val date: String,
)
```

- Location
```kotlin
data class LocationEntity(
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

## Domain
- Moment
``` kotlin
data class MomentModel(
    val id: Long,
    val mainAddress: String,
    val detailAddress: String,
    val images: List<ByteArray>?,  // 현재는 ByteArray형인데, Picture 형으로 변경해야 될 듯 합니다.
    val content: String,
    val globes: List<String>,
    val date: String
)
```

- Location
```kotlin
data class Location(
    val mainAddress: String,
    val detailAddress: String,
    val latitude: Double,
    val longitude: Double
)
```

- Picture
```kotlin
data class Picture(
    val bitmap: ByteArray
)
```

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
    val bitmap: Bitmap
)

```