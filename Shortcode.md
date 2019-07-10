Place the shortcode **[getstorifyplugin_shortcode]** on the page where you want to display stories from getStorify.

## Configurations

Shortcode can be configured using different attributes.

### Fetch all stories owned by the user

Use the following shortcode to fetch all the stories created by the user.

```
[getstorifyplugin_shortcode]
```

Note! Stories that you have marked as PUBLISHED or added to a PUBLIC group will be shown.

### Fetch stories

Set the `view` attribute to `STORY` in the shortcode and it will return all the stories created by the user.

```
[getstorifyplugin_shortcode view="STORY"]
```

### Fetch specific story by storyid owned by the user

Set the `storyid` attribute in the shortcode and it will fetch the specific story.

Example: Fetching story having id `gsStory1`.

```
[getstorifyplugin_shortcode storyid="gsStory1"]
```

### Fetch all stories of a particular group owned by the user

Set the `view` attribute to `GROUP` and `groupid` attribute to group id in the shortcode and it will fetch all the stories inside that group.

Example: Fetching stories of a group having id `gsGroup1`.

```
[getstorifyplugin_shortcode view="GROUP" groupid="gsGroup1"]
```

### Gallery - Stories

Set the `view` attribute to `GALLERY_MASONRY_STORIES` and `posttype` to `IMAGE` in the shortcode and it will fetch all the image posts of your stories and prepare a gallery for you.

Example: Creating IMAGE gallery

```
[getstorifyplugin_shortcode view="GALLERY_MASONRY_STORIES" posttype="IMAGE"]
```

### Gallery - Group Stories

Set the `view` attribute to `GALLERY_MASONRY_GROUP_STORIES`, `posttype` to `IMAGE` and `groupid` to the id of the group and it will create a gallery using images of stories that are shared in the given group.

```
[getstorifyplugin_shortcode view="GALLERY_MASONRY_GROUP_STORIES" posttype="IMAGE" groupid="gsGroup1"]
```

You will also find configurations on the **getStorify Pro Plugin Configurations** page on your WordPress website when you install this plugin and log in to your admin dashboard.
