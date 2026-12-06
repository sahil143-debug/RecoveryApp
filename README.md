# Data Recovery (Android starter)
Open in Android Studio, sync Gradle, run on a device (Android 8+).
Features: restore from system Trash, find WhatsApp local backups (copied, still encrypted), scan hidden .Trash folders.

WhatsApp restore: copy the msgstore-*.crypt14 file to
Android/media/com.whatsapp/WhatsApp/Databases/ as msgstore.db.crypt14, reinstall WhatsApp with the SAME phone number,
and choose Restore. The backup is not decrypted by this app.

Limits: permanently deleted files cannot be recovered without root and even then rarely (file-based encryption + TRIM).
Only use on your own device and data.
