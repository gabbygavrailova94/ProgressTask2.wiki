# Overview

The Global.asax file, also known as the ASP.NET application file, is an optional file that contains code for responding to application-level and session-level events raised by ASP.NET or by HTTP modules, such as the application starts, a session ending, an application error occurs, etc. At run time, this file is parsed and compiled into a dynamically generated .NET Framework class derived from the HttpApplication base class. 

This file resides in the root directory of an ASP.NET-based application and is the ASP.NET counterpart of the Global.asa of ASP. 

This Wiki provides an overview of the Global.asax file, the events stored in this file and how we can perform application-wide tasks with the help of this file.

# Role of global asax file in .net applications

The root directory of a web application has a special significance and certain content can be present on in that folder. The Global.asax file is used in ASP.NET to specify the global objects and the application and the session-level events that would be used by the application, is one of the files that can be added in that folder. 

The Global.asax file is parsed and dynamically compiled by ASP.NET into a .NET Framework class the first time any resource or URL within its application namespace is activated or requested. Whenever the application is requested for the first time, the Global.asax file is parsed and compiled to a class that extends the HttpApplication class and assigns an instance which will process that request. That instance is responsible for managing the entire lifetime of the request it is assigned to and the instance can only be reused after the request has been completed when it is returned to the pool. The instance members in Global.asax cannot be used for sharing data across requests but a static member can be. Global.asax can contain the event handlers of HttpApplication object and some other important methods which would execute at various points in a web application. Using this file, you can define event handlers with application-wide or session-wide scope.

You can also define ‘objects’ with application-wide or session-wide scope in the Global.asax file. These events and objects declared in the Global.asax are applied to all resources in that web application.

Note that the Global.asax file does not need recompilation if no changes have been made to it. There can be only one Global.asax file per application and it should be located in the application's root directory only.

