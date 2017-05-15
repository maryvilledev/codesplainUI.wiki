1. Install it
```sh
npm i -g source-map-explorer
```
Yarn:
```sh
yarn global add source-map-explorer
```

2. Make sure you've built your project; with Codesplain, that's
```sh
npm run build
```
Yarn:
```
yarn build
```

3. Go to the static js files; for Codesplain, that's
```sh
cd build/static/js
```

4. Run source-map-explorer on the bundled JS file and its map, like so:
```sh
source-map-explorer main.js main.js.map
```

5. Marvel at all of the unneccessary code in your bundle.

6. Make an alias so you don't have to type out source-map-explorer (I use `sme`)
