# Misc

## Notification Tags
Notifications can be tagged to allow them to be easily replaced easily.  This is useful for doing something like a volume or brightness control notification.

This works by reading the `wired-tag` hint.  If two notifications have the same `wired-tag` and the same application name, then the notification will be replaced.  This behavior happens regardless of the `replacing_enabled` config option.

```sh
notify-send "Summary" "Body" --hint="string:wired-tag:tag_name"
notify-send "Summary" "A different body" --hint="string:wired-tag:tag_name"
```