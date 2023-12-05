1. Open XCode
2. Connect your phone
     1. Do the permissions song and dance, have your device ready for development 
3. Open the Window -> Devices and Simulators
4. Find your device
5. Locate `com.subconscious.Subconscious` in the "Installed Apps" list
6. Use the `...` menu to select `Download Container...`
7. Watch the selected download location for an `.xcappdata` file (which is just a `.zip`)
    1. I watched the filesize growing in finder, there is no other progress bar, make sure to wait until it stops

<img width="1360" alt="Screenshot 2023-12-06 at 8 37 54 am" src="https://github.com/subconsciousnetwork/subconscious/assets/5009316/4459f962-afb5-4568-a154-5cd642c148c6">

8. (optional) extract and verify that the DB files are present or right-click and "Show Package Contents"

SQLite is stored in `AppData/Library/Application Support/databate.sqlite`
RocksDB is stored in `AppData/Library/Application Support/sphere`
