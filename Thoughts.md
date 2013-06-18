# Existing functionality

Functionality in the old app

* List sessions - done
* Search sessions - done
* Flag as interesting - done
* Flag as not interesting - not done
* View only flagged - done
* View all except not interesting - not done
* Filter on a single category - done
* Link to video where available - in progress
* Link to feedback where available - not done

# Requirements

Most of the above is needed. Additions:

* Single list - filterable by search, one or more category and flag - in combination - done
* Filter out (or gray out) talks that I definitely is not going to attend. It will make it easier to make a final decision "just in time". - not done
* Ability to retrieve info from EMS on years, ability to switch year (defaults to current/latest) - allows easier access to older videos etc - done
* Sharing - replace the broken ShareKit stuff with iOS social framework - done
* Move to using storyboards - done
* Pull to refresh - done
* Remote toggling of functionality - we can't release the night before if a service is unavailable - so we need a method to remote toggle functionality. Prob good enough that it happens with refresh of data? Downloadable plist? - may not be needed - we're getting all data from EMS-redux including videos
* Local notifications need more testing - they only half worked this year
* Remote notifications? Shall we have push on messages that are sent out via the JZ message system? Others? Would need server/infrastructure - not done
* How to handle JZ version. Aim is that we can support anything in EMS - if EMS starts to be used for javaBin arrangements. Would need a JZ branded version - sort of. App is called EMS but current build is JZ branded

# Other notes

* We'll need a Collection+JSON library - started one - [Collection-JSON-Objc](https://github.com/chrissearle/Collection-JSON-ObjC) - in yse
* Monitoring and usage - we have both crashlytics and flurry accounts set up - crashlytics seems best on crash info (shows all threads), flurry for analytics - crashlytics in place - not done usage yet
* Test deployments - continue with [testflightapp](https://testflightapp.com/). Might want to look into testflight's SDK too. - still using for deployment only