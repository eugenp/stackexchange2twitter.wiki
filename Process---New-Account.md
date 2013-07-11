## Introducing a new account
- add the account to `SimpleTwitterAccount`
- add a tag into `Tag` (or `TagAdvanced`)
- add the words to become hashtags into `twitterInternal.properties`
- create the connection between the twitter account and the stackexchange site: `TwitterAccountToStackAccount`
- add the twitter account OAuth credentials in `/opt/stack/twitter.properties`
- add a test into `TwitterTemplateCreatorLiveTest`