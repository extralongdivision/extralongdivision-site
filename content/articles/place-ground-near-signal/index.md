---
date: '2026-12-28 16:00:45 +0000 UTC'
draft: false
title: 'Place Ground Near Signal'
#
# EDIT THESE
#
author: 'Extra Long Division'
tags: ['signal-integrity', 'return-path']
# description: 'I forgot to fill out the description.'
# URL is based off the filename
canonicalURL: 'https://extralongdivision.com/articles/place-ground-near-signal/'
# author: ["Me", "You"] # multiple authors
weight: 2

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

You've probably heard advice to keep your return paths short. A textbook will say large current loops emit RF[^1]. That's true, but here's a real world consequence I ran into first hand while working on my [Dragon Ball Radar's display]({{< ref "projects/dbz-radar/dbz-radar-devlog-1/#display" >}}).

Said display didn't work at first. Ultimately the problem was an incorrectly programmed I2C[^2] address. But the following oscilloscope trace made me think otherwise.

{{< figure src="images/noisy-signal.webp" alt="screenshot of bad waveform" caption="This is my best replica of the bad waveform. Reproducing it exactly was difficult." >}}

That's an RGB666[^3] signal leaving an ESP32-S3. It's supposed to be a square wave, not a sawtooth wave. Compare the above trace to the reference design.

{{< figure src="images/clean-signal.webp" alt="screenshot of a clean clock waveform" >}}

The reference design has a faster rise time and settling time. Clearly it routed the RGB666 signals better than my custom PCB[^4]. Or did it?

I'll skip the rabbit hole I fell down and say: my oscilloscope probe wasn't properly grounded.

I probed the reference design like this.

{{< figure src="images/good-probing.webp" alt="oscilliscope touching a PCLK series resistor and the ground clip touching the ESP32 RF shield" caption="the ESP32's shield is connected to ground." >}}

I probed my custom board like this.

{{< figure src="images/bad-probing.webp" alt="Oscilliscope touching a PLCK series resistor and the ground clip touching a mounting hole" caption="The mounting holes are tied to ground." >}}

Signal integrity enthusiasts might be asking, "Why in the world would you attach ground so far away from the transmitter?!" My response, while not electrically sound, is practical: I could probe hands free if I used a grounded mounting hole. All ground is zero volts right? Right!?

At low frequencies we cam assume that. The impedance mismatch between different ground points is negligible near 0 Hz. But the display clock frequency is 38 MHz. At these frequencies, _reactance_ is the dominant term when calculating impedance.

You can intuit this phenomenom by visualizing the current loops. Below is the return path when the ground clip is attached to a mounting hole.

{{< figure src="images/bad-path.webp" alt="red arrows showing return path of oscilliscope probe" >}}

Notice how the return current has to traverse across the PCB to return to the ESP32. Compare that to the path when the clip touches the ESP32 shield.

{{< figure src="images/good-path.webp" alt="red arrows showing return path of oscilliscope probe" >}}

The return path flows underneath the signal when the probe's ground clip is on the ESP32 (because an unbroken ground plane is underneath the signal). When a mounting point is a reference, conventional current goes into the probe, leaves out the ground clip, and travels back to the ESP32. This second probing style creates a larger loop and thus an antenna.

The headache this caused could've been avoided during schematic capture. As a designer, I should know that high frequency signals need small return loops. I could've avoided this headache if I added ground test points specifically for the RGB666 signals.

Do me a favor, and do better than me.

{{< eld-byline >}}

{{< donations >}}

{{< series-itemization >}}

[Why are there footnotes?]({{< ref-jargon-url >}})

[^1]: radio frequency

[^2]: inter-intergrated circuit protocol

[^3]: six red, six green, six blue

[^4]: printed circuit board