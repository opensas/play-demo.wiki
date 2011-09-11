# Step 5 - actions

_Purpose: in this step we will develop add, update and delete actions._

```
cd ~/devel/apps
git clone git@github.com:opensas/play-demo.git
git checkout origin/05-actions
```

## Delete action

First we'll create an action that takes care of finding the desired event and delete it from the database.

controllers/Application.java

```
    public static void delete(Long id) {
    	Event event = Event.findById(id);
    	event.delete();
    	list();
    }
```

Then we'll add a link to the list template

views/Application/list.html

```
[...]
            <td>${event.place}</td>
            <td>${event?.date?.format('MM-dd-yyyy HH:mm')}</td>
            <td>#{a @delete(event.id)}<img src="@{'/public/images/delete.jpg'}" />#{/a}</td>
        </tr>
[...]
```

Now you can delete events.


Now you can move on to [[Step 6 - styling_form]]