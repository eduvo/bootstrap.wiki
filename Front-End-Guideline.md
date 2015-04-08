You should write prototypes based on `master` branch.
The front end guideline is as following:
  
###**html**###
  
  + All pages should separate to small partials with a unique id(`#dashboard-activity` and `#dashboard-users` in `bootstrap/docs/sso_dashboard.html.haml`).
  + Every partial should start from an id same as its sass/coffeescript filename. And basic html structure for partial contains two elements with class name `hd` and `bd`.(`#dashboard-users` in `bootstrap/docs/sso_dashboard.html.haml`)
  
###**sass**###
  
  + Each html file will match to a sass/coffeescript file if needed.
  + .sass files should be create in `docs/stylesheets/_sass` folder, and import your file in `docs/stylesheets/_sass/style_override.scss`.
  + Every sass file for a html partial should start from a same id with html, and all css selector for this partial should start from this id(`docs/stylesheets/_sass/_dashboard_activity.sass`).
  + Cross partial styles should create with file name `mod-*.sass` in `docs/stylesheets/_sass/shared` and select elements with class name `mod-*`(`docs/stylesheets/_sass/shared/_mod_section.sass`).
  
###**coffeescript**###
  
+ Place your script for prototyping in `docs/assets/js/ui-components.coffee`.
+ Select main element in each partials with id to find your target(or add comments) so that we can easy to see what is this script for`$target = $('#dashboard-activity').find('.your-target')`