# Flickr Album API Call
Getting albums of photos with descriptions requires three flickr Api call in this order: photosets.getList -> photosets.getPhotos -> photos.getInfo.

Photosets.getList returns an array of all the albums that details the id and title of album.
Photosets.getPhotos returns 