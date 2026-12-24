---
redirect_from: /MakingWavesFourier
layout: post
date:   2020-08-05
title: Making waves with Fourier series
summary: Combine tones, draw a waveform and explore how Fourier harmonics change its shape.
tags: ['School-Teachers', 'Students', 'Hobbyists']
categories: ['Digital signal processing']
order: 2
keywords: ["Fourier transform", "sound", "harmonics", "high school", "Chromebook", "worksheet"]
meta_description: "Build complex waves by adding sine and cosine signals. Use this classroom activity to explore Fourier series and how waveforms are formed."
needs: "A browser, or a printer and scissors"
handouts: "fourier-series"
equipment: "Use a browser for the interactive exercise, GNU Radio for the flowgraph, or printed graphs, masks and scissors for the paper exercise. No receiver is needed."
no_telescope: "Open the Fourier explorer in a browser and remove the third harmonic. Which peak disappears?"
preparation: "Choose a browser, software or paper activity. Review sine waves before combining harmonics."
timing: "No class time has been confirmed. The paper activity has ten graphs, so a class can share them out."
answers: "With answers"
---

[Open the Fourier explorer]({{ '/fourier/' | relative_url }}){: .btn .btn-wvu-blue}

Try the two tones first. Predict which peak disappears when you move the highest harmonic from 3 to 2. Then sketch one cycle and find the lowest setting that preserves its shape.

## Classroom materials

### On paper: find hidden periods

Students look for the periods in noisy graphs. They need the printed graphs and masks, and scissors, but no software.

[Graphs and masks to print (view PDF)]({{ site.baseurl }}/assets/worksheets/fourier-series/signal-graphs-and-masks.pdf){: .btn .btn-wvu-blue}

[Activity plan with the answers (view PDF)]({{ site.baseurl }}/assets/worksheets/fourier-series/worksheet.pdf){: .btn .btn-wvu-blue}

Print the graphs and masks at 100% so that they match in size.
Do not hand out the first page of the graphs or the activity plan, because both give the answers. The plan says "Student activity" at the top, but it is for you.

Play these two sounds when the plan asks for them:

<p id="pulse-sound">A pulse every second</p>
<audio controls preload="none" aria-labelledby="pulse-sound" src="{{ site.baseurl }}/assets/worksheets/fourier-series/pulse-every-second.wav"></audio>

<p id="noisy-pulse-sound" class="mt-3">The same pulse with noise added</p>
<audio controls preload="none" aria-labelledby="noisy-pulse-sound" src="{{ site.baseurl }}/assets/worksheets/fourier-series/pulse-with-noise.wav"></audio>

To change the pulse and noise levels, use the [2018 pulse flowgraph for GNU Radio 3.7 (download GRC)]({{ site.baseurl }}/assets/worksheets/fourier-series/pulse-sounds-2018.grc){: download=""}.

### With GNU Radio: draw waves

Students add sine and cosine waves with sliders. The teacher notes have a lesson plan. Before class, [install GNU Radio]({{ site.baseurl }}/installing-gnu-radio/) on each computer and try the file.

[Teacher notes (view PDF)]({{ site.baseurl }}/assets/lessons/fourier-series/teacher-notes.pdf){: .btn .btn-wvu-blue}

[GNU Radio file for the activity (download GRC)](https://raw.githubusercontent.com/WVURAIL/gr-radio_astro/new-site/examples/dspira/fourier-analysis/wave-explorer.grc){: .btn .btn-wvu-blue download="" data-download=""}

Open the file in GNU Radio Companion 3.10 and press Run.
