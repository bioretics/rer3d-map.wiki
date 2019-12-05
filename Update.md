To update an existing **rer3d-map**:

* backup your files (ie. devserverconfig.json or wwwroot/config.json if you modified them);

* remove old release
```
pm2 delete rer3d-map
npm remove -g rer3d-map
```

* install new release
```
npm install -g rer3d-map
cd $(npm root -g)/rer3d-map
npm install
npm start
pm2 save
```
