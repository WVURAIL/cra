---
layout: page
title: For teachers
permalink: /teach/
redirect_from: /cra/
meta_description: "Plan a radio astronomy class with DSPIRA. Choose activities for your equipment, review teacher notes, prepare downloads, and share classroom materials."
lead: For teachers who are planning a class. Find an activity that fits your equipment, and download its worksheets.
---

This page shows where to start with the equipment that your class has. Then it lists what each lesson on astronomy, signal processing and observing needs.
[All lessons]({{ '/all/' | relative_url }}) also has the ones on building and setting up a telescope. To learn the subject yourself first, take the [course]({{ '/course/' | relative_url }}).

**Short of time?** Start with [How fast are we moving?]({{ '/how-fast-are-we-moving/' | relative_url }}) It is an introduction for middle or high school, and there is a version for physics classes.
Students need internet access and a calculator. The basic worksheet has four pages. It has no answer key, so work through it before class.
Review scientific notation and the circumference of a circle first. The teacher notes say that a 7th grade class may need much more time than a 12th grade class.

## Choose by equipment

| Your class has | Start here | Prepare first |
|---|---|---|
| A web browser | [Build a wave from harmonics]({{ '/fourier/' | relative_url }}) | Try removing a tone and drawing a wave. Audio is optional. |
| Internet access and a calculator | [How fast are we moving?]({{ '/how-fast-are-we-moving/' | relative_url }}) | Choose a worksheet level and read the teacher notes. There is no answer key. |
| A printer | [Electromagnetic spectrum worksheet]({{ '/teaching-resources/' | relative_url }}#electromagnetic-spectrum) | Print the worksheet, one page. The answer key is a separate file. |
| A printer and scissors | [Find hidden periods in noisy graphs]({{ '/making-waves-with-fourier-series/' | relative_url }}#classroom-materials) | Print the graphs and masks at 100%. Do not hand out the first page or the activity plan, because both give the answers. |
| Computers with GNU Radio, a free program for working with signals | [Signals and sound lab]({{ '/dsp-lab-introduction/' | relative_url }}) | [Install GNU Radio]({{ '/installing-gnu-radio/' | relative_url }}) on each computer. The steps are for Ubuntu Linux. Then try the first exercise. |
| Time and workspace for construction | [Build a telescope]({{ '/start/#build' | relative_url }}) | Review parts, costs, tools, and software compatibility. |
| A working horn telescope | [Observe the radio sky]({{ '/categories/observing/' | relative_url }}) | Check setup, calibration, and data storage. |
{: .whole-words}

The tables below show what each lesson needs. Most worksheets have [no answer key](#answers). You can also list [the lessons with an activity for a class without a telescope]({{ '/all/' | relative_url }}?no_telescope=1). Some of those need software.

## Choose by topic

Each table follows the order of the lessons. **You need** is the least you need for the main activity. The lesson page lists everything.
Where a lesson or its teacher notes name a school level, it is below the title.

{% assign topics = 'Astronomy,Digital signal processing,Observing' | split: ',' %}
{% for topic in topics %}
### {{ topic }}

<table class="whole-words">
<caption class="visually-hidden">{{ topic }} lessons, what they need and their handouts</caption>
<thead><tr><th scope="col">Lesson</th><th scope="col">You need</th><th scope="col">Handouts</th></tr></thead>
<tbody>
{% assign lessons = site.categories[topic] | sort: 'order' %}
{% for lesson in lessons %}
<tr>
<th scope="row"><a href="{{ lesson.url | relative_url }}">{{ lesson.title }}</a>{% if lesson.level %}<br><span class="small fw-normal">{{ lesson.level }}</span>{% endif %}</th>
<td>{{ lesson.needs | default: lesson.equipment }}</td>
<td>{% if lesson.handouts %}{% assign lists = lesson.handouts | join: ',' | split: ',' %}{% for list in lists %}{% assign name = 'Download' %}{% if lists.size > 1 %}{% assign name = list | replace: '-', ' ' | capitalize %}{% endif %}<a href="{{ '/teaching-resources/' | relative_url }}#{{ list }}" aria-label="{{ name }}: handouts for {{ lesson.title | escape }}">{{ name }}</a>{% unless forloop.last %}<br>{% endunless %}{% endfor %}{% if lesson.answers %}<br><span class="small">{{ lesson.answers }}</span>{% endif %}{% else %}None{% endif %}</td>
</tr>
{% endfor %}
</tbody>
</table>
{% endfor %}

The [simple spectrometer worksheets]({{ '/building-a-simple-spectrometer/' | relative_url }}) introduce GNU Radio step by step.
The [drift scan exercise]({{ '/course/' | relative_url }}#read-the-drift-scan) uses archived Green Bank Telescope observations from 2017. Students can work from saved plots with a calculator.

## Plan more than one lesson {#units}

| Sequence | Time | You need |
|---|---|---|
| [Measuring the Earth's speed around the Sun]({{ '/measuring-earths-orbital-speed/' | relative_url }})<br>High school | One to two weeks, as its teacher notes suggest | Worksheets, a ruler, a protractor, a browser and a spreadsheet. Telescope data are supplied, and so is a protractor to print |
| [Velocity curve of the Milky Way]({{ '/milky-way-velocity-curve/' | relative_url }})<br>Advanced high school and college | Spread over a semester, as its unit outline suggests | A working horn telescope, a computer and Stellarium |
| [Course]({{ '/course/' | relative_url }})<br>Written for high school teachers | Seven labs. No class time has been confirmed | GNU Radio for most labs. Some labs also need a receiver or a telescope |
{: .whole-words}

For middle school, start with [How fast are we moving?]({{ '/how-fast-are-we-moving/' | relative_url }}) Then use the coordinate and Stellarium activities in [Tools for observational astronomy]({{ '/observation-planning-tools/' | relative_url }}). Their teacher notes say middle or high school.

## Answers {#answers}

These downloads have answers:

- the [electromagnetic spectrum worksheet]({{ '/teaching-resources/' | relative_url }}#electromagnetic-spectrum), in its answer key
- the [hidden periods activity]({{ '/teaching-resources/' | relative_url }}#fourier-series), on the first page of its graphs and masks and in the activity plan
- the [introduction to the horn telescope]({{ '/teaching-resources/' | relative_url }}#velocity-curve), in the discussion guide, for some of the questions

The other worksheets have no answer key. Work through them before class.

## Download and adapt materials

Find all [printable and editable teaching materials]({{ '/teaching-resources/' | relative_url }}) in one place.
Download Word files for worksheets and guides, or PowerPoint files for presentations.
Lesson pages link directly to the printable PDFs.

Browse [notebook examples]({{ '/notebooks/' | relative_url }}) for Python code and saved plots.
Download a notebook from its preview page to adapt it for your class.

## Get the software and build the telescope

| You want to | Go to |
|---|---|
| Run the GNU Radio labs | [Install GNU Radio]({{ '/installing-gnu-radio/' | relative_url }}). Labs 1 to 5 do not need gr-radio_astro. |
| Run the telescope | [Install gr-radio_astro]({{ '/install-software/' | relative_url }}), our package for GNU Radio. It includes the classroom flowgraphs. |
| Build the horn and the stand | [Horn construction]({{ '/categories/horn-construction/' | relative_url }}) |
| Build or buy the amplifier | [Amplifier options]({{ '/lna/' | relative_url }}). To make your own, see [Amplifier]({{ '/hardware/' | relative_url }}). |
| Ask for a receiver and an amplifier | [Telescope kits]({{ '/kits/' | relative_url }}) |
| See what others built and measured | [LightWork memos]({{ site.lab_url }}/lightwork/) by Glen Langston and others |

## Prepare for class

Open **Equipment and preparation** near the top of each lesson for activity-specific requirements.
These notes summarize the written activities. They identify software-only exercises, receiver requirements, and optional alternatives.

1. Open every worksheet, video, and download you plan to use.
2. Choose the tasks that fit your students' preparation.
3. Check equipment access and any installation permissions.
4. Work through the selected tasks and allow time for questions and setup.

Most lessons have no confirmed classroom time. Plan from your selected tasks instead of assuming a whole topic fits one class.
Allow setup time separately from student activity time. We have not tried every activity with a class or with a telescope, so try it yourself first.
For telescope sessions, review [software compatibility]({{ '/software/' | relative_url }}) before scheduling observations.

## Share or ask

[Contribute an activity]({{ '/contribute/' | relative_url }}) using an ordinary document and email. GitHub is optional.
Send preparation notes, equipment requirements, and classroom timings when available.

Did you find a mistake in a worksheet? Email [rail@wvu.edu](mailto:rail@wvu.edu) with the address of the page and the correction.
For questions, use the same address or [ask the community]({{ '/forum/' | relative_url }}).
