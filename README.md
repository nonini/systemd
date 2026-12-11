nonini\\systemd
===============

systemd-related library. Currently: just a WatchDog notifier. WatchDog fires
automatically if required from the environment. You're responsible for calling
`setReady()` - and you might want to set Status and Reloading or error state.

Watchdog notifications will fire automagically based on whether `systemd` is
running your daemon or not. In case we cannot detect systemd through our
ENVironment, nothing happens - and the `notificationSocket()` factory method
will return `null`.

Usage
-----

```php
<?php

use nonini\systemd\systemd;
use React\EventLoop\Loop;

if ($notifier = systemd::notificationSocket()()) {
    $notifier->setReady('My process is ready');
    Loop::addTimer(10, function () use ($notifier) {
        $notifier->setStatus('Process status changed');
    });
}

Loop::run();
```

Changes
-------

### v0.6.0
* API changed

### v0.5.0
* moved to a new namespace

### v0.4.0
* added a missing property to fix deprecation notices with PHP 8.2

### v0.3.0
* Notification socket has been moved to a dedicated class

### v0.2.0

* Add `has/getInvocationId()
* Provide Getters for SocketPath and WatchdogInterval
* Immediately fire the first Watchdog notification
* Log eventual issues when sending Watchdog notifications
* Allow to extend Watchdog timeout (v236+)

### v0.1.0

* First release

