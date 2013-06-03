
## Run in the background?


## Why does my script's output sometimes not appear?

Only the last 10,000 lines are shown. This is to speed up how quickly it is shown. You can find the full log files in the file `logs/out` if you SSH into the "Code in your browser" tool.

## How do I edit the code via SSH?

First, SSH into the "Code in your browser" tool. You can do that from the cog settings menu for the tool. If this is the first time you've SSHd into ScraperWiki, follow the instructions to set up your keys.

Then you can use normal shell commands to browse round the tool. Your code is in the `code` directory in the file `scraper`. 

For more information see the [Develop on the box](https://beta.scraperwiki.com/help/developer/#tools-develop-remotely) section of the Developer Docs.

## Help, I lost some of my work!

Your code is all saved in a local git repository, automatically committed to each time you ran it. You'll need to SSH in and use the command line. 

```sh
$ cd code
$ git log
```

You can, if you know how to use git, add a remote and push that repository to github or similar.
