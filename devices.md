
## Network Quality Device

![Network Quality Device Config](img/img_network_quality_device.png)

  The Network Quality Device presents a more structural method to track Network Quality Test results. It implements the 
  same tests as the Network Quality Report menu item, but retains the results within the device's custom states. The 
  options to configure the test are the same for both tools.

  * **Download** - Run a download test.
  * **Upload** - Run an upload test.
  * **Private Relay** - Use iCloud Private Relay.
  * **Sequential Tests** - Run tests sequentially instead of parallel upload/download.
  * **Verbose** - Verbose output.
  * **Verification** - Disable verification of the server identity via TLS.

  It may take some time for the results to appear in the Indigo events log. Report output depends on the options 
  selected. The resulting report is output to the device's states but confirmation is output to the Indigo Events log. 
  The following shows the state values using the default options.

> [!Important] The Network Quality Device does not run tests on its own. Device updates are achieved by executing a 
> Network Quality Device update action. See the next section for more information.

### Update Network Quality Device

![Network Quality Device States](img/img_network_quality_device_action.png)

In order to run a test using the Network Quality Device, you must run an update action. Select the device you want to 
update in the Actions configuration dialog. Then fire the action at your discretion (Schedule, Trigger, etc.) 
Alternatively, you can run tests on demand by using the Network Quality Report plugin menu item.

### Custom States

![Network Quality Device States](img/img_network_quality_device_states.png)

  The Network Quality device maintains 7 custom states.


From the man page:

* **base_rt** - The calculated idle latency of the test run (in milliseconds).
* **dl_throughput** - The measured downlink throughput (in bytes per second).
* **elapsed_time** - The time in seconds that it took to run the test.
* **end_date** - Time when test run was completed (in local time).
* **responsiveness** - The responsiveness score (in RPM)
* **start_date** - Time when test run was started (in local time).
* **ul_throughput** - The measured uplink throughput (in bytes per second).

The plugin doesn't include all the possible tests and information that can be achieved using the macOS networkQuality 
command line application. For more information about the possible tests and further details about the test results, 
open a macOS Terminal window and enter the command `man networkQuality`.
