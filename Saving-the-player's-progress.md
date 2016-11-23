GamifiveSDK allows you to save and load a JavaScript object in order to keep track of the player's progress or settings.
So for example if a user reach level 2 on desktop and after a while he plays on mobile, he will continue from level 2.

These objects are saved via an API to our backend, so you can save and retrieve the player's progress cross-browser or even cross-device.

// define an object which holds the player's data`
```javascript
`var playerProgress = { `
    `level1: { `
        `unlocked: true, `
        `stars: 3`
    `}, `
    `level2: {`
        `unlocked: false, `
        `stars: 0`
    `} `
`};`

`// save the object`

GamifiveSDK.saveUserData(playerProgress); 
```

// Retrieve it it's async
```javascript
GamifiveSDK.loadUserData(function loadProgress(progress){
if(progress){
//unlock levels, apply settings or whatever
}
});
```

**WARNING: if you use GamifiveSDK.loadUserData like a synchronous function, a cached value will be returned. **