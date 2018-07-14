## Essentials:
> GLORP, ApplicationSecurity, Gettext, integrating with Java, UnifiedFFI, lambda in the cloud, remote access, monit/supervisord, CI/CD with Jenkins and Smalltalk CI, loading tons of dependencies, and how to write a CLI with a CommandLineHandler for solution management. - Phil Back, Discord #offtopic 2/12/18 1:17pm

- [Possible stacks e.g. monit, supervisord](http://forum.world.st/Ci-automated-deploy-of-seaside-to-Digital-Ocean-tp5076408.html)
- [Ramon Leon's Ubuntu Setup](http://onsmalltalk.com/scaling-seaside-redux-enter-the-penguin)
- [Discussion re Docker and other](http://forum.world.st/Microservices-using-Pharo-tp5080515.html)

## Bootstrap
- Standalone: As (hopefully by the time you read this) clarified [on the ML](http://forum.world.st/Bootstrap-project-for-Seaside-with-separated-Magritte-support-in-a-new-project-BootstrapMagritte-on-b-tp4735585.html), the canonical repo is now https://github.com/astares/Seaside-Bootstrap.
- [Willow](https://github.com/ba-st/Willow) has Bootstrap support built in

## Login
- [OpenID (by Philippe Marschall)](http://www.squeaksource.com/openid.html)
- [HPI Tutorial - "Tasks and Sessions"](http://www.hpi.uni-potsdam.de/hirschfeld/seaside/tutorial)
- [SmallReddit Example App by Ramon Leon](http://www.squeaksource.com/SmallReddit.html)
- https://github.com/seandenigris/TF-Login
- https://github.com/DuneSt/Heimdall

### Pattern [from Michael Gorsuch](http://forum.world.st/Login-process-tp92251p92254.html)
> I have been building my sites with a subclass of WATask as the root 
> component.  I implement the workflow in it's 'go' method. 
>
> The first task in my workflow is to build a new Welcome component 
> (subclass of WAComponent) and #call it. 
>
> The Welcome component has two child components that it displays during 
> #renderContentOn.  One child is the registration form, the other is 
> the login form.  When these components were initialized, I defined 
> onAnswer for each one, so that when they #answer, it sends it back to 
> Welcome, which will then #answer the original #call from my workflow. 
>
> Both of those subcomponents validate the input, and if all is well, 
> they #answer with a User object.  If something went wrong, the stuff 
> the message into an instance variable called 'errors' that is always 
> checked when the components are rendered. 
>
> When one of the forms suceeds, and the user object is sent back with 
> #answer, I then store it in my session (I subclassed WASession and 
> added an instance variable called 'user'). 

### Pier?
> Pier has a security system which is based upon an internal list, and 
> there is an extension to it that enables authentication from some 
> external table. (I think the package is called Pier-ExternalValidation)

## JS
- [Callbacks to seaside](http://smalltalkhub.com/#!/~JohanBrichau/SeasideGoogleMapsV3)

## Resources
- http://onsmalltalk.com/seaside
- http://onsmalltalk.com/using-magritte-with-seaside