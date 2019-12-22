As you know, you can programatically load images using AssetManager class like you see [here](https://bitbucket.org/gamedong/gamedong-engine/wiki/How%20to%20create%20a%20simple%20viewport%20and%20add%20texture%20%3F).

But if you have to load a lot of images, i could be very boring to store image one by one, and restart the dev-server after each add.

That's why we wrote an autoload system :


```bash
cd path/to/your/project
node ./scripts/tileset-loader.js path/to/your/tileset # default ./assets/tileset
```

will generate a file with all your **AssetManager.store** written yet under **./autoload/<tileset>.tileset.loader**


Now you only need to refresh autoload script using the following command

```bash
node ./scripts/refresh-autoload.js
```