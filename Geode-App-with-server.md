- Checkout  [branch](https://github.com/bhochhi/geode-guide/tree/geode-app-with-server) for demo details
- This app is similar example to the one without server, but just ClientRegionShortcut.PROXY makes key/value to be stored on server. 
- start Geode:
```sh
$ brew update && brew install apache-geode 
$ gfsh 
gfsh> start  locator
gfsh> start  server
gfsh> start pulse
gfsh> create region --name=hello --type=REPLICATE
```

- [X] Task 1: create region and put some values to server . 
- [X] Task 2: Query the region in server and print the values . 
- [X] Task 3: Query the region by key (conditional)

- run the client app in the branch. :/>gradle clean build run
- finally shutdown the server:
gfsh> shutdown --include-locators=true



https://geode.apache.org/docs/guide/15/getting_started/15_minute_quickstart_gfsh.html

