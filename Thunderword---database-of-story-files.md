The basic workings of the April 2017 Thunderword app regarding finding files:

1. File name extensions. For speed and efficiency, Thunderword's primary means of finding stories is based on the filename extension. The extensions are listed on the the opening page of Thunderword.
2. SHA-256 hash. Once a recognized file extension is spotted by Thunderword, it will do a SHA-256 hash (desktop sha256sum) and use that as the key for the story.  It will avoid duplicates of the exact same story file if the SHA-256 results are the same.
3. Right now the search is mostly manual on when it is triggered. 

There are some automatic searches: when the app is first installed it will search your storage and locate files with the extension.  Second, if you use the **Incant! for Thunderword** app to download stories, the next time you bring up the Thunderword app's main page - it should automatically trigger a file scan and rebuild of the database.  The mechanisms are in place for third-party app developers to follow the Incant! app lead and build their own apps for bringing in new stories and triggering automatic updates to the database.

As the months progress, we hope to make Thunderword smarter about searching and updating the list automatically with minimal impact on slowing down your android device or wasting battery resources.  Right now we have made it conservative and favor you having to manually trigger a search and rebuild of the database.