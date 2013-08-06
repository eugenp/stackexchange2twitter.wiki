=====================
This is an early breakdown of the **types of tweets** that are processed and the **types of actions** that are available for these. 
The goal of this doc is to clearly separate and delimit the options so that better and clearer decisions may be taken by the system, based on these categories. 

## Types of Tweet by Mention
### Tweet with No Mention
- **type1**: simple tweet: 
`text` + `link`


### Tweet with Mention (of `aUser`)
- **type 2**: tweet containing an organic mention: 
`Cool article by @aUser` ++ `text` + `link`
`Check out this stuff by @aUser` + `text` + `link`

- **type 3**: tweet containing a retweet mention: 
`RT @aUser:` + `text` + `link` 


## Types of Action 

### Tweet as is
- tweet `type1` - OK
- tweet `type2` - OK
- tweet `type3` - either tweet as is or remove the `retweet mention`


### Add Mention and Tweet
- tweet `type1` - the original user may be added as an organic mention
- tweet `type2` - OK
- tweet `type3` - already contains mention - nothing more to add


### Retweet
- retweet `type1` - OK
- retweet `type2` - either RT this or find the original tweet if possible
- retweet `type3` - NO

