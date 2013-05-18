CSharpAnalytics isn't your only option but we think it is the best. Here are the alternatives and how we stack up.

### Google Analytics clients

CSharpAnalytics is the only C#/.NET library to also support Google's new Measurement Protocol which has superior support for tracking application usage than the older Urchin (UTM) web-focused tracker. 

Product | Licence | Offline | Platforms | Customs | Devices |
--------|---------|---------|-----------|---------|---------|
[CSharpAnalytics](https://github.com/AttackPattern/CSharpAnalytics) | Apache 2 | Yes | .NET45, Win8 | Yes | Yes |
[GoogleAnalayticsTracker](https://github.com/maartenba/GoogleAnalyticsTracker)| Ms-PL | No| Win8, WP7, WP8 | Yes | No |
[Google Analytics for WinRT](http://w8ga.codeplex.com/) | MIT | No | Win8 | No | Yes |
[Microsoft Silverlight Analytics ](http://msaf.codeplex.com/) | Ms-PL | Yes | SL, WPF, WP7 | Yes | No |

### Other analytics options

If you're not sold on Google Analytics there are a variety alternatives out that might work for you.

#### [Piwik](http://piwik.org/)
Piwik aims to be an open-source alternative to Google Analytics.

* **+** Free and open source.
* **+** Clients for Ruby, Python, Java and .NET.
* **-** No client for iOS.
* **-** Clients are licensed with GPL v3 which means your product must also be GPL v3.
* **-** No Windows 8 specific helpers or assistance in tracking events.

#### [MarkedUp](https://markedup.com)
MarkedUp is a Windows 8 specific analytics service that is free for the first 1 million data points per month.

* **+** Clients for C# and JavaScript Windows 8 modern-style applications.
* **+** Logging for errors, warnings etc.
* **-** No clients for any other platforms.
* **-** Requires you manually track page navigation, wire up suspend/resume etc.

#### [Flurry Analytics](http://www.flurry.com/flurry-analytics.html)
Flurry Analytics is a very popular multi-platform app-specific analytics platform that is available for free.

* **+** Clients for WP8, iOS, Android, BlackBerry and Java.
* **+** Free to use.
* **+** Simple 1-line configuration to get started.
* **+** User demographic and device detail support.
* **-** No Windows 8 client.
* **-** No custom dimensions or metrics.

#### [SnowPlow](http://snowplowanalytics.com/)

* **+** Open source clients and servers.
* **-** No app clients, just web.
* **-** No real-time support.
* **-** Difficult to install/configure server.