# Git

Git is a version control system developed by [Linus Torvalds](https://tr.wikipedia.org/wiki/Linus_Torvalds). Git is used among software development teams a lot to manage the software development process. Without git it will be really hard to keep track of the different versions of projects. One of the best part of Git is that, it only keeps the differences between versions, so it is rather compact way to keep file history.

## Working directory
It is the directory that you initiated your git repository by writing the command "git init". Git keeps tracks of the differences in your files if you prefer to track them. At this stage, the differences are only available locally until they are committed.

## Commits

Commits are a way to save your differences to your files in your working directory. By committing changes, the HEAD moves to the new commit and changes are saved in commit. There is reference to every commit by their hash name.

## HEAD

Head is the place that determines which commit you are referring to recently. HEAD does not necessarily point to the latest commit.

## Branches

Branches are like the starting points to your commit history. You checkout to a branch and commit your changes accordingly. There may be lots of branches like a tree. For example, if you want to experiment on some feature but haven't decided on whether to add it to the project, it is possible to work on a branch and later merge with the master branch.

## Staging

Before you commit your changes, you should stage them by running the code " git add -filename ". Only the differences in the staged files be included in the commit.

## Storage platforms

Storage platforms are a way to store your version controlled files somewhere on the internet with a good looking interface and makes it easy to work with other people. One of them is GitHub, there are others like GitBucket, TortoiseGit, GitLab etc.

## Pushing

It is a way of copy your local changes to a remote repository like GitHub. By this way, it is possible to work collaboratively on software projects as a team.

## Pulling

It is a way of copying the latest changes from the remote repository to your local repository.

## Cloning

It is a way of cloning a remote repository to your local directory. You do clone a project first if you want to start working on it.

### Notes

I watched these two videos on PluralSight to gain better knowledge on Git:

* [The Big Picture](https://www.pluralsight.com/courses/git-big-picture)
* [Mastering Git](https://www.pluralsight.com/courses/mastering-git)

# WikiData

WikiData is a project that founded by Wikimedia to allow people to reach to a structured knowledge. In laymen terms, it is document oriented database. It is possible to reach knowledge through open API that WikiData provides. Every item is reachable by their id.

Explanation of each part of the URL:

* http://www.wikidata.org/w/api.php is the main endpoint.

* action=wbgetentities tells the API to get the data for Wikibase entities.

* sites=enwiki means get the data from English Wikipedia.

* titles=Berlin indicates the title of the page to get data from.

* props=descriptions indicates properties to get from the entities, in this case the property is the descriptions of the entities.

* languages=en means filter the results down to the English language.

* format=json indicates JSON output, which is the recommended output format.

More details can be found [here](https://www.mediawiki.org/wiki/Wikibase/API).

Example request to the API:

**The request:**
Get the item for page "Berlin" on English Wikipedia.

`https://www.wikidata.org/w/api.php?action=wbgetentities&sites=enwiki&titles=Berlin&props=descriptions&languages=en&format=json`

**The response:**

`{
"entities": {
"Q64": {
"type": "item",
"id": "Q64",
"descriptions": {
"en": {
"language": "en",
"value": "capital and largest city of Germany"
}
}
}
},
"success": 1
}`

It is also possible to query the database by SPARQL. SPARQL is a query language like SQL to query the RDF databases. In those kind of databases, items are link to each other like graph databases. You can `https://query.wikidata.org/` endpoint to query the database.

**The Request**

`SELECT ?country
WHERE 
{
  ?country   wdt:P463     wd:Q458.
  #country   #member of   #European Union
}`

**The response**

`{
  "head" : {
    "vars" : [ "person", "personLabel", "image" ]
  },
  "results" : {
    "bindings" : [ {
      "person" : {
        "type" : "uri",
        "value" : "http://www.wikidata.org/entity/Q153194"
      },
      "image" : {
        "type" : "uri",
        "value" : "http://commons.wikimedia.org/wiki/Special:FilePath/Appleton.jpg"
      },
      "personLabel" : {
        "xml:lang" : "en",
        "type" : "literal",
        "value" : "Edward Victor Appleton"
      }
    }, {
      "person" : {
        "type" : "uri",
        "value" : "http://www.wikidata.org/entity/Q153201"
      },
      "image" : {
        "type" : "uri",
        "value" : "http://commons.wikimedia.org/wiki/Special:FilePath/John%20Robert%20Schrieffer%201972.jpg"
      },
      "personLabel" : {
        "xml:lang" : "en",
        "type" : "literal",
        "value" : "John Robert Schrieffer"
      }
    }`

