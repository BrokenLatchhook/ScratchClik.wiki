----This is how to use ScratchClik back when ScratchDB still existed. Therefore, this archive will be invalid. -----
This is the official ScratchClik forums.
[Click here to download ScratchClik.py](https://www.mediafire.com/file/4ung83ln4jyut7e/ScratchClik.py/file)

Don't forget to put your project that you made with ScratchClik in [our studio!](https://scratch.mit.edu/studios/31655663/)

Importing the module:
First download scratchclik.py and put it next to your main.py file. After that you should be able to use the commands! Make sure to make a folder with the main.py file and the scratchclik.py file together each project you do. This step will not need to be done if you are using repl.it. Documentation: 
import scratchclik

–PLEASE NOTE THAT IF YOU SEARCH A USER WITH NOT THAT MUCH STATISTICS ON THE SCRATCHDB, A ERROR WILL OCCUR–
User class
`user = scratchclik.User('<username>')
`
`For example,
`
`user = scratchclik.User('Tech-Wire')`

User functions and attributes:
`user.about_me() # user's "About Me"`
`user.country() # user's country`
`user.data # all of user's data`
`user.follower_count() # user's follower count`
`user.following_count() # user's following count`
`user.id() # user's ID`
`user.join_timestamp() # user's join timestamp`
`user.pfp_url(size=60) # user's profile picture URL; size: width and height of image`
`user.scratch_team() # whether user is on the Scratch team`
`user.status() # user's Scratcher status (New Scratcher or Scratcher)`
`user.username # user's username`
`user.what_im_working_on() # user's "What I'm Working On"`
`user.wiwo() # alternate function for user's "What I'm Working On"`

Project class
`project = scratchclik.Project(<id>)`
`For example,`
`project = scratchclik.Project(650071943)`

Project functions and attributes
`project.asset_count() # project's asset count`
`project.block_count() # project's block count`
`project.commmenting_on() # whether commenting is enabled on project`
`project.costume_count() # project's costume count`
`project.creation_timestamp() # project's creation timestamp`
`project.creator() # project's creator`
`project.data # all project's data`
`project.favorite_count() # project's favorite count`
`project.hash() # project's ScratchDB hash (advanced)`
`project.id # project's ID`
`project.instructions() # project's "Instructions"`
`project.is_remix() # whether project is a remix`
`project.is_shared() # whether project is shared`
`project.love_count() # project's love count`
`project.modification_timestamp() # project's modification timestamp`
`project.notes_and_credits() # project's "Notes and Credits"`
`project.project_json() # project's JSON data`
`project.remix_count() # project's remix count`
`project.share_timestamp() # project's share timestamp`
`project.thumbnail_url(size=(282, 218)) # project's thumbnail URL; size: tuple of dimensions`
`project.title() # project's title`
`project.variable_count() # project's variable count`
`project.view_count() # project's view count`

Studio class
`studio = scratchclik.Studio(<id>)`
`For example,`
`studio = scratchclik.Studio(31655663)`

Studio functions and attributes
`studio.anyone_can_add() # whether anyone can add projects to studio`
`studio.comments_on() # whether comments are on for studio`
`studio.creator() # studio's creator`
`studio.curators(limit=24, offset=0) # studio's curator list; limit: length of curator list, offset: offset of curator list`
`studio.data # all of studio's data`
`studio.description() # studio's description`
`studio.follower_count() # studio's follower count`
`studio.id # studio's ID`
`studio.manager_count() # studio's manager count`
`studio.managers(limit=24, offset=0) # studio's manager list; limit: length of manager list, offset: offset of curator list`
`studio.thumbnail() # studio's thumbnail`
`studio.title() # studio's title`

ForumTopic class
`topic = scratchclik.ForumTopic(<id>)`
`For example,`
`topic = scratchclik.ForumTopic(606898)`

ForumTopic functions and attributes
`topic.category() # topic's category`
`topic.data # all of topic's data`
`topic.id # topic's ID`
`topic.is_closed() # whether topic is closed`
`topic.post_count() # topic's post count`
`topic.title() # topic's title`

ForumPost class
`post = scratchclik.ForumPost(<id>)`
`For example,`
`post = scratchclik.ForumPost(6331071)`

ForumPost functions and attributes
`post.bbcode() # post's BBCode source`
`post.creator() # post's creator`
`post.data # all of post's data`
`post.html() # post's html source`
`post.id # post's ID`
`post.post_timestamp() # post's post timestamp`
`post.topic() # post's topic`
Last edited by Tech-Wire (May 24, 2022 11:08:40)