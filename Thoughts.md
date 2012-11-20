# Existing functionality

Functionality in the old app

* List sessions
* Search sessions
* Flag as interesting
* View only flagged
* Filter on a single category
* Link to video where available
* Link to feedback where available

# Requirements

Most of the above is needed. Additions:

* Single list - filterable by search, one or more category and flag - in combination
* Ability to retrieve info from EMS on years, ability to switch year (defaults to current/latest) - allows easier access to older videos etc
* Sharing - replace the broken ShareKit stuff with iOS social framework
* Move to using storyboards
* Pull to refresh

# Other notes

* We'll need a Collection+JSON library - started one - [Collection-JSON-Objc](https://github.com/chrissearle/Collection-JSON-ObjC) - needs some work - delegates etc
* Monitoring and usage - we have both crashlytics and flurry accounts set up - crashlytics seems best on crash info (shows all threads), flurry for analytics
* Test deployments - continue with [testflightapp](https://testflightapp.com/). Might want to look into testflight's SDK too.