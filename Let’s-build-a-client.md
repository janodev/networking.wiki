First, why build a client instead using Alamofire?

- You learn how to do it
- You avoid third party dependencies
- What you build is simple enough that you don’t need more features
- It’s not an application big enough that deserves a client built in the most efficient way. If you write something simple, it’s easy to understand for everyone involved, and you can focus your time on adding user visible features.

Creating frameworks is the source of many problems in applications. We create an abstraction and then twist it to handle additional cases, or we lack the time and knowledge to get it right. Then more developers come along, and they need to spend time learning something that was created in the first place to save time. Fortunately, networking in iOS has become simple enough that a client can be created with very little effort.

So let’s start building one. Usually I start by writing how I would like it to look when finished:
```swift
let client = Client(baseURL: "http://jira.com/")
client.get("/tasks.json") { result in print(result) }
```

![client1.png](https://github.com/janodev/networking/raw/main/wiki/client1.png)

I may have to authenticate with a header, so I’ll need to inject a session:

![client2.png](https://github.com/janodev/networking/raw/main/wiki/client2.png)

Today all APIs return JSON so I rather return a Decodable.

![client3.png](https://github.com/janodev/networking/raw/main/wiki/client3.png)

Small digression:
<blockquote>In the early 2000s the software industry made a living around XML based Web Services. It was heavy and sophisticated but very impractical. Solutions with a heavy cognitive load slow you down and create errors. It’s death by a thousand cuts, but nothing slap you in the face hard enough to notice. Whenever I see a heavy abstraction I remember JSON vs SOAP.</blockquote>

So far I’m GETting a path. In a real scenario I’ll need all this:

- body
- HTTP method
- path
- query parameters

Too many parameters so I’ll encapsulate everything on a Resource object.

![client4.png](https://github.com/janodev/networking/raw/main/wiki/client4.png)

There are many HTTP error codes but I only care about a few –actually more than these below, but you get the idea.

![client5.png](https://github.com/janodev/networking/raw/main/wiki/client5.png)

That’s basically it. Other things you can do:

- Conform Resource to ExpressibleByStringLiteral, so you can initialize with a string (e.g. "/tasks.json") for a simple case without parameters.
- Internationalize the errors in case you want to show them to the user
- Extend URLRequest so it can be build from a Resource
- Extend Array and Dictionary so they can be encoded to JSON. This is useful if you want to send a JSON body.
- Replace URLSession with a protocol so you can stub it. See [Session stub](https://github.com/j4n0/session).
- Provide a synchronous interface. Adding a semaphore per operation incurs a delay, but greatly simplifies composing operations without having to write completion closures. As long as you launch asynchronously, the UI will remain responsive. 