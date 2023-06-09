## Overall Concept

Getting started with 8Vim can be tough at first. Check out this YouTube video of 8Pen (the forerunner of 8Vim) to see how it works. The layout of 8Vim is a little different, but the concept is the same: https://www.youtube.com/watch?v=q3OuCR0EpGo

## Sectors

Notice how the keyboard is divided into 4 sectors? If you tap once on a sector, these are the effects:

|    Sector     | Effect                                                                                                                       |
| :-----------: | :--------------------------------------------------------------------------------------------------------------------------- |
| Right Sector  | Backspace key                                                                                                                |
|  Left Sector  | Shortcut to the Number Pad                                                                                                   |
|  Top Sector   | Shift & Caps Lock key (Press once for Shift, Press twice for Caps Lock, and Press once more and everything is back to usual) |
| Bottom Sector | Enter key                                                                                                                    |

## Cursor Movements

If you move your finger from within the circle to any sector, the cursor will move one character in the direction of the sector. For example, if you swipe from the circle to the right sector and then raise your finger, the cursor will move to the right once. If you don't lift up your finger but instead keep pressing on the sector, the cursor will move as long as the sector is pressed.

## Selection

There is a selection mode built into the keyboard. If you move your finger from the right sector to the circle and hold, the cursor will start moving left while selecting everything in its path, until you lift your finger. Once you release, the selection mode keyboard will open and show different actions that can then be applied to your selection. 

> i.e.:
> 
> - `right`
> - `circle`
> - `hold`
> - `lift`

![selection](https://github.com/flide/8VIM/assets/25067710/c2b59716-48c1-47cd-bed6-681dbeef53a0)

## Paste Functionality

Moving your finger from the left sector to the circle centre will paste your clipboard content.

> i.e.:
>
> - `left`
> - `circle`
> - `lift`

![paste](https://github.com/flide/8VIM/assets/25067710/9fac3a92-8640-4fe0-8e81-6ad6b21e5c2e)

## Layers

8VIM supports up to 6 layers.

Every language has at least one layer, the default one.
Some languages can have multiple layers to handle specific characters like accents.

### Activation

To switch to layer selection do: `bottom` -> `circle`.

Then go back to `bottom` for the second layer. If you turn clockwise you change to the other layers.
Once you are happy with the layer go back to `circle` and select the character as usual.

### Capitalization by a full rotation

![layers-capitalization-rotation](https://github.com/flide/8VIM/assets/25067710/f766a8eb-b249-4a95-b200-9176bb0fe9bc)

### Capitalization using shift icon

![layers-capitalization-shift](https://github.com/flide/8VIM/assets/25067710/07e05bbf-6ffe-49ec-92f8-1bc5df2bb746)

## Emoji and extra characters

8VIM supports some emojis and extra characters built-in into the keyboard.

You will find the available emojis/characters.

Each emoji/characters have an uppercase counter part.
The upper case can be activated by clicking on the shift icon.

| Lower case | Upper case | Movements sequence                                                                                                                                                                                                                  |
| ---------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 😊          | 😁          | <ul><li>`left`</li><li>`bottom`</li><li>`right`</li><li>`lift`</li></ul>                                                                                                                                                            |
| 😉          | 🤣          | <ul><li>`left`</li><li>`bottom`</li><li>`right`</li><li>`bottom`</li><li>`lift`</ul>                                                                                                                                                |
| 😢          | 😭          | <ul><li>`left`</li><li>`top`</li><li>`right`</li><li>`lift`</ul>                                                                                                                                                                    |
| ❤          | 😍          | <ul><li>`bottom`</li><li>`left`</li><li>`top`</li><li>`circle`</li><li>`top`</li><li>`right`</li><li>`bottom`</li><li>`lift`</ul>                                                                                                   |
| 😘          | 🌹          | <ul><li>`bottom`</li><li>`left`</li><li>`top`</li><li>`circle`</li><li>`top`</li><li>`right`</li><li>`bottom`</li><li>`left`</li><li>`top`</li><li>`circle`</li><li>`top`</li><li>`right`</li><li>`bottom`</li><li>`lift`</li></ul> |
| 🤔          | 🙏          | <ul><li>`left`</li><li>`circle`</li><li>`top`</li><li>`circle`</li><li>`right`</li><li>`lift`</li></ul>                                                                                                                             |
| 👍          | 🎉          | <ul><li>`left`</li><li>`bottom`</li><li>`right`</li><li>`top`</li><li>`circle`</li><li>`top`</li><li>`lift`</li></ul>                                                                                                               |
| `(`        | `[`        | <ul><li>`top`</li><li>`left`</li><li>`bottom`</li><li>`lift`</li></ul>                                                                                                                                                              |
| `)`        | `]`        | <ul><li>`top`</li><li>`right`</li><li>`bottom`</li><li>`lift`</li></ul>                                                                                                                                                             |
| `{`        | `<`        | <ul><li>`top`</li><li>`left`</li><li>`circle`</li><li>`left`</li><li>`bottom`</li><li>`lift`</li></ul>                                                                                                                              |
| `}`        | `>`        | <ul><li>`top`</li><li>`right`</li><li>`circle`</li><li>`right`</li><li>`bottom`</li><li>`lift`</li></ul>                                                                                                                            |

![emojis](https://github.com/flide/8VIM/assets/25067710/b009f821-ebff-42f3-af5f-9c0ec967087d)
