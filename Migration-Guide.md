If you have the redmine time tracker installed you can follow these steps to migrate to Hourglass.

1. Follow the install instructions from the [readme](https://github.com/hicknhack-software/redmine_hourglass/tree/master/README.md).        
1. Execute the import task either from the plugin settings or with the rake task `rake redmine:plugins:hourglass:import_redmine_time_tracker RAILS_ENV=production`.
1. Verify that all needed time entries were imported. While you could use both plugins in parallel, we suggest disabling the `redmine_time_tracker` plugin for all projects, but keep it installed for a small while, in case of missing time entries.
 1. If you are ready for uninstalling the old plugin, do the following
    1. Execute `rake redmine:plugins:migrate NAME=redmine_time_tracker VERSION=0` to remove the database additions.
    1. Remove the folder at `/plugins/redmine_time_tracker`
    1. Remove the folder at `/public/plugin_assets/redmine_time_tracker`
