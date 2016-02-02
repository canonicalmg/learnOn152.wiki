
<blockquote class="imgur-embed-pub" lang="en" data-id="nzvPagm"><a href="//imgur.com/nzvPagm">View post on imgur.com</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>
[img]http://i.imgur.com/nzvPagm.png[/img]
###Members
* Marcus - Logic, UI
* Leng - UI, DB
* Priyanka - UI, Logic
* Dylan - UI, Logic


Types of jobs:
Front end UI (html/css)
Front end Logic (javascript)
Database (mongoDB)

###features
* Users
* Content
* Grid
* Ranked-Content
* Chat

##Build - Order
1. Create Outline HTML
2. Set up Database for storing content
3. Displaying content
4. Ranked content
5. Grid
6. Chat

##Tables
`Topic = { // Topic(pk,"Quantum")`
    `pk = auto`
    `topicName = string //name of topic`
    `topicContent = foreignKey(topicContent)`
`}`

`topicContent = {`
    `contentName = string`
    `contentAuthor = user`
    `contentVideo = string //links to video (example, a youtube video)`
    `contentiFrame = string //link to content to be contained in iframe (example, a wikipedia page)`
    `contentRank = foreignKey(contentRank)`
    `upVotes = number`
    `downVotes = number`
`}`

`preReq = { //preReq(pk,"Quantum","Calculus"), preReq(pk,"Quantum","Physics") preReq(pk,"AppliedMath","Calculus")`
    `pk = auto`
    `pertainsToTopic = foreignKey ( Topic) //What the preReq is associated with`
    `thePreReq = foreignKey (Topic) //The actual preReq`
`}`

`unlocks = { //unlocks(pk,"Quantum","QuantumMechanics"), unlocks(pk,"Calculus","Quantum")               unlocks(pk,"Calculus","AppliedMath")`
    `pk = auto`
    `pertainsToTopic = foreignKey ( Topic) //what the unlock is associated with`
    `whatItUnlocks = foreignKey (Topic) //what gets unlocked`
`}`