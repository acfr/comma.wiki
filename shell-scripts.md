Comma provides a set of tools to simplify common tasks in shell programming:
* parsing command line
* measuring application performance
* running test suites
* handling signals

== command-line arguments ==

To use, include a line `source comma-application-util` in your script. Provide a function that describes your command-line options, _e.g._

function description()
{
    cat <<EOF
--help,-h; show this help
--config,-c=<file>; config file (mandatory)
--db-name,-d=[<dbname>]; overwrites the configuration database name
EOF
}

Then use as:

`comma_path_value_to_var  --prefix=options < <( description | comma-options-to-name-value $@ )`

The line above will create variables `options_help`, `options_config`, `options_db_name`. Check for the presence of a specific option as `comma_options_has --help $@ && do_something`. The configuration file is mandatory, the db-name is optional (enclosed in []).