## [Variants explanation](Application-Variants#Variants-explanation)
 The variants are different versions of the same application from a single project.

 QApp have two variants, eds and hnqis, and two build types for each one(debug and release).


That flavours are defined in the gradle build file, and each flavour contains the flavour directory and a "duplicate" file with the changes.

To change the active variant in the android studio, you need:
1 click on the left button "build variants"
2 click in the app build variant option and select the option.

To create a product flavour, you need:

1. define the product flavours in the build file.
2. Create additional source directories for each flavour.
3. Add the flavour-specific sources to your project.

[More information](http://developer.android.com/intl/es/tools/building/configuring-gradle.html)

## [Eds](Application-Settings#hnqis)

The specificity of eds is:

## [hnqis](Application-Settings#hnqis)

The specificity of eds is:

## [Json settings define the variant structure.](Application-Settings#Json-settings)

The path of the settings.json file are: /app/src/[variant]/res/raw/

In that json file we can define the application settings, for example.

`"database": {`

    `"originType": "dhis",`

    `"uri": "https://eds-dev.psi-mis.org",`

    `"fullHierarchy":true`

  `},`

  `"dashboard": {`

    `"orientation": "vertical",`

    `"layout":"vertical_main",`

    `"modules": [{`

      `"title": "assess",`

      `"icon": "tab_assess",`

      `"backgroundColor": "tab_yellow_assess",`

      `"layout": "dashboard_details_container",`

      `"controller": "AssessModuleController"`

    `},{`

      `"title": "improve",`

      `"icon": "tab_improve",`

      `"backgroundColor": "tab_blue_improve",`

      `"layout": "dashboard_completed_container",`

      `"controller": "ImproveModuleController"`

    `}`

    `]`

  `}`

The Json contains a database json object with the parameters:
oringinTYpe: set dhis for a pull from the server, or csv to populate from csv.
uri: the server url.
fullHierarchy: true to download all the organisation units levels, or false to download only the organisation units with programs.

In the dashboard object we can define the modules and the orientation of the application.
orientation: To set the application horizontal or vertical.
layout: To set the main layout(vertical_main or horizontal_main at the moment).
modules, in that example, Assess and Improve modules.

The modules contains:
title: It is the title.
icon: It is the tab icon.
backgroundColor: It is the tab background colour.
layout: It is the fragment container.
controller: It is the module controller.

Actually we have other example of settings.json:
`{`

  `"database": {`

    `"originType": "dhis",`

    `"uri": "https://hnqis-dev-ci.psi-mis.org",`

    `"fullHierarchy":false`

  `},`

  `"dashboard": {`

    `"orientation": "horizontal",`

    `"layout":"tab_dashboard",`

    `"modules": [{`

      `"title": "plan",`

      `"icon": "tab_plan",`

      `"backgroundColor": "tab_orange_plan",`

      `"layout": "dashboard_planning_tab",`

      `"controller": "PlanModuleController"`

    `}, {`

      `"title": "assess",`

      `"icon": "tab_assess",`

      `"backgroundColor": "tab_yellow_assess",`

      `"layout": "dashboard_details_container",`

      `"controller": "AssessModuleController"`

    `},{`

      `"title": "improve",`

      `"icon": "tab_improve",`

      `"backgroundColor": "tab_blue_improve",`

      `"layout": "dashboard_completed_container",`

      `"controller": "ImproveModuleController"`

    `},{`

      `"title": "monitor",`

      `"icon": "tab_monitor",`

      `"backgroundColor": "tab_green_monitor",`

      `"layout": "dashboard_charts_container",`

      `"controller": "MonitorModuleController"`

    `}`

    `]`

  `}`

`}`