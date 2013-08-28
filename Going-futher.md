AutoMeasurement is a start but you'll certainly want to go further.

**To allow users to opt in/out**

There is a bindable class called AnalyticsUserOptions that can be bound to that automatically takes care of switching
AutoMeasurement on and off. See the OptionsFlyout in the Windows 8 sample application for an example of usage.

**To give a page a different name in analytics**

The default name for a page is the class name of the page with "Page" removed from the end. e.g. "TopNewsPage" would be tracked as "TopNews".

For a screen name that doesn't change based on data consider adding the AnalyticsScreenName attribute to the page class. e.g.

```
[AnalyticsScreenName("Top news")]
class TopNewsPage {
```

For screen names that change depending on the data the screen is displaying add ITrackOwnView to the Page class. This empty marker interface does not require you do anything but signals to AutoMeasurement that you will track the screen view yourself. To do that you would add a line of code to the LoadState method of your page once the data has been loaded, e.g.

`AutoMeasurement.Client.TrackAppView(item.Title);`

**For additional user events**

If you want to track when the video "Today's News" is played back:

`AutoMeasurement.Client.TrackEvent("Play", "Video", "Today's News");`

**For timing**

If you want to track how long something takes:

```
var timedActivity = new AutoTimedEventActivity("Loading", "Pictures");
// do something that takes time
AutoMeasurement.Client.Track(timedActivity);
```