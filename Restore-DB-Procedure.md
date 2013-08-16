# Restore DB work

- from the last DB backup

- activate **maintanance mode**: <br/>
`mode.maintainance=true`

- run the `CleanTextOfRetweetsUpgrader`: <br/>
`setup.upgrade.cleanretweettext.do`

- run the `RecreateMissingRetweetsUpgrader`: <br/>
`setup.upgrade.retweetmissing.do`