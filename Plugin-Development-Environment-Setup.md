This page should provide you with the basic steps and links to useful resources in order to set you up quickly for the development of the plugin.

Note: A few passages will be explicitly focused on PhpStorm as the IDE in place. As a student you may use it for free. Please see [Jetbrains Education](https://www.jetbrains.com/student/). You may however use any IDE you like (e.g Eclipse) and update this page accordingly.

## Clone Moodle and the MoJEC Plugin
1. Pull the moodle repository from GitHub. (see [Installing Moodle]
   (https://docs.moodle.org/31/en/Installing_Moodle?#Download_and_copy_files_into_place))

        git clone --depth=1 -b MOODLE_31_STABLE git://git.moodle.org/moodle.git

2. Install this Plugin

   Depending on the type of plugin, moodle requires it to reside within in a specific location and adhere to
   certain naming rules (see. [Plugin Types](https://docs.moodle.org/dev/Plugin_types)).

   This plugin is a [Assign Submission Plugin](https://docs.moodle.org/dev/Assign_submission_plugins) and 
   needs therefore to sit under `mod/assign/submission/<pluginname>`. So in order to install the plugin, 
   navigate to `mod/assign/submission` within your moodle installation and pull the plugin from GitHub like
   so:

        git clone https://github.com/HFTSoftwareProject/moodle-assignsubmission_mojec.git mojec


3. Make the moodle git-repository to ignore your plugin
   
   If you execute `git status` within your moodle installation you see the are un-added files.
   To overcome this, add the following line to `.git/info/exclude`:

        mod/assign/submission/mojec/

## PhpStorm Configuration

### Add plugin as git root

See the answer here: [http://stackoverflow.com/questions/30727202/add-containing-folder-to-project-in-phpstorm](http://stackoverflow.com/questions/30727202/add-containing-folder-to-project-in-phpstorm)

### Debugging Moodle
For information on how to setup PhpStorm in order to be able to debug Moodle, pls see: [https://www.jetbrains.com/help/phpstorm/2016.2/debugging-php-applications.html](https://www.jetbrains.com/help/phpstorm/2016.2/debugging-php-applications.html)



