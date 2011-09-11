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

### Improving delete action, ajax call

We can make it even better by deleting the event via an ajax call. That is, instead of reloading the whole page, we will just call the delete action an then remove the row from the web page.

In list template we call a javascript function that will take care of the ajax call

```
[...]
            <td>${event.place}</td>
            <td>${event?.date?.format('dd-MM-yyyy HH:mm')}</td>
            <td><a href="javascript:del(${event.id})"><img src="@{'/public/images/delete.jpg'}" /></a></td>
        </tr>
[...]
```
and at the end of list.html we will add the function

```
[...]
<script>
    function del(id) {
        $.ajax( {
        	type: "DELETE",
        	url: '/event/' + id
        });
        $("#row_" + id).fadeOut(1000);
    }
</script>
```

You also have to specify the route in routes file, just add

```
[...]
DELETE  /event/{id}                             Application.delete
[...]
```

Go ahead and [try it](http://localhost:9000). If you use firebug or any other utility that shows you http messages, you'll see that a DELETE call is made to the /event/xx url.

But there's a problem with this approach. If we latter decide to change the url routing to, let's say, events/delete/{id}, we would manually look for the places where we used that url. Play gives us a solution for that with the [jsAction](http://www.playframework.org/documentation/latest/ajax#jsaction) tag, returns a JavaScript function which constructs a URL based on a server action and free variables. For more info check [here](http://www.playframework.org/documentation/latest/tags#jsaction).

Our function would be like this

```
[...]
<script>
    function del(id) {
    	var urlBuilder = #{jsAction @delete(':id') /}
    	var url = urlBuilder( { "id": id} );
        $.ajax( {
        	type: "DELETE",
        	url: url
        });
        $("#row_" + id).fadeOut(1000);
    }
</script>
```



Now you can move on to [[Step 6 - styling_form]]