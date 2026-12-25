---
date: '2026-12-14 17:00:40 +0000 UTC'
draft: false
title: 'Fantasy Football Ticker: Devlog 1'
#
# EDIT THESE
#
author: 'Extra Long Division'
tags: ['fantasy-football', 'esp32', 'circuitpython']
series: ['Fantasy Football Ticker']
# description: 'I forgot to fill out the description.'
# URL is based off the filename
canonicalURL: 'https://extralongdivision.com/projects/ff-ticker/ff-ticker-devlog-1/'
# author: ["Me", "You"] # multiple authors
weight: 1

#
# Optional
#
showToc: false
TocOpen: false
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
cover:
   image: "images/cover.webp" # image path/url
   alt: "Week 9 scoreboard matchup on a counter" # alt text
#    caption: "<text>" # display caption under cover
   relative: true # when using page bundles set this to true
#    hidden: true # only hide on current single page
# editPost:
#    URL: "https://github.com/<path_to_repo>/content"
#    Text: "Suggest Changes" # edit text
#    appendFilePath: true # to append file path to Edit link
---

{{< written-by-a-human >}}

## Why

If you're like me, your mood hinges based on the performance of your fantasy football team. I really shouldn't be spending even more time stressing over players who do not know I exist, but what convinced me to do this project is {{< tracked-anchor text="a product I thought I could make myself" href="https://www.glance-led.com/pages/glance-led-2" >}}. The cheapest version is $149 USD[^1] as of writing this. When I started the project they didn't have a fantasy sports option. Even though they do now, you have the benefit of learning from my open source implementation 😄.

## Hardware

This was the easy part. Mostly because I didn't make my own PCB[^2]. Normally that's the fun part, but, as of writing this, there's only 5 more weeks in the fantasy football season and I want to get this build out while it's still relevant.

All the physical components from this build come from an Adafruit learning guide. They have a couple scoreboard tutorial's {{< tracked-anchor text="for sports" href="https://learn.adafruit.com/led-matrix-sports-scoreboard/overview" >}} and {{< tracked-anchor text="the World Cup" href="https://learn.adafruit.com/led-matrix-fifa-world-cup-scoreboard" >}} ([a tournament I had my qualms with]({{< ref "articles/my-enpoopified-experience-at-fifas-world-cup/" >}})). I figured I could modify these examples for my fantasy team.

The hardware I bought was:

- An {{< tracked-anchor text="Adafruit Matrix Portal S3" href="https://www.adafruit.com/product/5778" >}}

- 4x {{< tracked-anchor text="64x32 LED Matrices" href="https://www.adafruit.com/product/2278" >}}[^3]

- 2x {{< tracked-anchor text="5V 4A DC power cables" href="https://www.adafruit.com/product/1466" >}}[^4]

- 3x IDC[^5] cables

There's a couple 3D[^6] printed brackets that keep the matrices together.

{{< figure src="https://cdn-learn.adafruit.com/assets/assets/000/124/411/large1024/led_matrices_edited_P1410429.jpg" alt="5 3D-printed brackets on a lavendar mat" >}}

All of these parts were easy to source... except the Matrix Portal S3. It was out of stock everywhere when I tried to buy them. I was so desperate, I placed an order with an unnamed distributor who promised a two week lead time only to change that to 8-10 weeks when I called them after their promised delivery date elapsed.

I eventually got the board directly from Adafruit, but I did not appreciate the run around. Especially with my ticking clocking that is the fantasy football season. Everything worked out of the box, thankfully. Massaging the working example to my use case took a lot more work.

## Software

I waited until I had the Matrix Portal board in hand before I started writing software. This actually wasted some precious time. As mentioned in the previous section, the hardware worked perfectly out of the box. Since, the Matrix Portal is very similar to the Qualia board used in my [Dragon Ball radar project]({{< ref "projects/dbz-radar/dbz-radar-overview/" >}}), I could've used that to get a head start on the programming while the fantasy season marched to an end. Lesson learned.

### Deciphering AI[^7] Slop

