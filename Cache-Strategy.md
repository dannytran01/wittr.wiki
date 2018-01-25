# Achieving Full Offline
* [Unobtrusive app updates](#unobstrucive_update)
    * [Simple Solution](#simple_update)
    * [Scalable Caching](#scalable_update)
* [Get user onto the latest version](#latest_ver)
* [Continually update cache of posts](#continual_update)
    * [Using IDB to store data](#idb_storage)
* [Cache photos](#cache_photo)
    * [Tactic to retrieve photo](#photo_tactic)
    * [How it works?](#internal_working)
* Cache avatars

### Side notes:
* Cache does not get updated until the next service worker is installed (close all tabs or force reload)

# <a name="unobstrucive_update"></a>Unobtrusive app updates
## <a name="simple_update"></a>Simple Solution
Given a service worker below, we update the private cache 'wittr-static-v1' to 'wittr-static-v2' MANUALLY resulting the code below. (We made a change in the public/scss/_theme.scss file so that the new cache from css/main.css will show up in 'wittr-static-v2'
```
self.addEventListener('install', function(event) {
  event.waitUntil(
    caches.open('wittr-static-v2').then(function(cache) {
      return cache.addAll([
        '/',
        'js/main.js',
        'css/main.css',
        'imgs/icon.png',
        'https://fonts.gstatic.com/s/roboto/v15/2UX7WLTfW3W8TclTUvlFyQ.woff',
        'https://fonts.gstatic.com/s/roboto/v15/d-6IYplOFocCacKzxwXSOD8E0i7KZn-EPnyo3HZu7kw.woff'
      ]);
    })
  );
});

//waits for service worker to activate then deletes the old cache
self.addEventListener('activate', function(event) {
  event.waitUntil(
      caches.delete('wittr-static-v1')
  );
});
```
## <a name="scalable_update"></a>Scalable Caching
**Problem**: The [simple solution](#simple_update) manually updates the version from '1' to '2'; however, a user may be using version '10' and we are currently on version '20'. This may cause the cache to **REMAIN** on the browser because we didn't delete the right version.  
**Solution**: We iterate through the cache keys using some sort of prefix so that all previous version are deleted
```
var staticCacheName = 'wittr-static-v3';

self.addEventListener('install', function(event) {
  event.waitUntil(
    //Use current based on some config
    caches.open(staticCacheName).then(function(cache) {
      return cache.addAll([
        '/',
        'js/main.js',
        'css/main.css',
        'imgs/icon.png',
        'https://fonts.gstatic.com/s/roboto/v15/2UX7WLTfW3W8TclTUvlFyQ.woff',
        'https://fonts.gstatic.com/s/roboto/v15/d-6IYplOFocCacKzxwXSOD8E0i7KZn-EPnyo3HZu7kw.woff'
      ]);
    })
  );
});

self.addEventListener('activate', function(event) {

    event.waitUntil(
        caches.keys().then(names => {
            return Promise.all(names.filter(name => {
                    //Delete 'wittr' unless it's the current 
                    return name.startsWith('wittr-') && name != staticCacheName;
                }).map(name => {
                    return caches.delete(name);
                })
            );
        })
    );
});
```

### Optimal solution
**Cache Age** A resource has a set age, if the age is not zero, and updates are fetch from the HTTP cache (another private cache) - changes made from the web server won't be pushed to your browser unless the HTTP cache is updated.

**In production system** versioning is best practice. Resources have a tag like "2fee7ea" and when update happens to something like the CSS file, the build script could update the staticCacheName seen on [scalable caching](#scalable_update).
* Version number of staticCacheName can also reflect on the things that it caches using the short-git-hash variable like 
```
var staticCacheName = 'wittr-static-8fe4b8f'
```
So if one resource changes, the staticCacheName version changes alongside. This is great because css/main-2fee7ea.css can change and other/old resources like 'js/main-a4929ce.js' can remain the same, and when the service worker updates to the newest version based on staticCacheName, the other/old resources stays put, and only the css is updated.

# <a name="latest_ver"></a>Get user onto the latest version
**Problem:** Desire to get user into latest version, but user may not take forever to exit the old service worker  
**Solution:** While retaining an unobtrusive update, a notification is optimal to allow user to signal to their app that they are ready for a change. We do it with three steps
1. In the controller, the page needs to tell the **newly installed** service worker to take over when the newest service worker is installed and waiting. This is done by sending a postMessage from worker.installing
2. The service worker needs to have an event listener to listen for 'message'. these messages will be objects which one can specific check using 'event.data.obj' then call skipWaiting();
3. Back to the controller, the new service worker has skipped waiting, and is installed, but changes won't take place until a page reload, so the reload is called next on the page
```
//The first part... service worker is being called in from 'reg.installing'
IndexController.prototype._updateReady = function(worker) {
  var toast = this._toastsView.show("New version available", {
    buttons: ['refresh', 'dismiss']
  });

  toast.answer.then(function(answer) {
    if (answer != 'refresh') return;
    // TODO: 1st the page need to tell the service worker to skipWaiting
      console.log("Sending message!");
      worker.postMessage({message: "skipWaiting"});
  });
};

//Second part: sw listen for the "message" event, and call
// skipWaiting if you get the appropriate message

self.addEventListener('message', event => {

    console.log("Listening to message: " + event.data.message);
   if(event.data.message == 'skipWaiting'){
       console.log("Message is skip waiting!");
       self.skipWaiting();
   }
});

//Third part - the page listen for the controlling service worker changing
  // and reload the page
  navigator.serviceWorker.addEventListener('controllerchange', () => {
       console.log("Calling reload!");
       location.reload();
  });
```
See pull request: "Lesson 2.25 Triggering an update - Task update reload"

# <a name="continual_update"></a>Continually update cache of posts
When the web server is delivering data to our app, we continually store them to the browser database. This way we can tell the app to use those data first.

## <a name="idb_storage"></a>Using IDB to store data

Here the database is first opened to populate any cache data if they exist...GREAT for offline!
```
IndexController.prototype._showCachedMessages = function() {
  var indexController = this;

  return this._dbPromise.then(function(db) {
    if (!db || indexController._postsView.showingPosts()) return;

    var index = db.transaction('wittrs')
      .objectStore('wittrs').index('by-date');

    return index.getAll().then(function(messages) {
      indexController._postsView.addPosts(messages.reverse());
    });
  });
};
```
If it's not off line, this will be ran, and we will get our data from the socket and then we can update our cache while populating the new data to the UI
```
IndexController.prototype._onSocketMessage = function(data) {
  var messages = JSON.parse(data);

  this._dbPromise.then(function(db) {
    if (!db) return;

    var tx = db.transaction('wittrs', 'readwrite');
    var store = tx.objectStore('wittrs');
    messages.forEach(function(message) {
      store.put(message);
    });

    return store.openCursor(null, 'prev');
    // TODO: keep the newest 30 entries in 'wittrs',
    // but delete the rest.
    //
    // Hint: you can use .openCursor(null, 'prev') to
    // open a cursor that goes through an index/store
    // backwards.
  }).then(function(cursor) {
    if(!cursor) return;
    return cursor.advance(30);
  }).then(function deleteItems(cursor){
    if(!cursor) return;
    cursor.delete();
    return cursor.continue().then(deleteItems);
  });

  this._postsView.addPosts(messages);
};
```
# <a name="cache_photo"></a>Cache photos

## <a name="photo_tactic"></a>Tactic to retrieve photo
**Two methods:**
1. Using IDB 
    1. Problem is that it's slow, need to convert to a blob
    1. Also, need to convert it into an image then add it to the page
    1. Have to wait for the whole thing before it's displayed
2. Using cache
    1. Don't need to wait for the whole thing
    2. Faster render, and memory efficient due to streaming

## <a name="internal_working"></a>How it works?
1. Browser makes the request to the SW
1. It goes to the HTTP cache then the internet for the image
1. Response is sent to both the browser and the cache
1. Photos should live between version of our apps

**Note: Using the response API, you can only read the 'response' once.**
```
response.json(); //it's read! original is gone now
response.blob(); //dne
event.respondWith(response); //dne too!!
```
Done because the response could be like a GB.

However, it's a problem for photos...see below
```
//Original design with the problem
event.respondWith(
   caches.open('wittr-contents-imgs').then(cache => {
      return fetch(request).then(response => {
         cache.put(request, response);  //It's used HERE! We put it in...it's gone
         return response;  //UH-OH can't use this AGAIN! 
      });
   });

//Correct design with the problem
event.respondWith(
   caches.open('wittr-contents-imgs').then(cache => {
      return fetch(request).then(response => {
         cache.put(request, response.clone());  //cool! we copied it!
         return response;  //this won't return an empty response
      });
   });
```