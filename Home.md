# Pull Request Assistant Info

A slack bot that keeps an eye on your organizations github repositories and let's you know if your pull requests.

## Tag someone as a pull request reviewer and leave it to me!

On a schedule I'll send the following sorts of direct messages.

- "@john's pr has now been idle for 2hrs. Fix defect ABC http://github.com/pr/123"
- "... fyi this one has now been idle for 2hrs.\nFix defect ABC\nhttp://github.com/pr/123"
- "@john tagged you on a new pr.\nFix defect ABC\nhttp://github.com/pr/123"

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