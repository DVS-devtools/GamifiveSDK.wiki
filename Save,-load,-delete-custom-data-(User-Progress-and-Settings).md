GamifiveSDK allows you to save and load a JavaScript object in order to keep track of the player's progress or settings.
So for example if a user reach level 2 on desktop and after a while he plays on mobile, he will continue from level 2.
These objects are saved via an API to our backend and also on local. So if a save on server fails, the data it's saved on local and synchronized later. 
**The implementation of these methods are not mandatory.** You can use or not it's up to you :)
**Please make sure this and others methods are not inside some kind of cycle.**

# Load the user data
```javascript
GamifiveSDK.init(<Object>);
GamifiveSDK.loadUserData(<Function>)  
```
Must be called **after** the init. The loadUserData loads data from local and from server and synchronized the data. The most recent data wins. Usually this function should be called at the beginning just one time.

# Save user data
When the user reach some point or if you want to store a preference like audio on|off you can call _saveUserData_.
_saveUserData_ will save data on server and on local.
You can call saveUserData before exit, or only at specific points in the game.

// define an object which holds the player's data`
```javascript
var playerProgress = { 
    level1: { 
        unlocked: true, 
        stars: 3
    }, 
    level2: {
        unlocked: false, 
        stars: 0
    },
    audio:false
};

GamifiveSDK.saveUserData(playerProgress); 
```

# Clear the user data
Clear user data deletes the data saved on local and on server. You should implement this function with a confimation dialog or somenthing like that or not implement it at all.
Normally you do not want to call this function. But the user may want some kind of reset.

```javascript
GamifiveSDK.clearUserData();
```