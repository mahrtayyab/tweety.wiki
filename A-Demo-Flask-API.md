# A Demo Flask API

## Introduction
As all the objects are ``JSON serializable`` now , we can create an easy Flask API without calling any extra method for delivering the ``JSON`` response


* ### Import all the required stuff
```py
from flask import Flask, jsonify, request
from tweety.bot import Twitter
from tweety.exceptions_ import UserProtected
```

* ### Initialize Flask Object
```py
app = Flask("Twitter_APP")
```

* ### Define the Route
In this demo the route will accept a required ``user_id`` or ``username`` of the concerned user

```py
@app.get("/api/tweets/<string:user_id>")
def _tweets(user_id):
    try:
        tweets = Twitter(user_id).get_tweets()
        return jsonify(tweets)
    except UserProtected:
        return {"status": 403, "error": {"desc": f"User {user_id} is private/protected and can't be accessed without explicit permission"}}
```

* ### Accepting the Cursor 
Accepting the cursor in the URL is bit tricky , as the Twitter cursor contains the URL Safe characters , ``+`` , ``=`` , using the Flask ``.args()`` will remove those ``=`` or ``+`` and will make the cursor invalid.

In order to tackle this , we need a our own custom function to do so , like:
```py
def get_query_params(url):
    params = {}
    queries = f"{url.split('?')[-1]}&"
    order = ["=", "&"]
    current_order_key = 0
    key = ""
    string = ""
    for query in queries:
        if query != order[current_order_key]:
            if current_order_key == 0:
                key += query
            else:
                string += query
        else:
            if current_order_key == 0:
                params[key] = None
                current_order_key = 1
            else:
                params[key] = string
                current_order_key = 0
                string = ""
                key = ""

    return params
```

This function will return a dict object , yeah I know it is dirty but it works.

Now we can use it as:

```py
def get_query_params(url):
    params = {}
    queries = f"{url.split('?')[-1]}&"
    order = ["=", "&"]
    current_order_key = 0
    key = ""
    string = ""
    for query in queries:
        if query != order[current_order_key]:
            if current_order_key == 0:
                key += query
            else:
                string += query
        else:
            if current_order_key == 0:
                params[key] = None
                current_order_key = 1
            else:
                params[key] = string
                current_order_key = 0
                string = ""
                key = ""

    return params


@app.get("/api/tweets/<string:user_id>")
def _tweets(user_id):
    params = get_query_params(request.url)
    cursor = params.get("cursor")
    try:
        tweets = Twitter(user_id).get_tweets(cursor=cursor)
        return jsonify(tweets)
    except UserProtected:
        return {"status": 403, "error": {"desc": f"User {user_id} is private/protected and can't be accessed without explict permission"}}
```

* ## Full Code:
```py
from flask import Flask, jsonify, request
from tweety.bot import Twitter

from tweety.exceptions_ import UserProtected

app = Flask("Twitter_APP")


def get_query_params(url):
    params = {}
    queries = f"{url.split('?')[-1]}&"
    order = ["=", "&"]
    current_order_key = 0
    key = ""
    string = ""
    for query in queries:
        if query != order[current_order_key]:
            if current_order_key == 0:
                key += query
            else:
                string += query
        else:
            if current_order_key == 0:
                params[key] = None
                current_order_key = 1
            else:
                params[key] = string
                current_order_key = 0
                string = ""
                key = ""

    return params


@app.get("/api/tweets/<string:user_id>")
def _tweets(user_id):
    params = get_query_params(request.url)
    cursor = params.get("cursor")
    try:
        tweets = Twitter(user_id).get_tweets(cursor=cursor)
        return jsonify(tweets)
    except UserProtected:
        return {"status": 403, "error": {"desc": f"User {user_id} is private/protected and can't be accessed without explict permission"}}

app.run(host="0.0.0.0", port=8080)
```


