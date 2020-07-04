I want to build an API network client. Usually I start writing how I would like it to look:
```swift
let client = Client(baseURL: "http://jira.com/")
client.get("/tasks.json") { result in print(result) }
```

![client1.png](https://github.com/j4n0/networking/raw/master/wiki/client1.png)

I may have to authenticate with a header, so I’ll need to inject a session:

![client2.png](https://github.com/j4n0/networking/raw/master/wiki/client2.png)

I rather return a Decodable.

![client3.png](https://github.com/j4n0/networking/raw/master/wiki/client3.png)

So far I’m getting a path. In a real scenario I need all this:

- HTTP method
- path
- query parameters
- body

Too many parameters so I’ll encapsulate everything on a Resource object.

![client4.png](https://github.com/j4n0/networking/raw/master/wiki/client4.png)

There are many HTTP error codes but I only care about a few –actually more than these below, but you get the idea.

![client5.png](https://github.com/j4n0/networking/raw/master/wiki/client5.png)