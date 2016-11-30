# Macaron
Package macaron is a high productive and modular web framework in Go. 

### Features
- Powerful routing with suburl
- Flexible routes combinations
- Allow to use in-memory template and static files
- Dynamically change template files at runtime
- Easy to plugin/unplugin features with modular design
- Unlimited nested group routers
- Better router layer and less reflection make faster speed

### Installation
Open up your command prompt and enter:
>go get gopkg.in/macaron.v1

We imported Macaron as following:

      import (
    	"gopkg.in/macaron.v1"
    	"gopkg.in/mgo.v2"
    	"net/http"
    	"fmt"
    	"io/ioutil"
    	"gopkg.in/mgo.v2/bson"
    	"encoding/base64"
    )

Here what we are doing is importing "gopkg.in/macaron.v1"

#### Why we chose Macaron:
We collectively chose to use the Macaron framework as it gave us all the basics needed to create a web app. This was very fortunate for us seeing as this is our first year learning the language. This was also the framework we used in class so we were eager to learn more about it. It also has some good example based documentation.
