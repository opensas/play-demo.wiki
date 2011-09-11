# Step 3 - populating data

_Purpose: show how differents way to add data to your models when developing applications. This section covers play's integrated db manager, working with crud module and loading data using fixtures._

Note: you can get the sources of this step with the following commands

```
cd ~/devel/apps
git clone git@github.com:opensas/play-demo.git
git checkout origin/03-populating_data
```

## Populate data using play's integrated db manager

Open up another browser and navigate to [http://localhost:9000/@db](http://localhost:9000/@db).

Enter _jdbc:h2:mem:play_ for _URL JDBC_, _sa_ for user name and leave the password empty.

You can execute sql statements to query and update the data in the in-memory H2 database. Enter the following commands to create a couple of events:

```
insert into eventtype( name ) values ( 'presentation' );
insert into eventtype( name ) values ( 'workshop' );
select * from eventtype;

insert into event( name, type_id, place, date ) values ( 'first event', 1, 'first event''s place', '2011-08-24 10:30:00' );
insert into event( name, type_id, place, date ) values ( 'scond event', 2, 'second event''s place', '2011-08-25 14:30:00' );
select * from event;
```

then hit ctrl-enter to execute

no go back to [localhost:9000](http://localhost:9000), hit refresh and you'll see the two events

## Query and update data using crud module

Edit the cond/dependencies.yml file

```
# Application dependencies

require:
    - play -> crud
```

then stop the application, and from the command line type

```
~/devel/apps/play-demo$ play deps
~        _            _ 
~  _ __ | | __ _ _  _| |
~ | '_ \| |/ _' | || |_|
~ |  __/|_|\____|\__ (_)
~ |_|            |__/   
~
~ play! 1.2.3, http://www.playframework.org
~
~ Resolving dependencies using /home/sas/Dropbox/Public/devel/play/apps/play-demo/conf/dependencies.yml,
~
~
~ Installing resolved dependencies,
~
~ 	modules/crud -> /home/sas/devel/opt/play-1.2.3/modules/crud
~
~ Done!

```

run _play eclipsify_ again in order to include the new module in the eclipse project

> Pay attention to play's warning: _However, it's often better to delete and re-import the project into your workspace since eclipse keeps dirty caches..._

After running eclipsify again, 

And now we'll create CRUD's controllers. By convention, CRUD's controllers will be named just like the models it relates to, with an "s".

app/controllers/Events.java
```
package controllers;

import play.mvc.*;

public class Events extends CRUD {

}
```

app/controllers/EventTypes.java
```
package controllers;

import play.mvc.*;

public class EventTypes extends CRUD {

}
```


Everything seems to work, but we have no data. Go to [[Step 3 - populating data]] to see how we can add some events to our database.