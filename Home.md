Planned Features:
1. Songs CRUD
2. Comments CRUD
(Eventually)
3. Playlists CRUD

Shape of state:
>state: {
>>session: { 
>>>user: {
>>>>id
>>>>firstName
>>>>lastName
>>>>email
>>>>username
>>>>previewImage
>>>}
>>}
>>songs: {
>>>songId: {
>>>>songId
>>>>userId
>>>>albumId
>>>>title
>>>>description
>>>>audioUrl
>>>>createdAt
>>>>updatedAt
>>>>previewImage
>>>}
>>}
>>songQueue: {
>>>currentIndex
>>>queue: [song1, song2, ...]
>>}
>>comments: [
>>>{
>>>>commentId
>>>>userId
>>>>songId
>>>>commentBody
>>>>createdAt
>>>>updatedAt
>>>}
>>]
>}