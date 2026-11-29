---
date: '2026-11-28 03:20:03 +0000 UTC'
draft: false
title: 'Should We Stitch These Planes Together?'
#
# EDIT THESE
#
author: 'Extra Long Division'
tags: ['memes', 'video', 'vertical-video', 'hunger-games']
# description: 'I forgot to fill out the description.'
# URL is based off the filename
canonicalURL: 'https://extralongdivision.com/microblogs/ceasar-flickerman-unintentional-antenna/'
# author: ["Me", "You"] # multiple authors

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
   image: "cover.webp" # image path/url
   alt: "Ceasar Flickerman from the Hunger Games movies with a antenna image poorly photoshopped onto his face" # alt text
#    caption: "<text>" # display caption under cover
   relative: true # when using page bundles set this to true
#    hidden: true # only hide on current single page
# editPost:
#    URL: "https://github.com/<path_to_repo>/content"
#    Text: "Suggest Changes" # edit text
#    appendFilePath: true # to append file path to Edit link
---

{{< written-by-a-human >}}

Another meme. Explanation under the video for those confused.

{{< video-js src="https://cdn.extralongdivision.com/microblogs/ceasar-flickerman-unintentional-antenna/media/master.m3u8" >}}

PCBs[^1] are made with layers of copper foil called "planes". These copper planes can become unintentional antennas if they are not properly connected.

The cause is parasitic capacitance and inductance. Real conductors have self-inductance and self-capacitance that worsens the longer the transmission line. Therefore, large surface areas of copper radiate and conduct noise within a PCB. The cure are stitching vias. Vias connect signals on PCB layers and, when placed at regular intervals, prevent unintentional antennas.

{{< eld-byline >}}

{{< donations >}}

{{< series-itemization >}}

[Why are there footnotes?]({{< ref-jargon-url >}})

[^1]: printed circuit boards
