### Themes

Leximaven has a theme system that is accessible through the configuration file setting `theme` and the `themes` directory. Theme files are in [noon](https://github.com/mosterkodi/noon) format and use dot notation to store the [chalk](https://github.com/chalk/chalk) styles.

When printing data to the console, themes follow this order: `prefix->label->suffix->connector->content`. There are two label functions, `labelDown` and `labelRight`. `labelDown` prints the connector and content on the line below, whereas `labelRight` prints everything on one line.

Leximaven's `ls` command will demonstrate all themes found in the `themes` directory.
