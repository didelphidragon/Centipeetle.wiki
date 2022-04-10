## API Setup

Centi has several commands that make use of free-to-use APIs for accurate information, from **cconv** for up-to-date currency conversion all the way to **cyt** for YouTube video searching. 

In order for those commands to function, you must first sign up for these API keys and place them in the config file. Here are some step-by-step guides:

## Discord
###### (mandatory, responsible for bot function)

1. Navigate [here](https://discordapp.com/developers/applications/) and create a new application
2. Click on the Bot tab and create a bot instance
3. Copy the token from the Bot tab
4. Navigate to the OAuth2 tab, check the "bot" scope at the bottom, and navigate to the URL at the bottom in order to invite or share your bot

## Free Currency Converter API (currconv)
###### (responsible for `conv`)

1. Navigate [here](https://free.currencyconverterapi.com), click "Get Your Free API Key", and enter your email
2. Find the email in your inbox and click "Click here to verify" first in order to verify your email, then copy the API key

## Geoapify
###### responsible for `map` and `weather`

1. Navigate [here](https://myprojects.geoapify.com/projects) and create an account 
2. Add a new project and copy the API key that automatically generates

## Google Images
###### responsible for `goog`/`image`

Navigate [here](https://console.developers.google.com), create a project, click "Enable APIs and Services", and search for and enable "Custom Search API".
Navigate back to the dashboard, click the Credentials tab, and generate an API key. If you want, you can edit the key to restrict it to the Custom Search API.

## OpenWeatherMap
###### responsible for `weather`

Navigate [here](https://home.openweathermap.org/users/sign_up), sign up, and receive your API key.

## Reddit
###### responsible for `redd` and other aliases

Navigate [here](https://www.reddit.com/wiki/api) and follow the signup guide.
Next, go to [this page](https://www.reddit.com/prefs/apps) and create a new application.
"reddit_secret" will be listed in the application's options after you create it, and "reddit_id" will be below the application's name.

## YouTube
###### responsible for `yt`/`yts`

Follow the same tutorial as Google Images, but enable "YouTube Data API v3" and restrict a new API key to that API.
In order to keep things orderly, you can make both the Google Images and YouTube API keys in the same project.