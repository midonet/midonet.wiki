# Planet MidoNet
_Definition: A [planet](http://www.planetplanet.org/) is an awesome "river of news" feed reader. It downloads news feeds published by web sites and aggregates their content together into a single combined feed, latest news first._

[Planet MidoNet](http://planet.midonet.org/) brings the thoughts of operators, developers and other contributors together in one place by aggregating their blogs.

## Adding your blog
Adding your blog requires quite a few quite simple steps. We'll explain and reproduce the exact steps below. However, we assume you already got a GitHub and GerritHub account with your SSH key added. Remember your GitHub and GerritHub usernames, as you'll need them later on. Furthermore, we'll also expect you already installed git review. All of this is outlined in the [[Developer's Guide|Developer's-Guide]].

Before actually adding your blog, we'll first discuss the two or three tings you'll need when adding your blog to Planet MidoNet:
1 Your blog's feed URL
1 Your name
1 Your hackergotchi (optional)

At this time, we'd also like to point out our CodeOfConduct - by adding your blog to Planet MidoNet, you agree to stick to it.

### Blogs, Categories and Feeds
If you don't have a blog yet, you can either get a hosted blog for free from e.g. [Wordpress](https://wordpress.com/), [Blogger](http://blogger.com/) or [LiveJournal](http://www.livejournal.com/) among many others; or host one yourself using blogging software like [Wordpress](https://wordpress.org/) (yes, same people but different web address). Actually, you can use anything that creates an Atom or RSS feed from your posts.

Once you have a blog, we need you to create a category in it, so that only posts that you tag accordingly go to Planet MidoNet. You can call that category whatever you want! Next, we have to find your feed, which depends on the software you've chosen. Our friends at (Planet) OpenStack have [detailed](https://wiki.openstack.org/wiki/AddingYourBlog#Separating_Content) how to locate your feed.

### Name and Hackergotchi
You will need to provide a name and optionally a hackergotchi. As for your name, we'd like to ask you to provide your real name (not necessary legal name if you commonly use a different name). It's also possible to add team blogs and such, in which case you should use a team name that is universally understood.

A hackergotchi is traditionally a profile picture showing only just your face, i.e. with the background, neck and shoulders removed. However, many people choose to use a normal profile picture instead. It's also okay to use an avatar picture if you'd like. Please do not use the photo of any other person.

Your picture should be between 85x50 (or 50x85) pixels and 100x100 pixels in size, preferrably with at least one edge 100 pixels long.

### Adding your feed
Remember, at this point, you'll need a GitHub and GerritHub account with your SSH key added.

Check out Planet MidoNet from GitHub:
```
git clone https://github.com/midonet/planet-midonet.git
cd planet-midonet
```

Set up git review (this will ask for your GerritHub username, and check whether your can log in to GerritHub over SSH, i.e. with your SSH keys):
```
git review -s
```

Optionally, add your hackergotchi:
```
cp ~/Pictures/hackergotchi.jpg images/github-username.jpg
git add images/github-username.jpg
```

Next, edit `midonet.ini` with your favorite text editor (like vim or emacs) and add the following lines (comment out face if you don't provide a hackergotchi):
```
[http://blog.example.com/~username/feed?category=midonet]
name = Your Name
face = github-username.jpg
facewidth = 100
faceheight = 100
```

Now it's time to check in your changes:
```
git commit -a  -m "Added github-username to Planet MidoNet"
git review
```

Now your change to the Planet MidoNet configuration is going to be reviewed and merged if you followed the rules. Otherwise, you'll have to amend:
```
<do whatever needs fixing, i.e. replace the picture or re-edit midonet.ini>
git commit -a --amend
git review
```

## Help
As always, if you need help, ask [[on the midonet mailing list or in #general on Slack|Communication]].
