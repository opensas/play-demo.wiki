# Step 7 - ajaxed countdown

_Purpose: in this step we will add a count down, showing the time remaining for the next event. We will also show how to use your own libraries and how to make them get along with play's dependencies system._

```
cd ~/devel/apps
git clone git@github.com:opensas/play-demo.git
git checkout origin/07-ajaxed_countdown
```

## Create a utiliry library

From eclipse, create a new DateHelper utility class in the package lib.utils. This class will provide a method to establish the elapsed time between to dates.

lib.utils.DateHelper

```
package lib.utils;

import java.util.Date;

import org.joda.time.Period;

public class DateHelper {

	public static String dateDiff(final Date begin, final Date end)  {
		
		final Period p = new Period(begin.getTime(), end.getTime());
	
		String message =
			    addTime(p.getYears(), "year") +
			    addTime(p.getMonths(), "month") +
			    addTime(p.getDays() + (p.getWeeks()*7), "day") +
			    addTime(p.getHours(), "hour") +
			    addTime(p.getMinutes(), "minute") +
			    addTime(p.getSeconds(), "second");
		
		message = message.replaceAll(", $", "");
		
		return message;
	}

	private static String addTime(final Integer time, final String period, final String periods) {
		if (time==0) return "";
		return String.valueOf(time) + " " + (time==1 ? period : periods) + ", ";
	}
	private static String addTime(final Integer time, final String period) {
		return addTime(time, period, period + "s");
	}
	
	// non instantiable class
	private DateHelper() {
		throw new AssertionError();
	}
}
```

Export it as a jar file and save it to lib directory, and then remove it from the project.

Now exit eclipse, go to the app folder and from the command lne run

```
play eclipsify
```

Open eclipse and import once again the project, and now your utility class is available.




Our crud page form is ready, now you can move on to [[Step 7 - ajaxed_countdown]].