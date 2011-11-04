# Step 12.5 - deploy to openshift

_Purpose: in this step we will see how to deploy you app to openshift, redhat's cloud computing platform._

```
cd ~/devel/apps
git clone git://github.com/opensas/play-demo.git
cd play-demo
git checkout origin/12.5-deploy_to_openshift
```

## Creating an account at openshift

Creating an account at heroku is really easy. Go to 
[openshift express homepage](https://openshift.redhat.com/app/express#) and click on [signup](https://openshift.redhat.com/app/user/new/express) to create a new account, enter a valid email address and just follow the instructions you'll receive by mail.

## Installing openshift client tools

Before installing openshift client tools, you'll have to install git and ruby gems. On a debian based linux distribution is as easy as

```
sudo apt-get install ruby rubygems ruby-dev
```

and then

```
sudo gem install rhc
```

On some distributions the gem installation directory is not automatically added to the path. Find the location of your gems with `gem environment` and add it to you system's PATH environment variable. For more details have a look at [this stack overflow question](http://stackoverflow.com/questions/909673/gems-and-ubuntu-9-04) and [this thread](https://www.redhat.com/openshift/forums/express/installing-client-tools) at openshift's forum.

> If you get the error `invalid date format in specification` you'll have to edit json\_pure gem's specification file and enter a date like _2011-09-18_. Check [this openshift thread](https://www.redhat.com/openshift/forums/express/error-installing-client-tools-invalid-date-format-in-jsonpure) for more info.

Follow [these instructions](https://www.redhat.com/openshift/kb/kb-e1000/installing-openshift-express-client-tools-on-non-rpm-based-systems) to add openshift tools on windows, mac or linux. You can also see [this video](https://openshift.redhat.com/app/express#).

### Creating a domain for your applications

Before actually deplying any app to openshift, you should first create a domain, which will appear in the URL of your apps according to the following scheme:

```
http://<application name>-<domain-name>.rhcloud.com
```

So create a domain with the following command:

```
rhc-create-domain -n my_domain -l my_mail@mail.com -p my_password
```

> Here you will have to enter the mail ans password you used to register your account at aopenshift, not your email's password.

Openshift will then create a pair of private and public keys as libra_id_rsa and libra_id_rsa.pub at you .ssh directory. It will ask you for a password to access the private key.

```
Generating OpenShift Express ssh key to /home/sas/.ssh/libra_id_rsa
Generating public/private rsa key pair.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/sas/.ssh/libra_id_rsa.
Your public key has been saved in /home/sas/.ssh/libra_id_rsa.pub.
The key fingerprint is:
26:86:45:1d:7e:01:81:bd:ac:b6:77:52:0e:0d:1d:23 sas@sas-box
The key's randomart image is:
+--[ RSA 2048]----+
|      .+++.      |
|     ...E o.     |
|      ...+.o     |
|     o  +..      |
|    . o.So       |
|     .oo. o      |
|     . . +       |
|      . o o      |
|       . o       |
+-----------------+
Contacting https://openshift.redhat.com
Creation successful
```

You can go to [openshift's console](https://openshift.redhat.com/app/dashboard) to see your newly created domain.

### Creating your first openshift app

Create a directory like ~/devel/apps/openshift and issue the following command:

```
rhc-create-app -l my_mail@mail.com -p my_password -t jbossas-7.0 -a playdemo
```

Here we are creating an jboss application named _playdemo_.

> We will be asked for our private key password. 

You can go to [https://openshift.redhat.com/app/dashboard](https://openshift.redhat.com/app/dashboard) to see your brand new app. You can even see it running at [http://playdemo-playdemo.rhcloud.com/](http://playdemo-playdemo.rhcloud.com/). Openshift has also created and cloned a git repository for us. 

### Deploying your first play app to openshift

Deploying a play app to openshift, it's just a matter of generating the exploded war folder and then push it
to openshift repo.

So first of all we are going to get rid of several files we want need.

Go to the newly created repo and run:

```
cd ~/devel/apps/openshift/playdemo
rm -fr pom.xml src
git add -A
git commit -m "get rid of needless files"
git push origin
```

Now we'll just create a dummy application with

```
cd ~/devel/apps
play new openshift-test
```

edit app/views/Application/index.html file and replace the _welcome_ tag with something like _Hello from openshift_.

and issue the following command to generate the war exploded folder to our openshift app's git repo. (adjust folder name accordingly)

```
cd ~/devel/apps/
play war openshift-test -o openshift/playdemo/deployments/ROOT.war
```

Lastly, create a ROOT.wat.dodeploy file to tell jboss to go ahead and deploy our app

```
touch openshift/playdemo/deployments/ROOT.war.dodeploy
```

> Evertime you want to force a new deploy, you'll just have to update the contents of the _dodeploy_ and issue a push.

Create the file deployments/ROOT.war/WEB-INF/jboss-web.xml with the following content

```
<jboss-web>
 <class-loading java2classloadingcompliance="false">
 <loader-repository>
 com.example:archive=unique-archive-name
 <loader-repository-config>java2ParentDelegation=false</loader-repository-config>
 </loader-repository>
</class-loading>
</jboss-web>
```

> This file tells jboss to _isolate_ our app from the rest, in order to avoid version mismatches between applications libraries. For more infor check the [deployment section](http://www.playframework.org/documentation/1.2.3/deployment#Deploying) on play documentation.

> If you get the error _Failed to process phase PARSE of deployment "ROOT.war"_, you have to delete the netty library with the following comand `rm deployments/ROOT.war/WEB-INF/lib/netty-3.2.4.Final.jar`. For more info on this subject check [this ticket](https://play.lighthouseapp.com/projects/57987/tickets/1173-play-war-doesnt-deploy-on-jboss-as-702) from lighthouse.

And in once again, add and commit all the changes before pushing to our origin repo.

```
cd ~/devel/apps/openshift/playdemo
git add -A
git commit -m "our first play app on openshift"
git push origin
```

> In order to check the logs and see what's goins on in our server on red hat's cloud, open another terminal and issue the following command `rhc-tail-files -l login -p password -a playdemo`.

The first time it will take quite some time to complete the deploy, because git is pushing all play libraries, but further deploys will just push the modified files so it will be much faster.




git push heroku master
```

And that's it, now your application is up and running in heroku.

## More info at

http://devcenter.heroku.com/articles/play

http://toolbelt.herokuapp.com/linux/readme

http://www.jamesward.com/2011/08/29/getting-started-with-play-framework-on-heroku

***

Now we are going to [[Step 14 - deploy to gae]].