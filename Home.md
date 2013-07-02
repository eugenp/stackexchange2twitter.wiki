=====================
# Twitter Machine Learning Bot

## Overview
Twitter Bot that tweets from the following sources: 
- mostly the Top Questions on StackOverflow (and other [StackExchange Q&amp;A Sites](http://stackexchange.com/sites#))
- Twitter hashtags
- Google Plus

The Twitter Accounts managed by this project: [[Twitter Accounts]]. 


## Technologies used and Dependencies
- [Spring Social](https://github.com/SpringSource/spring-social/wiki/Quick-Start) is used for integration with **Twitter**
- [**Apache Mahout**](http://mahout.apache.org/)
- the project is **not stand-alone** - it uses the [java-stackexchange](https://github.com/eugenp/java-stackexchange) project to consume the StackExchange REST API. 


## Introducing a new account
- add the account to `SimpleTwitterAccount`
- add a tag into `Tag` (or `TagAdvanced`)
- add the words to become hashtags into `twitterInternal.properties`
- create the connection between the twitter account and the stackexchange site: `TwitterAccountToStackAccount`
- add the twitter account OAuth credentials in /opt/stack/twitter.properties
- add a test into `TwitterTemplateCreatorLiveTest`

## Other Resources
- [[Deployment]]
