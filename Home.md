Planned Features:
1. Songs CRUD
2. Comments CRUD
(Eventually)
3. Playlists CRUD

Shape of state:
`state: {   user: {      userId, firstName, lastName,      email,      username, userImage   }, userSongs{songId:{id, userId, albumId, title, description, audioUrl, createdAt, updatedAt, songImage}},  songQueue: [      {         songId, title, userId, albumId, description, createdAt, updatedAt        songImg,         audioUrl      }   ]`