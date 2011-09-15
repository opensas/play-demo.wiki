# Step 14 - deploy to gae

_Purpose: in this step we will see how to deploy you app to google's application engine cloud computing platform._

```
cd ~/devel/apps
git clone git@github.com:opensas/play-demo.git
git checkout origin/14-deploy_to_gae
```

## Create a gae application

Go to [https://appengine.google.com/](https://appengine.google.com/) (you wil obviously need a google account) and click in _create application_.

> You might be asked to enter a mobile number, in my case (Argentina) I had to enter _541122223333_, being 54 the argentina prefix, 11 the Buenos Aires prefix, and 2222333 the mobile number withour the leading 15.

Once you set up your app, download gae sdk 1.4 from [here](http://googleappengine.googlecode.com/files/appengine-java-sdk-1.4.0.zip).

Following our previous setup, unzip it to ~/devel/opt and create a symbolic link to it, like this

```
ln -s ~/devel/opt/appengine-java-sdk-1.4.0/ ~/devel/gae
```
> Take into account that gae needs a 1.6 java version.

Edit your dependencies file like this:

```
## Application dependencies

Gae doesn't get along too well with JPA

require:
    - play -> crud
    - play -> siena [2.0.0,)
    - play -> crudsiena [2.0.0,)
    - play -> gae 1.4
    - provided -> DateHelper 1.0 
repositories: 
    - provided: 
        type:       local 
        artifact:   "${application.path}/jar/[module]-[revision].jar" 
        contains: 
            - provided -> * 
```

And from the command line run:

```
play deps --forceCopy --sync
```

To tell play to install all the dependencies.

> The _--sync_ options deletes every file not recognized as a dependency, in our case it will remove the _crud_ module and replace it with _crudsiena_.



```

***

Now we are going to [[Step 15 - next steps]].