# Android Developer Technical Responses

**Muhammad Waqas**

------------------------------------------------------------------------

## 1️ Background Location (Android 11--14)

To implement continuous driver tracking every \~15 seconds for 8+ hours,
I would use a **Foreground Service** with `serviceType="location"`
declared in the manifest. Modern Android versions (11--14) heavily
restrict background location, so foreground execution is mandatory for
reliability.

### Permissions Required:

-   `ACCESS_FINE_LOCATION`
-   `ACCESS_BACKGROUND_LOCATION`
-   Foreground service permission (Android 14+)

### LocationRequest Example:

``` kotlin
LocationRequest.Builder(Priority.PRIORITY_HIGH_ACCURACY, 15000L)
    .setMinUpdateIntervalMillis(10000L)
    .setMaxUpdateDelayMillis(15000L)
    .build()
```

I would use `FusedLocationProviderClient` inside a `START_STICKY`
foreground service to ensure the service restarts if killed.

### Recovery Strategy:

If no location is received within a defined timeout, I would call:

``` kotlin
fusedLocationProviderClient.getCurrentLocation(
    Priority.PRIORITY_HIGH_ACCURACY, null
)
```

### Doze Mode Handling:

Foreground services remain active during Doze, but I would add a
`WorkManager` periodic safety check to verify tracking is alive.

### OEM Battery Restrictions:

For manufacturers like Xiaomi/Oppo/Vivo: - Detect manufacturer via
`Build.MANUFACTURER` - Request battery optimization exemption using:

``` kotlin
Intent(Settings.ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS)
```

-   Guide users to enable auto-start permissions manually if required.

------------------------------------------------------------------------

## 2️ Offline Sync using Realm

If a driver is offline for 2 hours, all events would be stored locally
using Realm with a UUID primary key and `synced` flag.

### Realm Model Example:

``` kotlin
open class LocationEntity : RealmObject() {
    @PrimaryKey var id: String = UUID.randomUUID().toString()
    var latitude: Double = 0.0
    var longitude: Double = 0.0
    var timestamp: Long = 0
    var synced: Boolean = false
}
```

### Sync Flow:

1.  Insert location record.
2.  Add entry in SyncQueue table.
3.  When network returns, process queue using WorkManager with:
    -   `NetworkType.CONNECTED`
    -   Exponential backoff

### Duplicate Prevention:

Each record uses UUID. Backend treats ID as idempotent to prevent
duplicate inserts.

------------------------------------------------------------------------

## 3️ BLE / OEM SDK Integration

I isolate SDK logic using Clean Architecture principles.

### Repository Interface:

``` kotlin
interface ScannerRepository {
    fun startScan()
    fun stopScan()
}
```

### SDK Implementation:

``` kotlin
class BleScannerImpl(private val sdk: OEMSdk) : ScannerRepository {
    override fun startScan() {
        sdk.start()
    }
}
```

This prevents tight coupling between SDK and business logic and improves
maintainability and testability.

------------------------------------------------------------------------

## 4️ High Scan Throughput (20+ scans/sec)

Processing must never occur on the main thread. I would use:

``` kotlin
CoroutineScope(Dispatchers.Default)
```

### Using Kotlin Flow:

``` kotlin
scanFlow
    .buffer()
    .conflate()
    .distinctUntilChanged()
    .collectLatest { processScan(it) }
```

-   Deduplicates scans
-   Prevents backpressure overload
-   Ensures UI remains responsive

UI updates use `DiffUtil` instead of `notifyDataSetChanged()` to avoid
performance issues.\
API calls are batched instead of one request per scan.

------------------------------------------------------------------------

## 5️ Multi-App Architecture

I would maintain separate app modules (Driver, Merchant, Warehouse,
Customer) with shared core modules for: - Networking - Database - Common
UI - Utilities

This allows: - Independent release cycles - Smaller APK sizes - Cleaner
separation of responsibilities

If 80--90% logic is shared, flavors may be used. Otherwise, separation
improves scalability.

------------------------------------------------------------------------

## 6️ Security

### API Token Storage:

Use `EncryptedSharedPreferences` backed by Android Keystore (AES-256).

### Realm Encryption:

``` kotlin
RealmConfiguration.Builder()
    .encryptionKey(key)
```

The encryption key is stored securely in Android Keystore.

### Additional Security:

-   HTTPS with certificate pinning (OkHttp)
-   R8/ProGuard obfuscation
-   `FLAG_SECURE` for sensitive screens

------------------------------------------------------------------------

## 7️ OEM Issue Debugging

If location works on Samsung but fails on Xiaomi:

1.  Verify runtime permissions (including background location).

2.  Check battery optimization and auto-start settings.

3.  Inspect Logcat for service kills.

4.  Run:

    ``` bash
    adb shell dumpsys deviceidle
    adb shell appops get package.name
    ```

5.  Confirm foreground service notification is visible.

6.  Manually whitelist app in MIUI battery settings.

In most cases, Xiaomi battery restrictions are the root cause.



## MapMetrics Project 

1 - In this Project i have worked on same scenerios for users

```https://play.google.com/store/apps/details?id=org.mapmetrics.mapmetrics&hl=en```

