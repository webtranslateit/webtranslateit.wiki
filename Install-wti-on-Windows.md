Here are instructions to install the web_translate_it client on Windows.

1. Install [Ruby Installer](http://rubyinstaller.org/). At the time of writing this page, we recommend [Ruby 1.9.3-p0](http://rubyforge.org/frs/download.php/75465/rubyinstaller-1.9.3-p0.exe)
2. Once installed, run the “command prompt with ruby”. You will find it in your Start menu.
3. Install web_translate_it. Type in the command prompt: `gem install web_translate_it`. It should download and install the latest version.

![command prompt with Ruby](http://f.cl.ly/items/04310s461Z0f2P013N2d/IE9.png)
![Command Prompt](http://f.cl.ly/items/1P1N0W3b0a1P2S1O320R/IE9-1.png)

That’s it! wti is now installed.

## Getting Started with wti

1. Go to your project folder
2. Type wti init
3. Enter the API key you found in your project settings
4. Use `wti pull` to download and `wti push` to upload your linguistic files. You will find a full list of commands on the [front page](https://github.com/AtelierConvivialite/webtranslateit) or by typing `wti --help`