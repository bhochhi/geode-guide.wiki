- Checkout  [branch](https://github.com/bhochhi/geode-guide/tree/geode-app-with-server) for demo details
- similar example at app without server, but just ClientRegionShortcut.PROXY makes key/value to be stored on server. 
- start Goode:
```sh
$ brew update && brew install apache-geode 
$ gfsh 
gfsh> start  locator
gfsh> start  server
gfsh> start pulse
gfsh> create region --name=hello --type=REPLICATE
```
- run the client app in the branch. :/>gradle clean build run
- 


