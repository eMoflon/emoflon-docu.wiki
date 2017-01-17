# Troubleshooting
##Loading of some ui packages never ends (Linux/Unix based systems)
The reason therefor is a broken `.lock` file in your `.metadata` folder. Go to your workspace and delete the `.lock` file. In the most cases it will solve the problems. You need sometimes to start eclipse in the console with the argument `-clean`.

`[user @eclipseFolder]$ ./eclipse -clean`
