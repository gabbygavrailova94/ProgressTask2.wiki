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

Let’s review first the methods corresponding to events that fire on each request and they occur only under specific conditions, i.e. request/response related events. We will provide also a few examples for some of the requests.

**Application_BeginRequest**: fired each time a new request comes in. It's the first event fired for a request, which is often a page request (URL) that a user enters.
```
{
protected void Application_BeginRequest(Object sender, EventArgs e) 
 {
   Application.Lock();
   Application["appCtr"] = (int) Application["appCtr"] + 1;
   Application.UnLock(); 
 }
```

**Application_EndRequest**: fired at the end of each request, just before the objects are released and reclaimed. It's a suitable point for cleanup code.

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
**Application_PostRequestHandlerExecute**: fired after HTTP handler has executed the request.

**Applcation_PreSendRequestHeaders**: fired before the ASP.NET page framework sends HTTP headers to a requesting client (browser).

**Application_PreSendContent**: fired before the ASP.NET page framework sends content to a requesting client (browser).

**Application_AcquireRequestState**: this method is fired just before session-specific information is retrieved for the client and used to populate the session collection.

**Application_ReleaseRequestState**: this method is fired when the session-specific information is about to be serialized from the Session collection so that it's available for the next request.

**Application_ResolveRequestCache**: fired when the ASP.NET page framework completes an authorization request. It allows caching modules to serve the request from the cache, thus bypassing handler execution.

**Application_UpdateRequestCache**: fired before the information is added to output cache of the page.

**Application_AuthenticateRequest**: fired just before the user credentials are authenticated. You can specify your own authentication logic over here.

**Application_AuthorizeRequest**: fired on successful authentication of user’s credentials. You can use this method to give authorization rights to the user.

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

**Application_End**: fired when the last instance of an HttpApplication class is destroyed. It's fired only once during an application's lifetime.

**Session_Start**: fired when a new user visits the application Web site.

**Session_End**: this method is invoked whenever the user's session ends. A session ends when your code explicitly releases it or when it times out after there have been no more requests received within a given timeout period (typically 20 minutes).


# Additional code samples
The following code sample shows how we can use the events in the Global.asax file to store values in the Application state and then retrieve them when necessary. The program stores an Application and a Session counter in the Application state to determine the number of times the application has been accessed and the number of users currently accessing the application.
Listing 1
using System;
using System.ComponentModel;
using System.Web;
using System.Web.SessionState;
public class Global : HttpApplication 
{
 protected void Application_Start(Object sender, EventArgs e) 
 {
    Application["appCtr"] = 0;
    Application["noOfUsers"] = 0;
 }
 
 
 protected void Session_Start(Object sender, EventArgs e) 
 {
  Application.Lock();
  Application["noOfUsers"] = (int) Application["noOfUsers"] + 1;
  Application.UnLock(); 
 }
 // Code for other handlers
}
After storing the values in the Application state, they can be retrieved using the statements given in the code sample below.
Listing 2
Response.Write("This application has been accessed "+Application["appCtr"] + " times");
Response.Write("There are "+ Application["noOfUsers"] + " users accessing this application");
