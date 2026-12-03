## Logging Websites (How They Work + How to Adjust Year-to Year)

The team has websites (hosted on GitHub pages) in order to track electrical and vision data, but, since it needs to be adjusted from robot to robot, this page gives a guide to the behind-the-scenes work the sites do, as well as how to adjust it (without breaking stuff).

### How it works
It does help a bit to understand _how_ we get everything to work, so here are the steps that occur once you run the uploadlog command:

1. It picks out each of the values from the `wpilog` at the paths listed in `processor.js` on the `gh-pages` branch for every tick
2. It cuts off the .wpilog path name and and sends that log file over to the `biglogdata` branch with the commit name as the log name. 
3. Then, biglogdata's workflow, which is triggered by a push to the branch, verifies that the last commit came from the commiter name "uploadlog"
4. If it is a valid commiter, then it triggers the `gh-pages` workflow on the `gh-pages` branch by pushing a commit to that branch with the log name as the name of the commit.
5. The workflow takes the data from the wpilog file, which adds that log onto the website (https://team2122.github.io/TatorEyes2/) and notifies Discord that there was a new log, providing the links for both the electrical and vision logs
6. When loaded, it takes the data from the file and puts it inside the graphs inside the `electrical.js` and `vision.js` files!


### Adjusting for a new robot

#### Creating a git tag
In order to ensure we can go back to logging versions from old robots, we create a git tag for every year to mark what version to go back to. 

First, navigate to the `gh-pages` branch and check the git tags by putting `git tag` in the terminal and looking at the list

If there is not a git tag yet for the most recent past robot's version, add one!

You can do this by doing `git tag <tag_name>` (Please stick to the name convention of `<YY>_<on/off (short for onseason or offseason)>_<robot name>` for consistency).


#### Adjusting Data Collection

First, on the `gh-pages` branch, go into `web/processor.js`. This is where the command takes a AdvantageScope/wpilog and cherry-picks the data we need for the site. 

The String on the left is the path in AdvantageScope for each of the logs we want to keep track of. Keep in mind, it _is_ case-sensitive. Additionally, as of 2026 Offseason, we were having an issue where it would not register indeces of a logged array as individual values, so we had to end up combining values because of how some of the logging was done on the robot, so keep this in mind.

You are going to want to replace each of the values currently in there with the ones _you_ want to log for a new robot. A few, like drive, may be the same, but double check the paths to make sure!

Then, on the right side, give those logs a name! It should be the value type (ex: current), the subsystem it's from, and then the specific motor for most.

Next, for parts of a subsystem that you might want to combine into a subsystem total, put each of the sybsystems you want to combine into the `constructThese` array by adding a String with the convention `<value type>/<subsystem>` for each subsystem you want to combine.

Lastly, make sure that the metaprefix, or the prefix for where all the current limits is, is the same. 

#### Adjusting Display

We can just carry on the old graphs from year-to-year, but just make sure to replace all the fields for the charts inside `electrical.js` and `vision.js` to the names (not the paths!) you just entered into `processor.js`.

#### Building the exe
First, make sure you have [Deno](https://deno.land) installed.

Then, run this super cool command!

`deno compile --allow-import --allow-read --allow-run=gh --allow-net=api.github.com --target x86_64-pc-windows-msvc uploadlog_combined.js`

The target flag is especially important if you are on a different operating system like Linux, because building the exe and then sending it over to the Windows laptops we use at competetions throws an error.

Lastly, you are going to want to compress that file into a zip file, so we can send it over github, and it should be ready!

#### Using it

To upload a log to view at the comp, extract paste in the path to the exe file in the terminal. Then, run 
`uploadlog <path of the wpilog you download from AdvantageScope>`, and it should send a link to the Tators Event Notification Server in the electrical-logging channel with links to view the logs!