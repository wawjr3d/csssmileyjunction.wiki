Daily release process
======================

## Documentation Index
* [Assumptions](#assumptions)
* [Process](#process)
* [When release candidate has bugs](#when-release-candidate-has-bugs)

### Assumptions
* You're using a Mac
* Your remote origin is the canonical repo
* `origin/master` includes code that has been reviewed and tested by product team

### Process
1. Cut release candidate at **2PM (EST)**:

```bash
$ git fetch origin
$ git checkout releases
$ git reset --hard origin/master
```

2. Get changelog. This command prints changelog and copies it to your clipboard:

```bash
$ git log `git describe --tags --abbrev=0`..HEAD --no-merges --oneline --pretty=format:'%h %an %s' | tee /dev/tty | pbcopy && echo ''
```

**Note**: If you would like to get a list of BENTO tickets in the release, run the following:

```bash
$ git log `git describe --tags --abbrev=0`..HEAD --no-merges --oneline --pretty=format:'%h %an %s' | grep -o BENTO\-[0-9]* | sort | uniq | tee /dev/tty | pbcopy && echo ''
```

Note that this will only work as long as the commit/PR title contained the ticket ID

3. Push release candidate to remote. Automated jenkins job will deploy your changes to staging, UAT:

```bash
$ git push -f origin releases
```

4. Once deployment to staging, UAT finishes, double-check that all tickets for changes in changelog have been moved to QA.

5. Copy changelog into slack to inform devs, QA of changes that are scheduled to be released.

6. **At 1PM (EST) the next day**, if QA has signed off on all the changes, tag the release candidate release_yyyy-mm-dd_1 where yyyy-mm-dd is today's date:

```
$ git fetch origin
$ git checkout releases
$ git tag release_yyyy-mm-dd_1
$ git push origin --tags
```

7. create a JIRA ticket for OPS https://nbcnewsdigital.atlassian.net/secure/RapidBoard.jspa?rapidView=159. An example ticket is https://nbcnewsdigital.atlassian.net/browse/OPSRELEASE-1285

8. OPS will provide release testing instructions in the [#release_management](https://nbcnewsgroup.slack.com/messages/C21JJUSJJ) slack channel

9. When OPS notifies you that the release is ready for testing, post the changelog from step 2 into [#bento-dev](https://nbcnewsgroup.slack.com/messages/C5GQ7ESEN/) channel and have everyone listed (including yourself) sign off per OPS instructions.  At the time of writing, this involves testing both (wc-verticals.nbcnews.com) and (ec-verticals.nbcnews.com).

10. On sign off from every commit (could be only yourself if we’re releasing frequently), notify OPS that the release has been tested and is ready for deploy.

11. Once the tagged release is deployed,
    - move all respective tickets to done (if change is missing ticket, ask the developer to create it)
    - add the fixVersion
    - go to https://github.com/nbcnews/ramen/releases/new to create a new release:

        - Change "Target" to releases
        - "Tag version" is release_yyyy-mm-dd_1
        - Paste the link https://github.com/nbcnews/ramen/compare/release_2018-03-06_1...release_yyyy-mm-dd_1 (where instead of `release_2018-03-06_1` you put the last deployed version tag) into the textarea "Describe this release"
        - Then paste the changelog from step 2 into the textarea "Describe this release"
        - Publish release

### When release candidate has bugs
1. Understand the severity of the bugs. Work with QA, dev, product to answer:

    - Will this bug affect a key group of users?
    - Will this bug break critical functionality?

2. If the bug is too severe to release, and it is **not critical** (e.g. other changes in release candidate are tied to a deadline) to deploy today's release, cancel today's release. Let dev, QA, stakeholders, and OPS know that we have cancelled. Reset the releases branch to the release tag in production:

```
$ git fetch origin
$ git checkout releases
$ git reset --hard release_2018-03-06_1
$ git push -f origin releases
```

Work with the dev team to get the bug fixed and merged to master before the next release window starts. This case is the default.

3. If the bug is too severe to release, and it **is critical** to deploy today's release, hotfix today's release candidate. Work with the dev team to get the bug fixed and merged to master. Then [cherry-pick](https://git-scm.com/docs/git-cherry-pick) the new change from master onto the releases branch:

```
$ git fetch origin
$ git checkout releases
$ git cherry-pick <sha>
$ git push origin
```

Once the releases branch is updated, the new change will automatically deploy staging and UAT. **It is critical** that you let dev, QA, and stakeholders know that the release candidate has changed. They need to retest today's release candidate. We should avoid using this workflow because it requires QA to perform regression checks again. 
