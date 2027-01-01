---
date: '2027-01-01 08:22:23 +0000 UTC'
draft: false
title: '2026 Content Year in Review'
#
# EDIT THESE
#
author: 'Extra Long Division'
tags: ['content-creation']
# description: 'I forgot to fill out the description.'
# URL is based off the filename
canonicalURL: 'https://extralongdivision.com/articles/2026-content-year-in-review/'
# author: ["Me", "You"] # multiple authors
weight: 2

#
# Optional
#
showToc: true
TocOpen: true
hidemeta: false
comments: false
disableHLJS: false # to disable highlightjs
disableShare: false
hideSummary: false
searchHidden: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: false
ShowRssButtonInSectionTermList: true
UseHugoToc: false
# cover:
#    image: "<image path/url>" # image path/url
#    alt: "<alt text>" # alt text
#    caption: "<text>" # display caption under cover
#    relative: false # when using page bundles set this to true
#    hidden: true # only hide on current single page
# editPost:
#    URL: "https://github.com/<path_to_repo>/content"
#    Text: "Suggest Changes" # edit text
#    appendFilePath: true # to append file path to Edit link
---

{{< written-by-a-human >}}

The new year is a good time to take a step back and examine how this whole content creation thing is going. I haven't been doing this very long, but I can already notice patterns.

First it's important to reiterate [my goals]({{< ref "/articles/content-philosophy/#goals" >}}):

- Connect with fellow makers
  
- Discover like-minded communities
  

These are harder to quantify than follower count, total watch hours, etc. That's exactly why I should stop and analyze them now while I still remember the context.

## Taste of Virality

My "best" performing content by views is [my impedance short form video]({{< ref "/microblogs/aint-no-low-z-path/" >}}). It's currently sitting at 38k views and 600 saves on TikTok. A month after posting, I'm still getting notifications from it. Everywhere else it's performing kinda mid.

That TikTok's comment section found the "link-minded community" I'm looking for. I've got about 50 followers on TikTok from it and ~20 unique accounts commented. I haven't "blown up" by any definition of the word, but this style of memes absolutely attracts my target audience.

Truly, each comment and follow was a dopamine hit. When I started this journey I didn't think I would post many memes, but repackaging trending audio/meme templates into edutaintment fits the niche I want to be in. I was tempted to post more content like that, but I've decided to only make memes supplemental content to project updates. Anyone can make memes, but [my competitive advantage is documenting open source hardware.]({{< ref "/articles/content-philosophy/#my-competitive-advantage" >}})

## Myth of Site Visits

Before I get into the "best" performing post on my site, I have to address the elephant in the room: bots. If you read [my content philosophy]({{< ref "/articles/content-philosophy/" >}}), you know my strategy is to attract people back to my site from my social media accounts. Bots are muddying my ability to assess this strategy.

I have a fairly aggressive `robots.txt`, but I suspect misbehaving bots are afoot. Specifically, a lot come from Kagi. Or, at least the provided referrer is Kagi. It's a paid search engine that's the majority of my site traffic at this point. I don't actually believe real people are going to my site from it because "Kagi" exclusively sends people to the most recently published page. Even if it is not internally linked to. Also, visits from "Kagi" have a 100% bounce rate (only one page visited).

The tracking pixels show a different story. Site views vs Pixel Views trend the same, but the tracking pixel is ~80-90% of the views from the site.

{{< figure src="images/views-vs-pixels.webp" alt="graph of site views vs tracking pixel renders" caption="Forgive the mismatched y-axis. Left is tracking data from embedded javascript. The right is data from a 1 by 1 pixel." >}}

The RSS[^1] feed tracking pixel renders even less frequently. A real person could prevent a tracking pixel in a browser, but a bot definitely won't waste the resources rendering an image.

On the other hand, [RSS tracking links]({{< ref "/analytics-statement/#what-i-collect-and-how-i-do-it" >}}) tend to fire more than the embedded tracking pixels.

{{< figure src="images/rss-clicks.webp" alt="a chart of views from all three of my RSS links. Not much to look at tbh..." >}}

This might be people seeing my posts in there RSS feed and not clicking or it could mean people use a feed reader that doesn't render images. I'll have to investigate more to figure out what's going on.

## Taste of Virality Part 2

Now back to the marquee topic. Technically, I only have two contributions to my competitive advantage: a [Dragon Ball Radar project]({{< ref "/projects/dbz-radar/dbz-radar-overview/" >}}) and a [fantasy football scoreboard]({{< ref "/projects/ff-ticker/ff-ticker-devlog-1/" >}}). The latter doesn't have a tutorial yet so the former is the only _complete_ project. Still, the radar project out performs by leaps and bounds.

{{< figure src="images/sorted-page-views.webp" alt="Table of most visited pages from top to bottom." >}}

Half of non-bounced page views were related to the radar project. It's also important to note that a quarter of all non-bounced traffic was UTM[^2] traffic from Thingiverse.

{{< figure src="images/utm_source.webp" alt="table of utm_sources from most to least" caption="Note the percentage is of all UTM traffic, not all site traffic." >}}

In plain English, 1/3rd of of people coming to my site viewed the Dragon Ball Radar project. Most of that cohort came from Thingiverse. It's very early days so I don't want to draw too much from this data. It could be that much of my target audience is genuinely on Thingiverse. It could be that Dragon Ball is such a recognizable franchise that I'm tapping into an existing fan base. Maybe my fantasy football scoreboard just isn't that interesting. Too soon to tell. But one thing I can say is syndicating content to other sites absolutely can draw people back to my domain.

## Missed Opportunities

I've mentioned previously how [joining communities is easier than building them]({{< ref "/articles/content-philosophy/#communities-joining-vs-building" >}}). Unsurprisingly, that's where I had other smaller successes.

I cross-posted my [PSA]({{< ref "/articles/keep-your-skills-sharp/" >}})[^3] on AI[^4] use within a Slack community and got better engagement than on any micro-blogging site I'm on. I think it helped that I stuck around in the thread and engaged with commentators. More importantly, I've been in this community for years. I suspect a recognizable avatar dropping a link made people prone to click.

I should be building this rapport in other spaces where my target audience hangs out. i.e, discord servers, Hacker News, Reddit, etc. Not only because there are cool people there doing cool things, but syndication will feel more organic if I'm familiar with the community. I've gotten organic engagement on Mastodon and Bluesky too, but neglected posting there consistently. The Dragon Ball Radar even got 100+ upvotes and 20K+ views on r/esp32.

Finally, I haven't posted any long form content yet. I, again, just started this journey, but I may be stuck in decision paralysis. I don't think anything I've made (read: two projects) is worth long form. At the same time, I want to use engagement on short form content to iterate on a project's design and also determine what resonates with my target audience.

The reason for lack of micro-blogging and lack of long form content stem from the same self-gatekeeping [—]({{< ref-emdash-url >}}) I don't feel like I have anything worth posting. Whether it be tweets or project videos, eventually I need to stop being trigger shy. The first long form video probably won't explode. The first ten probably won't. I'll have to iterate over what works and doesn't with that medium.

## Conclusions

I lost sight of the community joining part of my strategy and focused a little too much on syndicating. Let's dedicate 2027 to joining cool communities.

Happy New Year. I hope 2026 treated you well and may 2027 treat you and I better.

{{< eld-byline >}}

{{< donations >}}

{{< series-itemization >}}

[Why are there footnotes?]({{< ref-jargon-url >}})

[^1]: really simple syndication

[^2]: Urchin Tracking Module

[^3]: public service announcement

[^4]: artificial intelligence
