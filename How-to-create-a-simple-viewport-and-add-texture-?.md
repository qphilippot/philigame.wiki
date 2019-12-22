First we have to save our image in **AssetManager**

```
#!javascript
// src/app/assets.loader.js
module.exports = (GameDong) => {
    const AssetManager = GameDong.AssetManager;
    AssetManager.store('tile', require('@assets/tiles/tile.png'));
};
```
And place yout tile.png file into */assets/tiles* repository.

```
#!html

<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>MAP - Test</title>
    <style>
      .gd-viewport {
        background: red;
      }
    </style>
  </head>
  <body>
    <main id='gd-main-viewport'></main>
    <img id='test-id'>
    <script>
      var page = {};
        document.addEventListener('DOMContentLoaded', function() {
           
            page.viewport = new GameDong.ViewPort({
              container: 'gd-main-viewport'
            });

            
            page.gameElt = new GameDong.GameElement();
            window.tile = new Image();
            window.tile.src = GameDong.AssetManager.get('tile');
            window.tile.onload = () => {

              document.getElementById('test-id').src = GameDong.AssetManager.get('tile');
              page.gameElt.setTexture(window.tile);
              page.gameElt.setPosition({ x: 0, y: 0 });
              page.gameElt.setSize({ width: 10, height: 10 });
              page.gameElt.render(page.viewport.getContext());
              

              page.gameElt.setPosition({ x: 20, y: 20 });
              page.gameElt.render(page.viewport.getContext());
            }
        });
    </script>
  </body>
</html>

```