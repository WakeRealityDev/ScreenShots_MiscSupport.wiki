The enhanced version of Text Fiction app adds a second list of stories called "meta files".

The original Text Fiction app does not search storage and import from folders other than the download folder. Text Fiction does not build a database of files and presents an elegant and simple user interface.

We have chosen to stay with this basic design, as storage on Android can sometimes be complicated given all the flexibility that Linux offers.

[How does Thunderword locate and update it's database of story files?](Thunderword---database-of-story-files)

Basic understands on what was added to Text Fiction regarding file management:

1. The "meta files" can be deleted without penalty or loss of data. They are really only small pointer files and can be re-created on demand.  They are stored in a different folder from Text Fiction's original Z-machine stories, so the original app can still be installed on the same Android device - and in that app the list should appear uncluttered and untouched.

2. It's manual clicks on your part to delete and import the lists you want.

3. Our current design is not friendly regarding names of the stories. It's built on SHA-256 file hashes and names are a secondary concern (to the software, but probably not for you as a player). You can start the stories and find their name and use an Android file manager or other tool to rename the meta files if you wish - but all that would be outside of Text Fiction's normal user interfaces.  We are creating a cross-reference list of IFDB entries, story names and other information to SHA-256 hashes... but it will likely always have some missing entries and gaps.