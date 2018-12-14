List of milestones and commitment for delivery at certain dates:

## 2019/03/31 (Release alpha version)

At the stage we try to keep it simple and not invest much time in functionalities that are not crucial for the task that Basic RUM solves.

### User Management

For the alpha version we will have basic authentication implementation that will have exactly one master user that will have access to complete Basic RUM interface.

### Waterfall diagrams

There will be very simple waterfall diagram that represents start time and duration. We will not show redirect, connection, ssl handshake and time to first byte. In another iteration we can extend it and show more information but so far we will keep it as it is because we want to keep less data in our DB.

### Device, browser and OS recognition/icons/filters

In our beacons we also save the User Agent string and from this string we can extract information about device, browser and OS. We can sore this data in our database and later use it for visualization in Basic RUM user interface. We can display this information in similar way how Matomo does it.

### UI Digram Generator

We need to enable the user to be able to choose different options from Basic RUM UI and visualize performance metrics and decorate them in different ways. User should be able also fo filter by browser, device and OS and compare different periods. There also will be UI visualization/decoration options like checkboxes for showing median, distribution, time buckets, time range and so on.

### [Boomerang Agent Builder](https://github.com/basicrum/backoffice/issues/2)

Simple user interface that allows Basic RUM admin to create compilation of Boomerang JS + Plugins. There will be a input field where the admin can specify and configure endpoint used by Boomerang JS to send beacon data. In order to honor Boomerang JS developers we will show links for Boomerang JS documentation. We also will have page that generates JS recipe for including Boomerang JS.