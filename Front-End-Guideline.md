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

###**Git Process**###
Do not use `git merge` cross branchs when you are doing your feature/mockups.
The timing to merge branch is when a feature branch is ready(passed test/code review) and rebased master, then the project owner will merge it into master.
If there is dependency between branchs and you need the results from other branch to complete your feature/mockup, you should tell me and ask me to finish and merge that branch first. Then you can rebase the master once I merged the branch you need into master.

###**Notes**###
  + We should be carful not to write the style already defined in bootstrap and not to use the unnecessary selectors, this is the way to keep our theme code lite.
  + The final compiled css codes we need is the override part only.
  + We need to handle all the states of interactive items(links, tabs, buttons) even designer didn't provide the style of it.

  + Our products need support at least IE9+.  Better not to use filter property or other non standard properties.  http://caniuse.com/#feat=css-filters
  