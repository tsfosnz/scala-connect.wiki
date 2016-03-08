## What it is?

An web app, formally it's a website, I think, the website, is a point of user view, whatever the app is, they only see one page after another. Things changed recently years, when browser support more and more interactive feature, so it's possible to build full functional user interface just like desktop software at web page, or even better, e.g. MVVM framework. At that time, the website, wasn't only about page view, it's also about functionality just like a desktop software.

Another point of view is from server side, when we are thinking of the server side of the website, we always know its an application, whatever it's perl, PHP, java.., it works like to accept the request and then send back HTML mostly.

Just like any other desktop software (which is imperative), if the app is intended to provide the similar functionality, and that we can call it a web app. Or if it only provide some information in HTML/page, without enough interaction, I think it will be just a website, normally blog is a website, and CMS, or whatever, they are website.

## Architecture

To build a website, wasn't really a problem today, as there are lots different design pattern, and the most popular is MVC + Request/Response. Commonly a web server app, is just an application to handle request/response, so the simple framework is like request/response + route, and the URI is the route this time. 

- Request / Response - expressjs
- Route (Request / Response) - Santra
- MVC + Route - ... many

## Confusing Model

To be honest, the web framework very clear if we only have route (request / response), one route to handle one command, that's just like local operating system, when we run a command, we used name and parameter, it will give us something we need, even more, we can combine command together to do one job efficiently. 

When adding a view, it was ok too, even though view could be vary for one command..

When thinking about Model, that's a confusing part, usually we will use:

- Data source (database)
- Data source driver (pull & push data from data source)
- Data view (the view of data, should be used)
- Cache (to improve the performance)
- Data streaming

From the design point, how to design a clear module to pull & push data view from the data source? That's quite a question. It's clear that the relationship between command and view, is 1:N, and the relationship between view and data view, is N:M too, many view could use different data view from different data source, and then together, it output one consistency view for user. That clearly mean, some data view will be shared, and ``share`` is a confusing part. 

Most popular architecture today, all focus on how to share the service across application, SOA, service oriented design, service shared by other part of the system, it actually about ``share``, and Micro-Service, just another way to simplify the system design and ``share`` better. 

There are a few question about share code design?

- To share what? What to know, what will share?
- What the interface will be? NnnServ.getPostBy..., or NnnServ.get(command, ...)?
- Could ``share`` ``code`` more re-usable?
- Could ``share`` ``code`` more easier to change? 
- Should it map one data view to one view? /post/7 - comment + post - 
- Should it named "controller", "controller.action", "controller.action.view", "controller.action.view.dataview"? Then "service.nnnnn", then "model.nnnnn"?

Its all about the relationship between MVC, and ```share```...

If there is a graph, it will be more like what facebook said in its Flux documentation, the relationship quite complex, so eventually we will never know who (A) is providing service for whom (B), and when (B) is out, what about (A)? When (A) is out, what happen to (B)? 

## Share Reference

One solution to maintain the shared module and else module relationship, can be learned from GC.

GC used reference count to know which variable is used by who, and when the count == zero, it's knowing that this variable wasn't used anymore.

The shared module had the same characteristic, if there is a way to remember the reference count, then we will not have the same problem to maintain the shared module.

To do this, I think, by using annotation is required, even though I still don't know how yet.

```
@reference[module=B, function=C]
def A () {
   B.C..
} 

@reference[module=B, function=C]
def B () {

  B.C..
}

//@reference count = 2
module B {

def C () {}

}
```

- Load/Unload

There could be another Loader to manage the module/service/whatever, then if the service is required, it will be loaded to the system, and if it's not required, then we can just unload it. Also

- Check the reference, maintain it

The best for maintenance, is that we can check the reference of the module, so we know, where we used it, and how we used it, also if we found that the reference count = 0, we can just remove it, it means, that module wasn't necessary for elsewhere. 