At the top of Adafruit's example is a link to {{< tracked-anchor text="the ChatGPT context" href="https://chat.openai.com/share/2fabba2b-3f17-4ab6-a4d9-58206a3b9916" >}} that birthed the CircuitPython code. I love Adafruit, but [I've made my qualms with AI well known]({{< ref "articles/when-to-use-an-llm/" >}}). The code is not Pythonic, object oriented, nor is it even remotely well encapsulated. Beggars cannot be choosers, but we can be complainers.

### Image Pre-processing

The first thing I pulled out of the AI slop was preparing LED matrix-ready images. There's 8196 "pixels" in the LED matrix grid, so an image meant for normal HD[^8] screens will not look good. It was my task to port Adafruit's code for my fantasy football teams' logo. I could've done this manually, but doing it programmatically scales better and is more useful for people cloning my project. My leagues are on ESPN so I used the `{{< tracked-anchor text="espn_api" href="https://pypi.org/project/espn-api/" >}}` Python module. If your leagues are on Sleeper, Yahoo Sports, etc. than you'll have to modify the code to your liking.

The problem with ESPN fantasy is their API[^9] is private and undocumented. People have reverse engineered how to pull information from the APIs, but it's a pain (foreshadowing). I had to follow this guide to know my `SWID` and `espn_s2` tokens in order to authenticate: {{< tracked-anchor text="https://github.com/cwendt94/espn-api/discussions/150#discussioncomment-133615." href="https://github.com/cwendt94/espn-api/discussions/150#discussioncomment-133615" >}}

After bit of coding, I had a script that could securely prep the team logos in an arbitrary number of fantasy leagues.

### Porting `espn_api` to CircuitPython

This was the most excruciating part of the project so far. I hoped I could reuse the `espn_api` CPython code in CircuitPython. That was not the case.

Copying and pasting the `espn_api` library onto the `CIRCUITPY` drive resulted in lots of import errors for the `typing` module. While there's a separate {{< tracked-anchor text="CircuitPython typing" href="https://github.com/adafruit/Adafruit_CircuitPython_Typing" >}} module, it doesn't support the CPython flavor. I initially thought this was a positive sign because `typing` didn't affect functionality.

There were more problems though.

I also had to swap the `datetime` module with CircuitPython's variant which thankfully was a drop in replacement. Next I had to replace the `requests` library with CircuitPython's version and hit a snag.

I spent ALOT of time trying to authenticate API calls. `requests` adds cookies to the session with a keyword argument, but I had to make custom headers to do that with CircuitPython's version.

```python
...
>>> requests.get(url, params=params, headers=headers, cookies=cookies)  # seperate keyword arguments for params, headers, and cookies
<Response [200]>
>>> adafruit_requests.get(url, headers=headers)  # params appended into url and cookies added to headers
<Response [200]>
```

I still was not in the clear yet. Because even after successfully retrieving data, my board promptly ran out of memory when storing the JSON[^10] response.

```bash
Traceback (most recent call last):
  File "code.py", line 394, in <module>
  File "code.py", line 377, in run
  File "code.py", line 177, in fetch
  File "code.py", line 88, in __init__
  File "code.py", line 98, in _fetch_matchups
  File "adafruit_requests.py", line 351, in json
MemoryError: 
0;🐍192.168.1.216 | BLE:Off | 351@adafruit_requests.py MemoryError | 10.3.1                                                                   
Code done running.                                                              
```
Thankfully, there is a CircuitPython JSON streaming library. Otherwise, I would had to save the JSON to external memory/storage.

There was a side effect I should've foreseen though. Pulling data took orders of magnitude longer than on a host. Several minutes on the ESP32 versus a host machine. The `espn_api` fetches a lot of data I don't need (league transactions, league settings, etc.) so I decided to abandon porting and make handwritten calls to retrieve the minimum information needed.

### Hand-written GET requests

