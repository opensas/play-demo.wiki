# Step 2 - working with models

_Purpose: show how to work with your favorite IDE, and JPA support in play._

Note: you can get the sources of this step with the following commands

```
cd ~/devel/apps
git clone git@github.com:opensas/play-demo.git
git checkout origin/02-working_with_models
```

***

## Configure the application to work with your favorite IDE

You can [configure your play app to work with eclipse](http://www.playframework.org/documentation/1.2.3/ide#eclipse). Just go to the app's root folder, and type

```
cd ~/devel/apps/play-demo
play eclipsify
```

This will generate the eclipse project, so just start Eclipse, select _File_, _Import_, _Existing Projects into Workspace_, and just point to your app's root directory.

> play framework also comes with an eclipse plugin, just copy it play's installation directory to eclipse dropins directory, like this:

```
cp <play dir>/support/eclipse/org.playframework.playclipse_0.7.0.jar <eclipse dir>/dropins/
```

> Accordingly you can issue _[play netbeansify](http://www.playframework.org/documentation/1.2.3/ide#netbeans)_ and _[play idealize](http://www.playframework.org/documentation/1.2.3/ide#intellij)_ to configure your app for netbeans and intelliJ respectively.


Now you can move on to [[Step 3 - populating data]]