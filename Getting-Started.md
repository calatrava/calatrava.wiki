# Dependencies

It should be as easy to get started with Calatrava as
possible. However, there are still a small number of dependencies that
need to be installed beforehand.

*Note*: Currently, Calatrava only supports development on Macs. this
 will probably always be the case for iOS apps, but there are plans to
 at least support Linux for Android and Mobile Web. Windows is a
 little further off. Pull requests welcomed.

1. [rvm](http://rvm.io). Calatrava projects are configured to use
   `rvm` by default. You could use Calatrava without it, but you will
   then need to make sure you have Ruby 1.9.3 installed however you
   prefer.
   
2. [bundler](http://gembundler.com/). Install in either your `rvm`
   global gemset, or wherever else makes sense for your setup.

3. Xcode. You'll have to get this from the Mac App Store. Once
   installed, make sure you download and install the command line
   tools, and make sure you run `xcode-select`. Calatrava doesn't
   actually directly use Xcode except when building iOS apps, so you
   can use it on a non-Mac as long as you don't run the iOS build
   targets.

4. Android SDK. I recommend installing using
   [homebrew](http://mxcl.github.com/homebrew/) if you're on a
   Mac. But however you get hold of it, the `android` command is
   expected to be on the path.

5. [Node.js](http://nodejs.org/). Only used to run tests, not part of
   any production code. Again, if you're on a Mac I recommend
   installing using homebrew.

# Setting Up

If you have never set up your Mac for Ruby development before, here are
a simple set of steps to get you up and running with all the required
pieces.

1. Open the App Store, and search for 'Xcode'. Download and install, it's free.

2. Launch Xcode and install any required System Components.

3. Xcode > Preferences&hellip; Choose the Downloads toolbar item, choose the
   Components tab. Make sure Command Line Tools are installed.

4. Launch Terminal.

5. Install `[rvm](http://rvm.io)`: `curl -L https://get.rvm.io | bash -s stable --ruby`

6. Install Ruby 1.9.3: `rvm install 1.9.3@p0`

7. Switch to using the RVM installed Ruby: `rvm use 1.9.3`

8. Install Bundler into the gemset for Ruby 1.9.3: `gem install bundler`

9. Install [Homebrew](http://mxcl.github.com/homebrew/): `ruby -e "$(curl -fsSkL raw.github.com/mxcl/homebrew/go)"`

10. Install [Node.js](http://nodejs.org/) using Homebrew: `brew install node`

11. Install the Android SDK using Homebrew: `brew install android`

These instructions assume you want to use Homebrew. If you have other ways you
like to set up your Mac for development, please go ahead. As long as you have these
dependencies installed, it doesn't really matter how they were installed.

# Getting Started

Once you have the dependenices installed, there are just six simple
steps to creating and building your first Calatrava cross-platform
mobile app.

1. Install the Calatrava gem: `gem install calatrava`

2. Create your Calatrava project: `calatrava create
   <project-name>`

3. `cd <project-name>`. If you're using `rvm` you will be prompted to
   trust a new `.rvmrc`.
   
4. `bundle install`

5. `rake bootstrap`

6. To build and run the Mobile Web app: `rake web:apache:start`

   Then browse to [`http://localhost:8888`](http://localhost:8888) in
   your favourite browser.

7. To build and install the Android app: `rake droid:deploy`

   You will need to have an Android emulator running, or a device
   connected.
   
8. To build and run the iOS app open the Xcode workspace in the `ios`
   directory, and then build and run the target named after your
   project.
