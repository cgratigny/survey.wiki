Working on the gem is easiest to do in another project.

1. You will need to have this project checked out on your machine.
2. In your project directory, type `bundle show hummingbird_survey`. Then, with the location, copy it to your clipboard and run: `rm -Rf gem_directory`.
3. Create a symlink, `ln -s survey_project_path gem_directory`

You can now work on the survey, and the changes will happen without having to push the gem, update it and go through all of that. 

! If you bundle, you will need to hook up the synlink again.