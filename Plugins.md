# Plugins

_*Since*: v0.6.0_

Plugins are a simple system for calling native code from your
cross-platform [[kernel|Overview]]. An example of a plugin is the
`calatrava.alert()` function. This simple plugin takes a message as a
string and displays it using the native alert technology of each
platform.

Each plugin is implemented in four parts: a kernel part that is called
from your kernel code, and then an implementation for each of mobile
web, Android and iOS. On each platform, the native part must be
registered with Calatrava so that calls to it from the kernel code can
be routed correctly.

## Kernel

Example: `kernel/plugins/alert.coffee`

The kernel part *must* be implemented in a CoffeeScript file in the
`kernel/plugins` directory. This part of the implementation exposes
whatever interface you wish to make available to the rest of your
kernel. This will typically call the `calatrava.bridge.plugins.call()`
function to reach the native implementation. See [[Bridge-API]] for
the parameters to this function.

If your plugin takes callbacks to later be invoked from native code,
then you will need to use
`calatrava.bridge.plugins.rememberCallback()` to obtain a callback
handle. Pass this handle through to your native code in the args
object that you pass to `calatrava.bridge.plugins.call()`.

## Mobile Web

Example: `web/app/source/alert.web.coffee`

The Mobile Web part *must* be implemented in a CoffeeScript file in
the `web/app/source` directory. This part of the implementation is
just a function that takes two parameters.

1. `method`: String. The specific plugin method that has been
   called. This is entirely defined by the plugin, and could be
   ignored if a plugin only has one method.

2. `args`: Hash. Any additional parameters to pass from the kernel
   plugin. This is also entirely defined by the plugin.
   
To register a plugin with Calatrava, call
`calatrava.bridge.runtime.registerPlugin`, passing two arguments.

1. `pluginName`: String. The name of the plugin, must be the name used
   when calling the plugin using `calatrava.bridge.plugins.call()`.

2. `pluginImpl`: Function: The plugin function as described above.

If a callback handle has been passed to your web plugin
implementation, then you can invoke this callback from the web by
calling `calatrava.bridge.runtime.invokePluginCallback()`, the first
argument must be the callback handle. Pass any additional arguments as
the second parameter. For multiple arguments, pass an array or a hash.

## Android

Example: `droid/<app>/src/com/calatrava/bridge/AlertPlugin.java`

The Android part can be implemented in any Java class, but that class
must be annotated with `CalatravaPlugin` and the `name` must be set to
the same name as called with `calatrava.bridge.plugins.call()`. The
class *must* also implement the `RegisteredPlugin` interface, and
*must* provide a default constructor.

The `RegisteredPlugin` interface has only two methods to implement.

* `void setContext(PluginRegistry registry, Context ctxt)`: Called by
  the PluginRegistry after your plugin has been instantiated. First
  argument is a back reference to allow your plugin to install any
  commands (see below) and second is an Android Context to allow
  access to the Android infrastructure.

* `void call(String method, Map<String, Object> args)`: Called when a
  kernel plugin calls a native plugin. Passes the method and the hash
  as received from the kernel code.
  
To invoke callbacks from Android, call the method `invokeCallback()`
on the `PluginRegistry`. This takes the callback handle as the first
argument, and then an argument to pass to your kernel-side
implementation as any `Object`.

### Commands

As Android is a component-based design, most of the time to interact
with the UI, you need to work with the Activity that is currently
on-screen. As Calatrava Activities are quite simple (they're just UI,
not application components) this isn't really the best way of
structuring your application. To make this easier, Calatrava supports
commands.

Any plugin can call `PluginRegistry.pluginCommand(<plugin name>)` to
create a command, attach any extras &mdash; they're just Intents
&mdash; and then use the Context to broadcase this command across the
app.

The frontmost Calatrava Activity will always be listening for these
commands to come in, and will map the received command to an instance
of the `PluginCommand` interface. You install the instance by calling
`PluginRegistry.installCommand(pluginName, command)`. Typically, you'd
do this with an anonymous class. See `AlertPlugin.java` for an
example.

## iOS

Example: `ios/Pods/calatrava/calatrava-ios/Bridge/AlertPlugin.{m,h}`

The iOS part can be implemented in any Objective-C class that conforms
to the `RegisteredPlugin` protocol. To implement this protocol there
is only one method required.

* `- (id)pluginRegistry:(PluginRegistry *)prg call:(NSString *)method withArgs:(NSDictionary *)args`. This
  message is sent to your plugin instance when the plugin is called
  from the kernel.

To register a plugin, send
`registerPlugin:(id<RegisteredPlugin>)plugin named:(NSString *)name`
to the `[PluginRegistry sharedRegistry]`. Pass the instance of your
plugin class to this. You will need to do this registration quite
early in your application start-up.

The recommended location is in your application delegate, in the
method `application:DidFinishLaunchingWithOptions:` between the call
to `[KernelBridge startWith:]` and `[KernelBridge launch:]`.

To invoke callbacks from iOS, send the message
`-invokeCallback:(NSString *)callbackHandle with:(id)data`. To pass
multiple arguments, either pass an `NSArray` or an `NSDictionary`.