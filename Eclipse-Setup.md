Using the clojure plugin [counter clockwise](http://code.google.com/p/counterclockwise/) for the [eclipse](http://www.eclipse.org/) IDE, has now become the recommended approach for newcomers to develop in clojure.

## Installing Eclipse

Linux:

for debian, `sudo apt-get install eclipse`

Windows:

[Download and extract eclipse for your architecture.](http://www.eclipse.org/downloads/)

Mac:

TODO

## Running Eclipse for first time

You'll need to define a workspace for your first use. I recommend defining a separate one for clojure than one you use for all other projects. To interface with dj, I recommend setting it to `~/dj/usr/workspace`.

## Installing counter clockwise plugin

Install software via "software update center"

1. Click `Help -> Install` new software...
2. Paste the counter clockwise URL "http://ccw.cgrand.net/updatesite/" into the "Work with:" textbox
3. Check the counter clockwise plugin
4. Make sure "Contact all update sites during ..." is checked.
5. Click next, click next, accept the license, and finally click finish.
6. If it asks to install unsigned content, click yes.
7. Click restart now
8. Click `Window -> Reset Perspective`
9. Click `Window -> Open Perspective -> Java`. Note: a perspective is a predefined layout of views, suitable for a particular type of development.

## Additional Configuration

1. Open preferences. For Linux/Windows, click `Windows -> Preferences`. For Mac, do something else.
2. Expand the clojure tree, click editor, check "start editors in strict/paredit mode"
3. Click `Apply` and click `OK`.

## Creating an example new project

This will need to be updated to be more dj friendly. For now this will do.

1. Click `Window -> Open Perspective -> Java`.
2. Click `File -> New -> Leiningen Project`
3. Define a project name, click `Finish`.
4. In a separate terminal, run dj-repl and note the port number that is printed.
5. Click `Window -> Connect to REPL`. Copy paste the port number into port and click `OK`.
6. I recommend closing the Welcome tab, and dragging the REPL tag on the right to the bottom panel.

You can start editing the source files located in the tree in the Package Explorer.

I also recommend clicking the `Clojure` menu and reading all the operations you can do.

You can evaluate forms in the editor with:

Windows: `Ctrl`+`Enter`

Mac: `Cmd`+`Enter`

Note, however, that without selecting anything, you evaluate whatever top-level list form you are in.

So if `|` means thats where the cursor is,

```clojure
(defn myfunc [x y]
  (+ |3 3))
```

activating evaluation will evaluate the whole `(defn ...)` form.

If you want to evaluate a specific component, atom, vector or map, you need to select the region, then evaluate.

## Resources

http://code.google.com/p/counterclockwise/

[Keyboard shortcuts](http://code.google.com/p/counterclockwise/wiki/EditorKeyBindingsFeatures) (Really useful)