The main ESPN endpoint is `https://lm-api-reads.fantasy.espn.com/apis/v3/games/ffl/seasons/2026/segments/0/leagues/<league_id>/`. You can modify the data returned with URL[^11] parameters. I needed `?view=mMatchup`, but `espn_api` queried `?view=mMatchup&view=mTeam&view=mRoster&view=mSettings&view=mStandings`. You'd think reducing the fetched information would speed up parsing the response. It did not. Or at least not less than minutes.

I even tried to increase the the size of the chunks read from 32 bytes to a couple megabytes and that did not make a noticeable difference. There's probably room for more optimization, re: expiring football season I decided to just get things working.

### Parsing JSON Schema

To condense hours of troubleshooting, my headache is a result of three realities.

1. JSON streaming requires accessing keys in order

2. The JSON schema was inconsistent for the same type of data.

3. Accessing JSON data out-of-order was indistinguishable from accessing a key not in the schema.

Let me give a concrete example to explain.

To figure out the current scores, I had to parse through a list of all the past, current, and future matches. For example:

```json
...
4 :
    "away": {...},
    "home": {...},
    "id": 4,
    "matchupPeriodId": 1,
    "winner": "HOME"
5 :
    "away": {...},
    "home": {...},
    "id": 5,
    "matchupPeriodId": 2,
    "winner": "UNDECIDED"
...
```

I don't know if a match is currently being played until I access the `matchupPeriodId` key. But once I accessed `matchupPeriodId`, accessing anything in `away` or `home` would result in a `KeyError`. The JSON has data there, but the stream has already moved past it and cannot go back.

You might suggest accessing all the data one could possibly need in order. Remember: the JSON schema is inconsistent. For example, the schema for an past match might look like this.

```json
...
"cumulativeScore": {...},
"gamesPalyed": 0,
"pointsByScoringPeriod": {...},
"teamId": 0,
"totalPoints": 100.0,
...
```

A schema for a match still being played could look like this:

```json
...
"cumulativeScore": {...},
"gamesPalyed": 0,
"rosterForCurrentScoringPeriod": {...},
"rosterForMatchupPeriod": {...},
"rosterForMatchupPeriodDelayed": {...},
"teamId": 0,
"totalPoints": 0.0,
...
```

Notice how the `totalPoints` key is non-zero for past matches but 0.0 for currently played matches. The real-time score was in the `rosterForMatchupPeriod` object. But you probably noticed the`rosterFor...` keys only being present for matches currently being played. If I simply queried for `rosterFor...` keys, I wouldn't know if those keys were genuinely not there or if I had streamed past them. Worse, the `pointsByScoringPeriod` key disappears for matches currently being played.

This inconsistent schema made parsing real-time information very difficult. The only solution I devised was calling the ESPN API multiple times. This was simply impractical given it takes minutes to parse one call. Thus, the scoreboard is not real-time, but shows the previous week's scores. If anyone has a better implementation, pull requests are welcome at {{< tracked-anchor text="the (currently undocumented) repository." href="https://codeberg.org/extralongdivision/ff-ticker/src/branch/main" >}}

## Next Steps

Normally, I'd make a custom PCB for this board, but the fantasy season will be over by then. I probably won't get to it until next football season.

Like I said earlier, the Matrix S3 board is very similar to the Qualia board so that part of the design is already done. The biggest design lift will be in the power distribution network. Right now, I need three power cables for the whole project.

{{< figure src="images/chargers.webp" alt="USBC cable and two barrel jack chargers" >}}

The whole project needs max 48W of power to run. USB-PD[^12] can easily accomplish this. The two ICs[^13] on my radar are TUSB320 and STUSB4500. In the mean time I'm going to making video content as long as the fantasy football season is going.

{{< eld-byline >}}

{{< donations >}}

{{< series-itemization >}}

[Why are there footnotes?]({{< ref-jargon-url >}})

[^1]: United States dollar

[^2]: printed circuit board

[^3]: light emitting diode

[^4]: direct current

[^5]: insulation displacement contact

[^6]: three dimensional

[^7]: artificial intelligence

[^8]: high definition

[^9]: application programming interface

[^10]: javascript object notation

[^11]: universal resource locator

[^12]: unviversal serial bus - power delivery

[^13]: integrated circuits