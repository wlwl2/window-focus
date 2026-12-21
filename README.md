# window-focus

Shows a clear visual indicator (a border) on the part of the atom editor 
that is focused and allows git diff CSS to be seen clearly. 

10 lines of CSS. Customize `window-focus.less` as you like.

![Dark Theme](https://user-images.githubusercontent.com/11145398/72025138-25533900-32b2-11ea-97bd-399dd6d8c76c.gif)

Note that this is before Github integration was introduced but still gives you 
an idea of what happens.

## Features

### Allows the git diff CSS to be seen in the editor.

### Tries to not affect clientWidth, soft wrap & scrolling.

There are some bugs with the Atom editor itself: `src/text-editor-component.js`
and `src/text-editor.js`. So beware if soft wrap is turned on or if the CSS
borders interfere with scroll.

These methods in those files have bugs for scroll (position restoration on 
window reload?):

`src/text-editor-component.js`:

- flushPendingLogicalScrollPosition() & setScrollTopRow(row, scheduleUpdate)
- didUpdateStyles() & didResize()
- getScrollTopRow() & rowForPixelPosition(pixelPosition)
- didAttach()

`src/text-editor.js`:

- serialize() & deserialize(state, atomEnvironment)
- copy()

You might also want to deal with pane splitting in all directions to restore
the scroll position.

Atom also has a bug with alt-tab (.scroll-view?) on pane splits where many lines
in the bottom half are hidden when you switch back to the window. There is a 
5-line solution for this bug.

All of these bugs can be resolved cleanly.

## Change Log

- 20 Dec 2026
  - Now allows the git diff CSS to be seen.
  - No longer affects clientWidth, soft wrap & scrolling (at least as much 
    as before).

## Some Other Examples

This is outdated though and so is the first video, but it gives you an idea.

![Light Theme](https://user-images.githubusercontent.com/11145398/72025169-3dc35380-32b2-11ea-99fc-b89e4fb7befb.gif)