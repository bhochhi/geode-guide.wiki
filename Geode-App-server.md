```sh
$ brew update && brew install apache-geode 
$ gfsh 
gfsh> start  locator
gfsh> start  server
gfsh> start pulse
gfsh> create region --name=hello --type=REPLICATE
```
- Checkout [branch](https://github.com/bhochhi/geode-guide/tree/geode-app-with-server) for detail information
- 


