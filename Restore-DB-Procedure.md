# Restore DB work

### Get and restore `prod` DB locally
- get the latest DB backup [from S3](https://console.aws.amazon.com/s3/home?region=us-east-1)
- import it locally


### Retweets - clean text with latest text cleaning mechanism
- run the `CleanTextOfRetweetsUpgrader`: <br/>
-- locally: <br/>
`CleanTextOfRetweetsUpgraderManualTest` <br/>
-- on live: <br/>
`setup.upgrade.cleanretweettext.do`


### Retweets - recreate missing
- run the `RecreateMissingRetweetsUpgraderLiveManualTest`: <br/>
-- locally: <br/>
`CleanTextOfRetweetsUpgraderManualTest` <br/>
-- on live: <br/>
`setup.upgrade.retweetmissing.do`


### Stack Questions - recreate missing
- run the `RecreateMissingQuestionTweetsUpgrader`:  <br/>
-- locally: <br/>
`RecreateMissingQuestionTweetsUpgraderLiveManualTest` <br/>
-- on live: <br/>
`setup.upgrade.stackquestionsmissing.do`



### Additional Notes
- activate **maintanance mode**: <br/>
`mode.maintainance=true`
