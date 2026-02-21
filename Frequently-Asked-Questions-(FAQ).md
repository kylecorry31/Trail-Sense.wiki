There is a Diagnostics tool in Trail Sense to detect common issues and offer solutions. You can access it via Trail Sense Settings > Diagnostics.

<details>
<summary>Should I rely on Trail Sense?</summary>

No. Trail Sense is a tool and you should have appropriate backups (just like any other tool). I'm the only developer and it is a hobby project (that I use), so I may get things wrong or it may have bugs. It is not a substitute for common sense or skills. Besides Trail Sense, your phone could break, run out of battery, or malfunction in some way that makes it unusable - so don't rely on a single device/tool (especially one as complex as a smartphone). 

</details>

<details>
<summary>How can I install Trail Sense?</summary>

There are 3 official sources for Trail Sense:
- GitHub (releases tab or Obtainium)
- Google Play Store
- F-Droid

You can find the links to these in the readme of this repository. GitHub is the preferred source since I have the most control over that and it receives the fastest updates, but all of them are valid.

If you download Trail Sense from somewhere else, then you are on your own and you should be aware that it may not work properly or contain malware.

</details>

<details>
<summary>Translations are missing or incorrect</summary>

Translations for Trail Sense are community sourced through [Weblate](https://hosted.weblate.org/projects/trail-sense/trail-sense-android), and I am unable to verify their accuracy (other than English and a very small amount of Spanish). Please use Weblate to add or fix translations. Alternatively, you can create an issue here / email me at trailsense@protonmail.com to provide the missing or corrected translation - or tell me to remove a translation so it can be re-translated by the community.

Use the following filter on Weblate to see which strings are in need of translation: state:\<translated

</details>

<details>
<summary>Trail Sense sends too many notifications</summary>

* All notifications from Trail Sense can be disabled/re-enabled under their respective settings
* Android requires background processes that access your location or use a sensor to send a notification (ex. Backtrack, weather monitor, and sunset alert). On most supported Android versions, you can disable the "Updates" notification channel to hide these notifications. (https://www.howtogeek.com/715614/what-are-android-notification-channels/)
* The processes that you may see notifications from frequently are Weather, Sunset Alert, Backtrack, and Pedometer. All of these processes can be disabled in Trail Sense settings.
  * Weather: On the Weather tool, turn off Weather Monitor or hide the "Weather Monitor" notification channel (Android's settings)
  * Backtrack: On the Paths tool, turn off Backtrack or hide the "Backtrack" notification channel (Android's settings)
  * Pedometer: On the Pedometer tool, turn off the Pedometer or disable the "Pedometer" notification channel (Android's settings)
  * Sunset Alert: Under "Astronomy" settings in Trail Sense, disable Sunset Alerts
</details>


<details>
<summary>Will there be an iOS version?</summary>

No - unfortunately I don't have a Mac or iPhone, and wouldn't be able to develop and test an iOS version.
</details>

<details>
<summary>Will Wear OS support be added?</summary>

I'm not sure how difficult it would be to port it to Wear OS (I imagine it would be a significant amount of work/or some features would be left out). But, unfortunately, I do not have a Wear OS device, so it is not feasible for me right now. If I ever get one in the future, I will consider adding support. Here's an issue to track it with some additional reasons: https://github.com/kylecorry31/Trail-Sense/issues/1467
</details>


<details>
<summary>Can I request a new feature?</summary>

  Of course! See the [Contributing section](#contributing) for more details - I will consider every feature request, and it will be more likely that your feature gets included if you provide some rational behind how it could benefit TS users in wilderness treks or survival situations. Even if your feature idea is beneficial to only a small percent of users, I may still include it (even if it is in an experimental tab, or unlockable through settings)

</details>

<details>
<summary>When can I expect new releases?</summary>

I try to create a release every month or two, but don't have a set release schedule. Translations through weblate get bundled into the main releases.

</details>

<details>
<summary>Why don't I see the weather tab?</summary>

In order to predict the weather, your device needs to have a barometer sensor. Not all devices have this, you can verify by using the Diagnostics tool.

</details>

<details>
<summary>The pressure graph isn't populating or is very jagged, how can I fix it?</summary>

This may indicate that readings are being missed due to battery restrictions. You may need to mark Trail Sense as exempt from battery optimizations: [how to make TS exempt](https://dontkillmyapp.com/)

</details>

<details>
<summary>Why does Trail Sense think a storm is approaching?</summary>

**Causes**
1. The pressure is falling rapidly, which is typically a sign of an approaching storm
2. Your altitude is changing quickly (ex. driving), which appears as a rapid pressure drop

**Possible solutions**
1. Try adjusting the forecast and storm sensitivity under Weather settings to make it less sensitive to pressure changes
2. Experiment with the "altitude outlier removal", "altitude smoothing", and "pressure smoothing" settings under the Barometer settings
3. Disable the weather monitor if you are travelling by car

</details>


<details>
<summary>The compass isn't working or is inaccurate</summary>

* Try restarting your device
* View the Diagnostics tool (Trail Sense Settings > Diagnostics) to see if it detects any issues. If your device is missing a magnetometer or accelerometer, the compass will be unavailable.
* Adjust the compass smoothing under Trail Sense Settings > Settings > Compass. Decrease it if the compass is unresponsive, increase it if the compass is jittering.
* Recalibrate the compass by rotating your device in all directions or in a figure-8 pattern
* If you are using True North, ensure your location is accurate (GPS settings) or you enter the correct declination for your location

</details>

<details>
<summary>The GPS isn't working or is inaccurate</summary>

1. Ensure you have a clear view of the sky
2. Open the Diagnostics tool to see if any GPS errors are detected. This will include a check for availability, permission, accuracy, and overrides.
3. If you choose not to grant the location permission, ensure the location override is properly set (Settings > Sensors > GPS > Location override).
4. Turn off the "require satellite fix" setting (Settings > Sensors > GPS > Require satellite fix).
5. Verify that high accuracy / precise location is enabled for Trail Sense. You can typically find this in your device's settings under location, privacy, or app settings.

</details>


<details>
<summary>The sunrise/sunset times are wrong</summary>

The astronomy tool needs to know your location to determine the correct times. Please see the FAQ for "The GPS isn't working or is inaccurate".
</details>

<details>
<summary>How can I report a bug?</summary>

Either create a new issue here or email me at trailsense@protonmail.com. Please include as much information as possible to help me reproduce the issue.

</details>

<details>
<summary>The tides are inaccurate</summary>

The tide tool is designed for you to enter tides from an official source. Do not rely on the estimated tides, as they may be inaccurate since tides are a very complex thing to predict without huge amounts of data.

</details>

<details>
<summary>I can't turn off the flashlight/white noise or they won't turn on</summary>

Please verify your notification settings for Trail Sense by long pressing the Trail Sense app icon, then opening App Settings, then opening Notifications. Ensure that Trail Sense has notifications enabled and that the Flashlight and White Noise channels are active.

</details>

<details>
<summary>Flashlight notifications don't go away instantly when I turn it off</summary>

Unfortunately, Android requires that notifications are present for certain services for at least 5 seconds, there is no way to get around this as it is a system "feature" On newer versions of Android, this problem may be resolved.

</details>

<details>
<summary>Why are Trail Sense's notifications grouped on Android 16?</summary>

Unfortunately Google decided that all notifications are grouped on Android 16 and there is no way for Trail Sense to opt-out. See https://github.com/kylecorry31/Trail-Sense/issues/2992 for details.
</details>

<details>
<summary>Why did Trail Sense 7.0.0's size increase by about 2MB over the previous version?</summary>

Trail Sense now ships with a low-resolution digital elevation model (DEM). This can be used as a replacement or compliment to the barometer or GPS elevation. There are several planned features which make use of this DEM. Shipping a low resolution version with Trail Sense aligns with my goal of having Trail Sense completely usable without the Internet. You can install a higher resolution DEM if you desire.
</details>

<details>
<summary>Does Trail Sense work on custom ROMS?</summary>

Trail Sense should work on most if not all custom ROMs. Due to the nature of custom ROM development, it may not be as stable and support may vary by manufacturer.

GrapheneOS is officially supported and has been confirmed to work well. If you see lag spikes while using the Navigation, Photo Maps, or Map tools you may want to consider disabling the "hardened memory allocator" under the system app info for Trail Sense. I'm looking to improve performance with the hardened memory allocator enabled.  
</details>

<details>
<summary>Why does the sensor quality say "Unknown"?</summary>

Some devices don't report sensor quality (more common with barometer / thermometer) and therefore Trail Sense shows "Unknown" rather than "Poor/Moderate/Good/Unavailable". If you are receiving a value from the sensor and it appears to be sufficiently accurate then you do not need to worry about having "Unknown" there.
</details>

<details>
<summary>Why aren't maps visible?</summary>

Trail Sense does not include built-in street maps, satellite imagery, or trail data. It does not download maps from the internet (or have internet access). To display a map background, you must import your own image using the Photo Maps tool. If you need live or preloaded street, satellite, or trail maps, use a dedicated mapping application instead.

See the user guides for Map, Photo Maps, Beacons, and Paths for more information.
</details>