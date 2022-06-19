During the course Progressive Web Apps, I was introduced to Service Workers. Service workers are a fundamental part of a PWA. They enable fast loading (regardless of the network), offline access, push notifications, and other capabilities. 

Service workers essentially act as proxy servers that sit between web applications, the browser, and the network (when available). They are intended, among other things, to enable the creation of effective offline experiences, intercept network requests and take appropriate action based on whether the network is available, and update assets residing on the server. 


<img width="800" alt="Service worker" src="https://web-dev.imgix.net/image/RK2djpBgopg9kzCyJbUSjhEGmnw1/iKWO7c2WNobLt30VZx9C.png?auto=format&w=1600">

A Service worker can be initialized as a JavaScript file in the root. In that file you initizlize the files you want to be available offline. For my Progressive Web Apps project, it were the follwing files: 
```javascript
const CORE_ASSETS = [
  '/offline',
  '/style/style.css',
  '/script/script.js',
  '/images/logo.png',
  '/images/icon-512.jpg',
  'manifest.json'
]
```
If the app is offline, the offline page gets rendered, because the offline page is saved in the service worker. Next to the offline page, the cache is also set in the Service worker. 

```javascript

self.addEventListener('install', event => {
  console.log('installing')

  event.waitUntil(
    caches.open(CORE_CACHE_VERSION).then(function(cache) {
      return cache.addAll(CORE_ASSETS).then(() => self.skipWaiting());
    })
  );
})

```

In the console, you can check if the Service working is working and which cache is stored. This is the cache for my Progressive Web Apps project: 

<img width="800" alt="Screenshot 2022-06-19 at 12 12 05" src="https://user-images.githubusercontent.com/15887761/174476103-0b64abf8-4685-4e06-aa92-652c90f5cfce.png">

<img width="800" alt="Screenshot 2022-06-19 at 12 14 11" src="https://user-images.githubusercontent.com/15887761/174476157-4dc6c91c-649e-40bf-88c2-b8d627d19e27.png">


### Conclusion
Service workers are really handy if it comes down to performance. The app will load instantly and if the app is offline, you'll be able to show an offline page or load a selection of pages which are useful.

### Sources
- [mdn](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)
- [Medium](https://medium.com/@rajat_m/what-are-service-workers-and-how-to-use-them-e993c1f497e6)