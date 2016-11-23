# Save User Progress and Settings
GamifiveSDK allows you to save and load a JavaScript object in order to keep track of the player's progress or settings.
So for example if a user reach level 2 on desktop and after a while he plays on mobile, he will continue from level 2.

These objects are saved via an API to our backend and also on local. So if a save on server fails, the data it's saved on local and synchronized later. 

// define an object which holds the player's data`
```javascript
var playerProgress = { 
    level1: { 
        `unlocked: true, 
        `stars: 3`
    }, 
    level2: {
        unlocked: false, 
        stars: 0
    } 
};

GamifiveSDK.saveUserData(playerProgress); 
```

```javascript
// Retrieve it it's async
GamifiveSDK.loadUserData(function loadProgress(progress){
if(progress){
//unlock levels, apply settings or whatever
}
});
```

**WARNING: if you use GamifiveSDK.loadUserData like a synchronous function, a cached value will be returned. **