# gloo_sample_code

Sample code for the gloo programming language.

See the gloo interpreter project here: [gloo](https://github.com/ecrane/gloo)


## Run

If you have gloo installed, you can run the examples like this:

```bash
gloo full/path/to/hello_world.gloo
```

If you set the "project_path" in the gloo config file, you can run the examples like this:

```bash
gloo hello_world
```

The .gloo extension is optional when using the project_path.


## Just Sample Code

The code in this repository is for demonstration purposes only.
As the gloo language is changing, some of the sample code might be out of date.
Use at your own risk.


## Suggested Order

 - Start with Verbs
   - show
   - put
   - tell
   - run
   - then others as needed
 - Explore Objects
   - object
   - string
   - container
   - array (lists, and the list messages it shares with container)
   - script
   - then others as needed
 - Use lang (gloo language) for gloo concepts and syntax
 - And once you have a sense of how gloo works, explore the more advanced features and core libraries
 - For a complete example, check out the contacts app in core_libraries/web/contacts
 - For desktop apps, see core_libraries/desktop, in this order. Each is a folder, run as an app: `gloo --app core_libraries/desktop/hello`
   - hello (the app and a timer, with no window)
   - hello_window
   - counter (panels, styles, menus and links)
   - reading_list (a table with a search box)
   - book_form (each kind of input)
   - picker_form (picking from a long list)
   - contacts (documents: open, edit and save)