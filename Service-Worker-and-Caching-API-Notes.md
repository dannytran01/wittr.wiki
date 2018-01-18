Danny's side note in learning MD. Two spaces for new lines  
Indent == 4 spaces...more wtf  

1. [Service Worker API](#service_api)
   1. [Install Worker](#install_sw)
   1. [Activate Worker](#activate_sw)
   1. [Service Worker Life Cycle](#life_cycle_sw)
1. [Cache API](#cache_api)
   1. [Open Cache](#open_cache)
   2. [Add to Cache](#add_to_cache)
   3. [Get from Cache](#get_from_cache)
   4. [When to store](#when_to_store)
   5. [Delete Cache](#delete_cache)

# <a name="service_api"></a>Service Worker API

## <a name="install_sw"></a>Installing Service Worker
Allow service worker to do something like create a new cache when it's being installed
```
self.addEventListener('install', function(event) {
  event.waitUntil(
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
```

## <a name="activate_sw"></a>Activating Service Worker
Allow service worker to perform some task upon activation/replacing old service worker (e.g. like disabling an old cache)

```
self.addEventListener('activate', function(event){
});
```

## <a name="life_cycle_sw"></a>Service Worker Life Cycle
Upon service worker registration, you'll have access to the **registration object**
```
navigator.serviceWorker.register('/sw.js').then(reg => {
   //methods
   reg.unregister();
   reg.update();

   //properties
   reg.installing;
   reg.waiting;
   reg.active;

   //events 
   reg.addEventListener('updatefound', function(){
      //reg.installing has changed
   });
});
```
**Note:** Again, a service worker may be thrown away if the install fails

On service worker, you can check **states**  
```
var sw = reg.installing;
console.log(sw.state); //...logs "installing"
```
### State list
* installing
* installed
* activating
* activated //sw ready to receive fetch events
* redundant //sw is being superseded by another sw or fails to install
```
//Event is fired every time the state changes:
sw.addEventListener('statechange', () => {
   if(this.state == 'installed'){
      //do something when the update was successfully installed and ready
   }
});
```
### Service worker state in action
Point to "this" service worker - use this to tell the user when the service worker is ready
```
navigator.serviceWorker.controller

//Use boolean check to see if the page is using a service worker
if(!navigator.serviceWorker.controller){
}

//Check properties for status
if(reg.waiting){ //sw is already waiting
}

if(reg.installing){ //updated working is installing
}

//listen and tells user when update is found, tracks progress then wait for installed
reg.addEventListener('updatefound', () => {
   var sw = reg.installing;
   sw.addEventListener('statechange', () => {
      if(this.state == 'installed'){
         //update ready
      }
   });
});
```

### Skip waiting
Can call global service worker to skip waiting. The signal says that this sw shouldn't queue behind another sw.     
Commonly used in installed so that the newest one can take over immediately OR impl when user hits **refresh button**  
  
Need to first allow the page to send a message to the service worker using
```
//Page send message
reg.installing.postMessage({foo: 'bar'});

//service worker listen using
self.addEventListener('message', event => {
   //get data using - perfect for checking and calling self.skipWaiting() //self because it's global
   event.data
});

//page gets an event when "navigator.serviceWorker.controller" has changed - great for using this as a signal to reload page
navigator.serviceWorker.addEventListener('controllerchange' () => {
   //navigator.serviceWorker.controller HAS CHANGED
});
```

# <a name="cache-api"></a>Cache API

***
**Problem**: Load Web App without the network  
**Requirement**: A location to store resource (e.g. HTML, CSS, js, imgs...).

**Solution**: Cache API returns cache object from the global, and can be done without a network

## <a name="open_cache"></a>Open Cache
To open: use this to return a promise with a cache of that name  
```
caches.open('the-key').then(cache => 
    //do something`  
});
```
* If the browser hasn't opened that 'the-key' named cache before, it will create it and then return that cache
* Cache box will contain request and response pair from any secure origin

## <a name="add_to_cache"></a>Add to Cache
To add: use this map-like method:
```
cache.put(request, response);

cache.addAll([
   '/foo',
   '/bar'
]);
```
* First method, first param can be a request or a URL
* Can get all the URLS, **fetch **them, and put the request-response pairs into the cache
    * Is considered atomic (If any of these fail, none of the request-response pairs will be added)

## <a name="get_from_cache"></a>Get from Cache
```
caches.match(event.request).then(response => {
   if(response){
       return response;
   }
   else{
       return fetch(event.request);
   }
});
```
Pass in request or a URL to get a **promise** for a matching response if found or undefined otherwise. Can use a boolean check on the response and return another promise else like a fetch.

## <a name="when_to_store"></a>Storing in Cache
* When a browser runs the service worker for the first time, the **install event** happens
    * Service worker doesn't take over until the install is completed
    * Excellent opportunity to get every thing from the network and create a cache for them

Set up example within the service worker
```
self.addEventListener('install', function(event) {
   //signal the progress of the install, param is a promise, program notify install is complete when promise resolves
   event.waitUntil( 
   );
   //if promise fails, the service worker will be discarded
});
```

## <a name="delete_cache"></a>Deleting Cache
  
```
caches.delete(cacheName);
caches.key(); //returns get names of all caches
```

Both  methods return a promise.  
