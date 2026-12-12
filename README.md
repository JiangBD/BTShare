# BTShare

**BTShare** is an offline peer-to-peer file transfer app for **Windows** and **Android** over **Bluetooth Classic (RFCOMM)**. It transfers files without Wi-Fi, internet, or cloud relays by pairing **QR-code handshakes** with **parallel multi-channel RFCOMM streaming**.

## How It Works

1. **Pair & Trust (Type 1 QR):** Devices bond via OS Bluetooth settings (Android can also trigger `createBond()`). Scanning a peer's QR registers its Bluetooth MAC and worker budget (`max(1, CPU cores − 3)`) in a local SQLite database.
2. **Offer File (Type 2 QR):** `MasterSender` picks `N = min(local_budget, peer_budget)` parallel channels, generates `N` per-session UUIDs, opens `N` RFCOMM server sockets, and renders a QR containing the sender MAC, filename, size, and UUID list.
3. **Parallel Transfer:** After the receiver scans and accepts, `MasterReceiver` resolves each UUID (SDP lookup on Windows; RFCOMM service records on Android) and runs `N` concurrent worker threads. Each channel streams its fixed byte range in 1,000-byte writes directly into the target offset and closes with a 1-byte `'K'` ACK.
4. **Access Check & Control:** Every `Sender` rejects connections whose remote MAC does not match the intended peer. A central `ProcessorController` tracks progress, logs history, and closes all active sockets on cancellation.

## Architecture & Stack

Both clients (`Java/BTShare` and `Android/BTShare`) implement the same wire protocol, SQLite schema (`device`, `thisdevice`, `history`), and coordinator/worker threading model (`MasterSender`/`Sender`, `MasterReceiver`/`Receiver`).

| Layer | Windows Desktop (`Java/BTShare`) | Android (`Android/BTShare`) |
| :--- | :--- | :--- |
| **Build & JDK** | Java 17, Apache NetBeans / Ant | Java 8 (JDK 17 build), Gradle 8.0 / AGP 8.1 |
| **UI** | OpenJFX 17.0.11 (FXML) | AndroidX AppCompat, Material, View Binding, LiveData |
| **Bluetooth** | BlueCove 2.1.1 (JSR-82 / SPP + SDP) | `android.bluetooth` RFCOMM APIs |
| **QR & Camera** | Sarxos Webcam 0.3.12 + ZXing 3.4.1 | JourneyApps ZXing Embedded 4.3.0 + ZXing 3.4.1 |
| **Storage** | SQLite JDBC 3.44.0.0 | AndroidX Room 2.4.2 |

## Quick Setup

* **Windows:** Copy `app_icon.png` and `btshare.db` to `D:/` (received files save to `D:/BTShare/`). Open `Java/BTShare` in Apache NetBeans (JDK 17), link the bundled JARs in `Bluecove_Webcam_Zxing_SQLite/` and `JavaFX runtime/`, set VM args (`--module-path "<javafx-sdk>/lib" --add-modules javafx.base,javafx.controls,javafx.fxml,javafx.graphics`), and run `btshare.BluetoothJavaFXApplication`.
* **Android:** Open `Android/BTShare` in Android Studio (JDK 17) or run `./gradlew :app:assembleDebug` (`minSdk 27`, `targetSdk 33`; receiving requires Android 11+). Grant Bluetooth, Camera, and Storage permissions; received files save to `<External Storage>/BTShare/`.

## Known Limitations

* **Memory Cap:** Incoming files are reassembled in RAM using a 32-bit `byte[]` (< 2 GB practical limit); disk-backed streaming via `RandomAccessFile` is the planned fix.
* **Integrity & Resume:** Relies on OS Bluetooth bonding plus MAC filtering, with no per-file SHA-256 checksum or mid-transfer resume yet.
* **Portability:** Desktop paths are currently hardcoded to `D:/` and depend on Windows-specific BlueCove/JavaFX binaries.
