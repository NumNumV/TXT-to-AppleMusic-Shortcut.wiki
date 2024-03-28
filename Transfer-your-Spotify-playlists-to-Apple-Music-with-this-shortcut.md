# How to transfer your Spotify playlist to an Apple Music with this shortcut

- This shortcut can be used to transfer any kind of TXT file to Apple Music. 
- **Hey!** If you find a way to export your playlist in TXT with other services (like _Deezer, Soundcloud, Tidal..._), **it will also work !**

`ℹ️ This process requires Excel and some external tools. It could surely be optimized to be faster (if you find an easier way to filter and concatenate the CSV file).`\
`⚡️ However, it is FREE and UNLIMITED!`


## Tutorial: 

### Requirements: 
 - Spotify (free or premium account)
 - Exportify --> Website to export Spotify playlists into CSV
 - Editcsvonline --> Easy website to convert CSV into Excel row
 - Excel --> To merge CSV fields
 - TXT to AppleMusic shortcut --> Will create the new playlist into Apple Music 

### Step 1: Export Spotify playlist to CSV

1. Connect with your Spotify account on: https://exportify.net/#playlists
2. Select "Export" on your target playlist
<img width="600" src="https://github.com/NumNumV/TXT-to-AppleMusic-Shortcut/assets/75941535/15f56401-e2f8-48bb-ad52-7f69a2bbcad2">


### Step 2: Import CSV into editcsvonline

1. Open the website: https://www.editcsvonline.com
2. Import the downloaded file with the "Open" button
3. Copy the columns "Track Name" and "Artist Name(s)"
<img width="600" src="https://github.com/NumNumV/TXT-to-AppleMusic-Shortcut/assets/75941535/3f217830-95da-49a2-9fc7-a79d9e605c40">

### Step 3: Modify and merge columns in Excel

1. Paste the two columns into Excel
2. Remove columns headers (like the screenshot)
3. Select new column and type the formula : `=CONCAT(A1;" ";A2)`
4. Now you should have one column like this: `song_name artist`
ℹ️ Adding the song name and the artist will help the shortcut to find the good song on Apple Music

<img width="600" src="https://github.com/NumNumV/TXT-to-AppleMusic-Shortcut/assets/75941535/4aabfacd-143d-4b3a-ab0d-c8833b82472f">

### Step 4: Save to notepad or copy the Excel column
* Copy the column and paste to a Notepad, or keep it in clipboard
<img width="425" src="https://github.com/NumNumV/TXT-to-AppleMusic-Shortcut/assets/75941535/0e7b915e-29c5-4238-bd9b-9d4391996ec4">

### Step 5: Run the shortcut
* `Now you're ready to run the shortcut!` Please read the main tutorial: https://github.com/NumNumV/TXT-to-AppleMusic-Shortcut/wiki




