Welcome to the OctoPrint-IFTTT wiki!

## Getting started

Install via the bundled [Plugin Manager](https://github.com/foosel/OctoPrint/wiki/Plugin:-Plugin-Manager)
or manually using this URL:

    https://github.com/tjjfvi/OctoPrint-IFTTT/archive/master.zip


Go to [IFTTT](https://ifttt.com), sign-up, go to the [Webhooks service](https://ifttt.com/maker_webhooks), and click Connect. Then click on the settings button and look for the URL. The part after the `/use/` is your **makerkey**; you will use this a little bit later.

While we're at IFTTT, go to My Applets and click the New Applet button. For the trigger use Webhooks and enter `OctoPrint-PrintDone` in the Event Name field. The action can be anything you'd like; for right now, I'd recommend using Notifications (requires installing the IFTTT app) or SMS.

Once you have filled in the necessary information, go to OctoPrint > Settings > OctoPrint-IFTTT. Under the makerkeys field, paste (you guessed it!) your **makerkey**. Then you can either print a model and wait (not recommended) or upload an empty gcode file and "print" that (recommended). You should get a notification; if you don't, make sure you have done all the steps correctly and, if it still doesn't work, [submit an issue](https://github.com/tjjfvi/OctoPrint-IFTTT/issues/new).

## Customization

To customize things like the notification text, you can use **values**. Unfortunately, IFTTT currently only supports 3 values in it's Webhooks service. To customize the values that are sent, you can edit the values of the values field in the settings. To use a property of the payload, prefix the name with a dot (`.`), otherwise, to send a plain string, prefix it with nothing or a colon (`:`). To include a value in your Applet, either type `{{ValueN}}` or click the Add Ingredient button.

## Available Events

See [the docs](http://docs.octoprint.org/en/master/events/index.html#available-events) for available events and their payloads.