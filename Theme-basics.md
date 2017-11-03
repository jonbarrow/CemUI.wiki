## The files
Every needs to have 3 files minimum:
`index.html`,`thumbnail.jpg` and `config.json`

`index.html` contains all of your code for the theme, You can use this just like a normal html file. It can have `<link>` tags for css files, `<script>` tags for javascript files and everything else.

`thumbnail.jpg` must be a screenshot of your theme in action, this is used for displaying the theme in the theme selection menu.

`config.json` is a configuration file for your theme, it doesnt contain much. It has 3 keys: title, description and theme_color. The first 2 are self explainatory and theme_color is the color used in the theme selection menu. Here is an example:

```JSON
{
    "title": "Flux",
    "description": "System default",
    "theme_color": "#FF00CB"
}
```
## Making it functional
So now you have your theme in html and css, maybe a tiny bit of javascript animation. What now?

This is the moment to introduce you to ipc events. I will be going over the basics to make your theme actually work. A list of ipc events can be found [here](https://github.com/RedDuckss/CemUI/wiki/Events).

You can use send an event with this code:
```window.ipcRenderer.send('event_name', 'data')```
In this code the `'data'` is the data being sent to the code handling the themes.

you can receive an event with this code:
```window.ipcRenderer.on('event_name',function (event, data) {})```
In that code data is the data you are receiving from this event.
