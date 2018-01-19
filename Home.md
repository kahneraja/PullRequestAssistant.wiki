# Pull Request Assistant Info

A slack bot that keeps an eye on your organization's GitHub pull requests.

## Tag someone as a pull request reviewer and leave it to me!

On a schedule I'll send the following sorts of direct messages.

```
Hi Alex,
@john's pr has now been idle for 2hrs.
*Hotfix ABC* 
http://github.com/pr/123
```
```
Hi Jenny,
fyi, this one has now been idle for 2hrs.
*Refactor gateway XYZ*
http://github.com/pr/123
```

```
Hi Tim,
@john tagged you on a new pr.
*Decouple service ABC and DEF.*
http://github.com/pr/123
```

## Run your own PullRequestAssistant

1. Deploy to Heroku. `This will not stay alive on a free dyno. Anything other than free.`
2. Setup application.conf variables to link your various github and slack api keys.
3. Add mLabs mongodb
4. Populate your member github_name -> slack_name usernames in mongo.

## Stack

- Scala + Play Framework + Play akka scheduled workers.
- MongoDB.
- GitHub api
- Slack api