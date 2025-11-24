### Phase 1: The "Stress Test" (Do this now)

You need to confirm that your conflict resolution settings work before you actually have a conflict.

**The "Airplane Mode" Test:**

1.  **Open Obsidian on PC** and **Android**.
2.  **Turn on Airplane Mode** (or disable Wifi/Data) on your **Android** phone.
3.  **On PC:** Create a note called `ConflictTest.md`. Write: *"Line 1: PC was here."*
4.  **On Android:** Create the *same* note `ConflictTest.md`. Write: *"Line 1: Android was here."*
5.  **Re-enable Internet** on Android.
6.  **Watch what happens:**
      * **Success:** One version will "win" (based on your settings), and the other will likely be saved as a separate file (e.g., `ConflictTest.conflicted.md`) or merged if you enabled Git-like merging.
      * **Failure:** One version silently overwrites the other with no history, or the sync gets stuck.

*If this works, you can trust the system to handle real-world disconnects.*

-----

### Phase 2: The "Health Check" (How to monitor)

Since you are running this in a Homelab, you don't want to open Obsidian to check if the server is up. You can run these commands from your server terminal (or create a script/uptime monitor for them).

#### 1\. The "Is it alive?" Check

CouchDB 3.x has a dedicated endpoint that returns `{"status":"ok"}` if the database is running and healthy.

```bash
curl http://127.0.0.1:5984/_up
```

  * **Good Result:** `{"status":"ok"}`
  * **Bad Result:** `Connection refused` (Container is down) or `404`.

#### 2\. The "Am I still Admin?" Check

This confirms your user credentials and permissions are still valid and the `_users` database isn't corrupt.

```bash
curl -u admin:password http://127.0.0.1:5984/_/
```

*(Replace `admin:password` with your actual credentials).*

-----

### Phase 3: Long-Term Maintenance (Preventing "Database Bloat")

CouchDB is an "Append Only" database. When you delete a note in Obsidian, CouchDB doesn't delete the data immediately; it adds a new "revision" saying "this is deleted." Over months, your database file can grow huge even if you have few notes.

#### 1\. Database Compaction (Run Monthly)

You can force CouchDB to "Garbage Collect" old revisions to free up disk space. You can do this via `curl` without stopping the container:

```bash
# Compact the specific 'obsidian' database
curl -H "Content-Type: application/json" -X POST http://admin:password@127.0.0.1:5984/obsidian/_compact
```

#### 2\. The "Purge" (Inside Obsidian)

Every few months, check the LiveSync settings on your **PC**:

  * **Go to:** `LiveSync Settings` -\> `Maintenance` (The Wrench/Tools icon).
  * **Look for:** `Drop History` or `Rebuild Everything`.
  * **Action:** If you feel sync is getting sluggish, clicking **"Rebuild Everything"** is safe. It deletes the remote database and re-uploads your current fresh local copy, effectively "defragmenting" your entire sync history.

-----

### Phase 4: Backup Strategy (The "Oh No" Button)

Because this is a Docker volume, you can back it up easily.

**The Script:**
Create a simple cron job or script on your server to back up the `couchdb-data` folder.

```bash
# Simple backup command
tar -czvf /path/to/backups/couchdb-backup-$(date +%F).tar.gz ./couchdb-data
```

**Why this matters:** If your Docker container ever gets corrupted or you accidentally delete your entire vault, you can just stop the container, unzip this backup into the folder, and restart.

### Final "Peace of Mind" Checklist

1.  [ ] **Mobile Battery:** Did you set Obsidian to "Unrestricted" battery usage on Android? (Crucial).
2.  [ ] **Tailscale:** Is "Subnet Routes" or "MagicDNS" working so you don't have to toggle IPs if they change?
3.  [ ] **Status Icon:** In Obsidian, always glance at the bottom right `Sync` icon.
      * `Status: OK` = Good.
      * `Status: Waiting` = Normal (idle).
      * `Status: Retrying` = **Bad.** Check your Tailscale connection immediately.