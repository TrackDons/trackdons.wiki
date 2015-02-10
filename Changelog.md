Weekly notes of project's activity. To consume along [[Roadmap]]

### 2015-02-09

A couple of weeks without updates. We'll have to start recruiting more weekly-updates-writers! These are the highlights:

* We removed the password protection for accessing the site, and started inviting some users. So that marks the first of -hopefully- many more launches.
* We [created categories to classify and browse projects](https://github.com/TrackDons/trackdons/pull/75). So far the categorization (elegantly stolen from globalgiving.org) seems to be working fine. 
* We have set up the [base to have recurring donations](https://github.com/TrackDons/trackdons/pull/82). [UI comming soon](https://github.com/TrackDons/trackdons/issues/67). And with this we give a warn welcome to [Buti](https://github.com/nobuti)
* The same goes for [Ale](https://github.com/bomberstudios), who offered to design a [logo for the project](https://github.com/bomberstudios). 
* A [first version of histograms](https://github.com/TrackDons/trackdons/pull/79) for user donations
* And we have finally written the page of [how to contribute a new language](https://github.com/TrackDons/trackdons/wiki/Contribute-your-language). 

Some discussions going on... [you are invited to jump in](https://github.com/TrackDons/trackdons/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc). 

### 2015-01-18

* We started to use some [issue labelling conventions](https://github.com/furilo/trackdons/issues/69) to give visibility to things we consider have more priority, are ready to discuss, to work on, etc. This is a starting point (much more left to do) to help newcomers to start taking issues and collaborating (well, first of all we need newcomers!)
* Preparing to the first invite-release, [inviters are notified when their invitees redeem their invitations](https://github.com/furilo/trackdons/pull/70). Hope this feature is much used soon!
* An [idea was proposed to allow projects outline what issues they are working for](https://github.com/furilo/trackdons/issues/72), so people can understand better what an organization does, and they can mark what issues they are interested in.
* We seem to like the [donation UI tracking improvements](https://github.com/furilo/trackdons/issues/67), they are ready to be converted to HTML and implemented (although maybe its not the most priority - this just serves me to include the link to the [things marked with most priority](https://github.com/furilo/trackdons/labels/%E2%98%85%E2%98%85%E2%98%85))
* We have changed the URL scheme to get rid of the subdomain (because if not we would have need to purchase several SSL certificates or a expensive one that supports subdomains. Btw, we are going to make all traffic SSL), and we have finally completed the spanish translation.

We have pending the same things from last week, so we won't add more. 


### 2015-01-11

* Small things this week! We invited our first outside user, who has provided interesting feedback, albeit he hasn't tracked a lot of things. We'll be inviting more users this week.
* We [enabled Rollbar notifications](https://github.com/furilo/trackdons/pull/62) to be aware of problems; [upgraded to the recent Rails 4.2](https://github.com/furilo/trackdons/pull/68); and have started [adding proper title pages and metas](https://github.com/furilo/trackdons/pull/65).
* @ferblape has added the last touches to the [production environment](https://github.com/furilo/trackdons/issues/25), so we are almost ready to open our doors.
* We created [this small survey](https://www.cognitoforms.com/TrackDons/DonationHabits) to gather some info; the main insight so far is that more people than anticipated is saying that they wouldn't share their donations with their friends (ouch! ;)
* We have changed the order in which donations appear: before we ordered by donation tracking date, now we order by the date of the actual donation. Lets see how it feels. And we also show donation's date.
* We have been working on some sketches: [of the projects page](https://github.com/furilo/trackdons/issues/15), and about [donation tracking](https://github.com/furilo/trackdons/issues/67).
* We are [starting to discuss a little bit about issues organization](https://github.com/furilo/trackdons/issues/69); a test to start exploring how we should try to organize what things should be worked on. 

Some things pending: 
* More content about what is this project, how we want to organize it, future organization forms that the project might adopt; the donation economy...
* A roadmap - Do we want/need a roadmap?

You can check the [Pulse page](https://github.com/furilo/trackdons/pulse) to see what happened during last days.


### 2015-01-04

* Almost a month without updates, sorry ;) Lets start the new year properly! 
* We have just released the [feature to be able to invite friends](https://github.com/furilo/trackdons/pull/60). This will be the way to let users in for the time being: only people that is know by other members, so that we grow slowly but with solid foundations (thats the theory, lets see what the reality is). The idea is to start handing invitations very soon.
* Now you can [edit and remove a donation](https://github.com/furilo/trackdons/pull/57).
* Now you can [add a new project while creating a donation](https://github.com/furilo/trackdons/pull/49). 
* We start to [support different currencies](https://github.com/furilo/trackdons/pull/48). For the moment we allow $ and €
* We added a [Markdown parser](https://github.com/furilo/trackdons/pull/47) so you can easily format the comments you do for your donations, as well as projects description. 

And some other little things. What's next? Start inviting first outside users, start working on the design for the [projects page](https://github.com/furilo/trackdons/issues/15), so you can browse projects from different themes, countries, etc. And giving some love to the [Project page](https://github.com/furilo/trackdons/issues/29).

### 2014-12-07

* Fernando starts his contributions with [#46 Housecleaning](https://github.com/furilo/trackdons/pull/46) and finishing [#45 Mina deploy](https://github.com/furilo/trackdons/pull/45) started by Álvaro: we have a nascent production environment and the first real donation is recorded: http://en.trackdons.org/donations/1
* Jorge creates a [permalink page for donation](https://github.com/furilo/trackdons/pull/37) and [fixes some problems with JS](https://github.com/furilo/trackdons/pull/41)
* Some more work towards [responsiveness](https://github.com/furilo/trackdons/pull/42)

### 2014-11-30

* We have a working [language switcher](https://github.com/furilo/trackdons/pull/35). 

----

For previous developments, [check accepted pull requests](https://github.com/furilo/trackdons/pulls?q=is%3Apr+is%3Aclosed).