# How to create global asax file
You can use it by by choosing Add > New Item > Global Application Class in Visual Studio. 
Select Website >>Add New Item (or Project >> Add New Item if you're using the Visual Studio web project model) and choose the Global Application Class template.

After you have added the global.asax file, you will find that Visual Studio has added Application Event handlers:
```
<%@ Application Language="C#" %>
<script runat="server">
    void Application_Start(object sender, EventArgs e)
    {
        // Code that runs on application startup
    }
    void Application_End(object sender, EventArgs e)
    {
        //  Code that runs on application shutdown
    }
    void Application_Error(object sender, EventArgs e)
    {
        // Code that runs when an unhandled error occurs
    }
    void Session_Start(object sender, EventArgs e)
    {
        // Code that runs when a new session is started
    }
    void Session_End(object sender, EventArgs e)
    {
        // Code that runs when a session ends.
        // Note: The Session_End event is raised only when the sessionstate mode
        // is set to InProc in the Web.config file. If session mode is set to StateServer
        // or SQLServer, the event is not raised.
    }
</script>
```
Global.asax file aren't attached in the same way as the event handlers for ordinary control events. Way to attach them is to use the recognized method name, i.e. for event handler Application_OnEndRequest(), ASP.NET automatically calls this method when the HttpApplication.EndRequest event occurs.

# Events

Global.asax can handle 2 types of applications events -  ones that get invoked on each request and the second set which does not get invoked on each request. 

## First type

Let’s review first the methods corresponding to events that fire on each request and they occur only under specific conditions, i.e. request/response related events. We will provide also a few examples for some of the requests.

**Application_BeginRequest**: fired each time a new request comes in. It's the first event fired for a request, which is often a page request (URL) that a user enters.

Example Application_BeginRequest: C#

```
internal protected void Application_BeginRequest(object sender, EventArgs e)
{
    // Get objects.
    HttpContext context = base.Context;
    HttpResponse response = context.Response;
    // Complete.
    base.CompleteRequest();
}
```
Example event handler: C#

```
internal unsafe protected void Application_BeginRequest(object sender, EventArgs e)
{
    // Get objects from ASP.NET runtime for request and response processing.
    // ... Use inline code and Type cache to get the worker to avoid method overhead.
    HttpContext context = base.Context;
    HttpResponse response = context.Response;
    HttpWorkerRequest worker = ((IServiceProvider)context).GetService(
        _workerType) as HttpWorkerRequest;
    string key = worker.GetRawUrl();
    /*
     *
     * Begin pasted code to perform lookup. [Inlined]
     *
     * */
    const int val = 352654597;
    int num = val;
    int num2 = val;
    fixed (char* str = key)
    {
        int* numPtr = (int*)str;
        for (int i = key.Length; i > 0; i -= 4)
        {
            num = (((num << 5) + num) + (num >> 27)) ^ numPtr[0];
            if (i <= 2)
            {
                break;
            }
            num2 = (((num2 << 5) + num2) + (num2 >> 27)) ^ numPtr[1];
            numPtr += 2;
        }
    }
    int pos = ((num + (num2 * 1566083941)) &
        int.MaxValue) % FixedStringDictionaryStatic._prime;
    // Search.
    for (int i = FixedStringDictionaryStatic._buckets[pos];
        i >= 0;
        i = FixedStringDictionaryStatic._nexts[i])
    {
        if (string.Equals(FixedStringDictionaryStatic._keys[i], key))
        {
            FixedStringDictionaryStatic._values[i].Render(worker, response);
            goto Complete;
        }
    }
    /*
     *
     * End pasted code that did lookup. [Inlined]
     * Go to was added and Render method added.
     *
     * */
    Fallback.Render();
Complete:
    // Set short local cache.
    // ... For all responses on the site.
    worker.SendKnownResponseHeader(
        HttpWorkerRequest.HeaderCacheControl,
        _cacheControl);
    // Complete.
    base.CompleteRequest();
}
```
_A warning_. This code won't compile because it has external dependencies. It shows how an Application_BeginRequest event handler can be used to process incoming requests over the network.

**Application_EndRequest**: fired at the end of each request, just before the objects are released and reclaimed. It's a suitable point for cleanup code.
ASP.NET program that uses Application_EndRequest

```
<%@ Application Language="C#" %>

<script runat="server">

    static List<string> _endList = new List<string>();

    void Application_BeginRequest(object sender, EventArgs e)
    {
        // Display the contents of our List.
        if (_endList.Count >= 1)
        {
            Response.Write("LAST END: " + _endList[_endList.Count - 1]);
            Response.Write(" END COUNT: " + _endList.Count);
        }
        // End this request.
        Response.End();
    }

    void Application_EndRequest(object sender, EventArgs e)
    {
        // Log end messages.
        _endList.Add("END: " + DateTime.Now);
    }

    void Application_Start(object sender, EventArgs e)
    {
        // Code that runs on application startup
    }

    void Application_End(object sender, EventArgs e)
    {
        // Code that runs on application shutdown
    }

    void Application_Error(object sender, EventArgs e)
    {
        // Code that runs when an unhandled error occurs
    }

    void Session_Start(object sender, EventArgs e)
    {
        // Code that runs when a new session is started
    }

    void Session_End(object sender, EventArgs e)
    {
        // Code that runs when a session ends.
        // Note: The Session_End event is raised only when the sessionstate mode
        // is set to InProc in the Web.config file. If session mode is set to StateServer
        // or SQLServer, the event is not raised.
    }

</script>
```

**Application_PreRequestHandlerExecute**: fired before the appropriate HTTP handler executes the request.

```
{
protected void Application_PreRequestHandlerExecute(object sender, EventArgs e)
{
    LogManager.Current.WriteEntry(new WebLogEntry()
    {
        ErrorLevel = ErrorLevels.Message,
        Message = "PreRequestHandlerExecute"
    });
}
```
The Application_Error event displays a simple message stating an error has occurred, therefore is always different. 

**Application_PostRequestHandlerExecute**: fired after HTTP handler has executed the request.

```
{
    void Application_PostRequestHandlerExecute(Object sender, EventArgs e)
}
```

**Applcation_PreSendRequestHeaders**: fired before the ASP.NET page framework sends HTTP headers to a requesting client (browser).

```
{
protected void Application_PreSendRequestHeaders(object sender, EventArgs e)
}
```

**Application_PreSendContent**: fired before the ASP.NET page framework sends content to a requesting client (browser).

**Application_AcquireRequestState**: this method is fired just before session-specific information is retrieved for the client and used to populate the session collection.

```
{
void Application_AcquireRequestState(Object sender, EventArgs e)
}
```

**Application_ReleaseRequestState**: this method is fired when the session-specific information is about to be serialized from the Session collection so that it's available for the next request.

**Application_ResolveRequestCache**: fired when the ASP.NET page framework completes an authorization request. It allows caching modules to serve the request from the cache, thus bypassing handler execution.

**Application_UpdateRequestCache**: fired before the information is added to output cache of the page.

**Application_AuthenticateRequest**: fired just before the user credentials are authenticated. You can specify your own authentication logic over here.

**Application_AuthorizeRequest**: fired on successful authentication of user’s credentials. You can use this method to give authorization rights to the user.

## Second type

The second type of events are the ones that don't get fired with every request. You can see them listed below.

**Application_Init**: fired when an application initializes or is first called. It's invoked for all HttpApplication object instances.

**Application_Disposed**: fired just before an application is destroyed. This is the ideal location for cleaning up previously used resources.

**Application_Error**: fired when an unhandled exception is encountered within the application.

```
{
protected void Application_Error(Object sender, EventArgs e)
{
    Response.Write("<font face=\"Tahoma\" size=\"2\" color=\"red\">");
    Response.Write("Oops! Looks like an error occurred!!<hr></font>");
    Response.Write("<font face=\"Arial\" size=\"2\">");
    Response.Write(Server.GetLastError().Message.ToString());
    Response.Write("<hr>" + Server.GetLastError().ToString());
    Server.ClearError();
}
```

**Application_Start**: fired when the first instance of the HttpApplication class is created. It allows you to create objects that are accessible by all HttpApplication instances.
```
{
 protected void Application_Start(Object sender, EventArgs e) 
 {
    Application["appCtr"] = 0;
    Application["noOfUsers"] = 0;
 }
}
```
**Application_End**: fired when the last instance of an HttpApplication class is destroyed. It's fired only once during an application's lifetime.

**Session_Start**: fired when a new user visits the application Web site.
```
 protected void Session_Start(Object sender, EventArgs e) 
 {
 
 }
```

**Session_End**: this method is invoked whenever the user's session ends. A session ends when your code explicitly releases it or when it times out after there have been no more requests received within a given timeout period (typically 20 minutes).

```
void Session_End(Object sender, EventArgs E) {
    // Clean up session resources
}
```

## More details for the events

During the lifetime of an application, ASP.NET maintains a pool of Global.asax derived HttpApplication instances. When the Global.asax file changes, the framework reboots the application and the Application_OnStart event is fired once again when the next request comes in. 

There are actually multiple instances of HttpApplication active at any given time depending on the load on the application and each instance processes requests on its own separate thread. 

The Application_ events that you see in global.asax are effectively shortcuts for HttpModules as they map the events in the HttpApplication object. The Application_ level events are easier to deal with than a module, since you can simply implement them without having to register a module in web.config. For relatively simple application level logic that doesn’t need to be reused elsewhere this is perfect. For example, in my apps I tend to put generic logging and error handler code here. Full HttpModules are useful for more complex operations that require isolation of code or for anything that needs to be reused in other ASP.NET applications.

Application_Start/_End/_EndSession are special cases. The Start and Stop methods are manually configured by ASP.NET because there are no matching events (they basically get fired off Init and Dispose) and the Session related events require a special event signature. They are forwarded as Application_ events because they are obviously quite useful and also correspond to Classic ASP events that were available.

Clearly there’s a lot more going on behind the scenes than just statically binding events when Application_ events are bound. The ASP.NET parser has to actively parse global class figure out which events are being referenced with this specialized magic string syntax and bind the events for you. This is happening, because ASP.NET is using Reflection on the global class to determine available Application_ methods and matching them to HttpApplication events. 

The key behavior is located in HttpApplicationFactor.ReflectOnApplicationType and specifically ReflectOnMethodInfoIfItLooksLikeEventHandler . The HttpApplicationFactory – as the name suggests – is responsible for feeding the HttpRuntime instance new instances of HttpApplication objects. It effectively instantiates the new instance and gets it ready for processing. The ReflectOnApplicationType() method is called from the HttpContext.CompileApplication() which in turn is part of the initial instance retrieval process of HttpContextFactory. If you look at the call tree in Reflector (using the Analyze feature) you can trace back the call sequence all the way to HttpRuntime.ProcessRequest:

![1111](https://user-images.githubusercontent.com/53536164/62317509-87f20e80-b4a2-11e9-993c-a44aaaa33312.png)

# Subscribe to Sitefinity events in Global.asax

Sitefintiy CMS is an ASP.NET WebApplication, so you can use the standard Global.asax file approach to work with application and session-level events raised by ASP.NET or HTTP modules. Generally, you do your event subscriptions in the Global.asax file using the system Application_Start method. This method is called when the first resource in an ASP.NET application is requested and can be used to perform startup tasks. Inside theApplication_Start method, you can hook up to the events, specific to the Sitefinity application lifecycle, for the purposes of your Following is an example demonstrating how to subscribe to the Sitefinity CMS Bootstrapper.Bootstrapped event that is explained in more details later in this section:

```
 
using System;
using Telerik.Sitefinity.Abstractions;



namespace SitefinityWebApp
{
   public class Global_Bootstrapper_Bootstrapped : System.Web.HttpApplication
   {
       protected void Application_Start(object sender, EventArgs e)
       {
           Bootstrapper.Bootstrapped += Bootstrapper_Bootstrapped;
       }



       private void Bootstrapper_Bootstrapped(object sender, EventArgs e)
       {
           //The Sitefinity application has initialized and is ready, but has not loaded for users yet.
           //You can execute your code here
       }
   }
}
```
# Subscribe to events using PreApplicationStartMethodAttribute class

Sitefinity CMS enables you to subscribe for events using the Application_Start method of the Global.asax file. If you have custom code in the Global.asax file and you do not want to edit the file, you can subscribe to events using the PreApplicationStartMethodAttribute class of the .NET framework. The class provides expanded support for application startup. 
First, you need to create a class that holds the subscription logic - the Subscriber class, for example. Next, you add the PreApplicationStartMethodAttribute class in the AssemblyInfo.cs file. Finally, from the AssemblyInfo.csfile, using the PreApplicationStartMethodAttribute class, you can initialize the Start()method of the Subscriberclass. The AssemblyInfo.cs file references an assembly to be linked to during compilation of a dynamic resource.

## Create the Subscriber class

The Subscriber class holds the subscription logic for a particular event, for example a Comment event (ICommentEvent).
1. In Visual Studio, open your Sitefinity CMS project.
2. In the context menu of the project, click Add » Class...
3. Name the class Subscriber.cs, for example.
4. Paste the following code:

```


using System;
using Telerik.Sitefinity.Abstractions;
using Telerik.Sitefinity.Data;
using Telerik.Sitefinity.Services;
using Telerik.Sitefinity.Services.Comments;



namespace SitefinityWebApp
{
   public class Subscriber
   {
       public void Start()
       {
           Bootstrapper.Bootstrapped += Bootstrapper_Bootstrapped;
       }



       private void Bootstrapper_Bootstrapped(object sender, EventArgs e)
       {
          EventHub.Subscribe<ICommentEvent>(evt => CommentsEventHandler(evt));
       }



       public static void CommentsEventHandler(ICommentEvent eventInfo)
       {
           var item = eventInfo.Item;
       }
   }
}
```
In the sample code above, upon application startup, the static method Start() will be called. You use the Bootstrapper class and add an event handler to the Bootstrapped event. Finally, using the Sitefinity CMS EventHub, subscribe for the ICommentEvent and pass the comment event handler that will be fired.

## Add the PreApplicationStartMethodAttribute class

To initialize the Start() method of the Subscriber class:
1. In Visual Studio, open your Sitefinity CMS project.
2. Expand the Properties folder and open the AssemblyInfo.cs file.
3. Add the following line:
[assembly: System.Web.PreApplicationStartMethodAttribute(typeof(SitefinityWebApp.Subscriber), "Start")]
4. Build the solution.
As a result, the Start() method of the Subscriber class is initialized upon application startup.





