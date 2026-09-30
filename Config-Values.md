# Spotify
## client_id and client_secret
first go to the [Spotify developer dashboard](https://developer.spotify.com/dashboard) and log in.  
<img width="708" height="294" alt="image" src="https://github.com/user-attachments/assets/141d8ff2-3cc6-4fef-9272-9d45e3a7de57" /> 




Then create an app. The name, description, and Website don't matter.    
**THE REDIRECT URL MUST BE http://127.0.0.1:8888/callback**  
<img width="698" height="299" alt="image" src="https://github.com/user-attachments/assets/81c88cef-fba1-427d-8dec-42de16410d40" />

  

Once you've created the app the app the client ID will be the first thing you see, and the client secret will need to be specifically viewed.  
<img width="688" height="237" alt="image" src="https://github.com/user-attachments/assets/064d1ee9-4025-4d14-99f6-d4c08bbde8fb" />

## playlist_id
Go to whatever playlist you want to sync, and hit share then copy link to playlist  

EX: https://open.spotify.com/playlist/7anFqGSKezWwjfFLQYhTUl?si=a390be48e59f4c59

The ID is the value between playlist/ and ?si so for this example it would be :

7anFqGSKezWwjfFLQYhTUl

# YouTube Music

## header_path

this value should be a path to a text file with your YouTube Music response header

first go to [YouTube Music](https://music.youtube.com) and open developer tools  
<img width="712" height="411" alt="image" src="https://github.com/user-attachments/assets/c163bd5f-ed71-4c7a-8d07-a137bc32bc9f" />


go to the network page and reload. Find a POST request and right click, copy value, then Copy Request Header  
<img width="710" height="420" alt="image" src="https://github.com/user-attachments/assets/32e63132-d060-4a37-a8a9-4ce88e3fa049" />





inside the directory with your compose file or main.py locate `./app`

create a text file inside named `header.txt`

then paste what you copied into that file

## playlist_id

similarly to spotify, find the link to the playlist and grab the ID from it

EX: https://music.youtube.com/playlist?list=PLEM7_Rr-sPaE

the id would be :

PLEM7_Rr-sPaE


