Place the shortcode **[getstorifyplugin_shortcode]** on the page where you want to display stories from getStorify.

## Configurations

Shortcode can be configured using different attributes.

### Fetch all stories owned by the user

Use the following shortcode to fetch all the stories created by the user.

```
[getstorifyplugin_shortcode]
```

Note! Stories that you have marked as PUBLISHED or added to a PUBLIC group will be shown.

## Fetch stories

Set the `view` attribute and to `STORY` in the shortcode and it will return all the stories created by the user.

```
[getstorifyplugin_shortcode view="STORY"]
```

## Fetch specific story by storyid owned by the user

Set the `storyid` attribute in the shortcode and it will fetch the specific story.

In the following example we are fetching story having id `gsStory1`.

```
[getstorifyplugin_shortcode storyid="gsStory1"]
```