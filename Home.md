Welcome to the Bernie_Hillary wiki!
The initial dataset that I have chosen to work with is that of the twitter posts that mention "Clinton" or "Sanders" over the weekend of the 16/17th of April 2016.
`import tweepy`
`from tweepy import OAuthHandler`
`from tweepy import Stream`
`from tweepy.streaming import StreamListener`

        `#Variables that contains the user credentials to access Twitter API `
`atoken = ""`
`asecret = ""`
`ckey = ""`
`csecret = ""`

`auth = OAuthHandler(ckey, csecret)`
`auth.set_access_token(atoken, asecret)`

`api = tweepy.API(auth)`
 

 
`class MyListener(StreamListener):`
 
    `def on_data(self, data):`
        `try:`
            `with open('primaryNY1.txt', 'a') as f:`
                `f.write(data)`
                `return True`
        `except BaseException as e:`
            `print("Error on_data: %s" % str(e))`
        `return True`
 
    `def on_error(self, status):`
        `print(status)`
        `return True`
 
`twitter_stream = Stream(auth, MyListener())`
`twitter_stream.filter(track=['#feelthebern','#hillaryforameica','#bernie2016','#hillary2016','Sanders','Clinton'])`
