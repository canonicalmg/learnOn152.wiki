
<blockquote class="imgur-embed-pub" lang="en" data-id="nzvPagm"><a href="//imgur.com/nzvPagm">View Sketch of UI</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>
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

___
Grid TODO:
1. -User-created Topics randomly get assigned a coordinate (preferably near it's parent?)
2. -User-created Topics need a parent and child node relationship (dropdown? text auto-complete search?)
3. -Selected node will be largest, parent node will be 2nd largest, children will be smallest (also color separated)
4. -Every time grid is initialized, size of nodes, which nodes appear, and edges will be dynamic. But positions are static in DB
5. -onClick of node will take you to it's corresponding topic's page

Autocomplete search https://atmospherejs.com/mizzao/autocomplete