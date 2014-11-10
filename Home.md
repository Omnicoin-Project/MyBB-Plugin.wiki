Welcome to the MyBB Omnicoin plugin wiki.
=========================================
This is the official documentation of the plugin.

This plugin was coded by [MeshCollider](http://www.hackforums.net/member.php?action=profile&uid=2015410) and [Abraham Lincoln](http://www.hackforums.net/member.php?action=profile&uid=1256441), with support and help from [Crypto™](http://hackforums.net/member.php?action=profile&uid=1088934), [.Matt](http://www.hackforums.net/member.php?action=profile&uid=1354902) and [Storm-](http://www.hackforums.net/member.php?action=profile&uid=2206336).

Copyright (c) 2014 by the Omnicoin Team. This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.


Installation
============
Simply upload omnicoin.php into the inc/plugins directory of your forum. Then open that admin control panel of the forum, navigate to the Plugins page, and "Install & Activate" the Omnicoin Plugin.


Screenshots
===========
Installation:<br />
<img src="http://i.imgur.com/5bmUZox.png" />

User CP "Edit Profile" page:
<img src="http://i.imgur.com/KG6CIye.png" />

Adding an address takes place on the User CP Edit Profile page. Simply input your address, and sign the message provided with the private key of that address. Follow [this](https://github.com/Omnicoin-Project/Omnicoin/wiki/Signing-a-message-using-Omnicoin) tutorial on how to do that.

Example error message, using javascript alert(""):
<img src="http://i.imgur.com/WwapRLJ.png" />

Profile with address added:
<img src="http://i.imgur.com/bvhGQuq.png" />

If a profile does not have an address added, then the profile will not display the omnicoin address section or balance at all. The address is also shown on the Usercp homepage of the user.

Address history page:
<img src="http://i.imgur.com/iUsdqUb.png" />

The address history page checks to ensure that a user is logged in before viewing, otherwise it will display "You are not logged in". The URL of the page is "misc.php?action=omchistory&uid=1" but if uid is not provided, then the address history page will display the history for the currently logged in user.

When any address is clicked on, it will open https://omnicha.in/?address=ADDRESS to display information, balance and transactions for that address.

Address history page when no addresses are provided:
<img src="http://i.imgur.com/N2EzOCx.png" />

Post with address balance showing, and post when no address is added:
<img src="http://i.imgur.com/bfZpfXW.png" />

Omnicoin address search page:
<img src="http://i.imgur.com/vSBztF9.png" />

Omnicoin search results page:
<img src="http://i.imgur.com/JqEuWb3.png" />
The balances are updated no more than once per hour, to ensure the load is not too great.

**All inputs are properly sanitized against attacks such as SQL injection.**