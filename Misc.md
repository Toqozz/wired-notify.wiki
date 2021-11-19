# Misc

## Notification Tags
Notifications can be tagged to allow them to be easily replaced easily.  This is useful for doing something like a volume or brightness control notification.

This works by reading the `wired-tag` hint.  If two notifications have the same `wired-tag` and the same application name, then the notification will be replaced.  This behavior happens regardless of the `replacing_enabled` config option.

```sh
notify-send "Summary" "Body" --hint="string:wired-tag:tag_name"
notify-send "Summary" "A different body" --hint="string:wired-tag:tag_name"
```

## CLI
Wired has a CLI which you can use to manually trigger shortcuts and a few other things.
```sh
$ wired --help
Usage:	wired [options]
	IDX refers to the Nth most recent notification, unless it is prefixed
	by 'id', in which case it refers to a notification via its ID.
	E.g.: `wired --drop 0` vs `wired --drop id2589`

Options:
    -h, --help          print this help menu
    -d, --drop [latest|all|IDX]
                        drop/close a notification
    -a, --action [latest|IDX]:[default|1|2|3]
                        execute a notification's action
    -s, --show N        show the last N notifications
    -r, --run           run the wired daemon
```