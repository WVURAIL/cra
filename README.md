# Classroom radio astronomy

Activities for middle and high school classes, with worksheets and teacher notes. Most of them need no telescope.

**Who it is for:** teachers who are planning a class. To learn the subject yourself, see [dspira](https://github.com/WVURAIL/dspira/tree/new-site).

**Where to read it:** [rail.wvu.edu/dspira/teach](https://rail.wvu.edu/dspira/teach/) lists the activities and what each one needs. Come here to change one, or to add your own.

**Related:** some activities use a horn telescope. [dspira-lessons](https://github.com/WVURAIL/dspira-lessons/tree/new-site) shows how to build one.

John Makous started this repository in 2018 for teachers who want radio astronomy in their classrooms. Tad Herman, Howard Chun and John Makous wrote these activities.

## What is here

| Path | What it is |
| --- | --- |
| [pages/teach.md](pages/teach.md) | The page for teachers: where to start, and what the lessons need |
| [_posts](_posts/) | The classroom activities |
| [assets/worksheets](assets/worksheets/) | Worksheets, as PDF and Word. Most have no answer key. [For teachers](https://rail.wvu.edu/dspira/teach/#answers) lists the ones that have answers |
| [_data/teaching_documents/classroom.json](_data/teaching_documents/classroom.json) | The list of worksheets on the downloads page. Add a new worksheet here too |
| [assets/lessons](assets/lessons/) | Teacher notes and background handouts |
| [assets/templates](assets/templates/) | Word and PowerPoint templates for new material |
| [lesson-examples/velocity-curve](lesson-examples/velocity-curve/) | The notebook and sample data of the velocity curve lesson |
| [images](images/) | Pictures, in one folder per topic |

## Which repository do you need?

Each part of the lab's telescope projects has a page on the website and a repository:

| You want to | On the website | Repository |
| --- | --- | --- |
| Teach a class with ready activities and worksheets | [For teachers](https://rail.wvu.edu/dspira/teach/) | **This one** |
| Learn the subject, from signals to observations | [Course](https://rail.wvu.edu/dspira/course/) | [dspira](https://github.com/WVURAIL/dspira/tree/new-site) |
| Build a horn telescope and observe with it | [Build a telescope](https://rail.wvu.edu/dspira/start/) | [dspira-lessons](https://github.com/WVURAIL/dspira-lessons/tree/new-site) |
| Run the telescope software, or use its GNU Radio blocks | [Telescope software](https://rail.wvu.edu/dspira/software/) | [gr-radio_astro](https://github.com/WVURAIL/gr-radio_astro/tree/new-site), where the package is called gr-rail |
| Make the telescope's amplifier | [Amplifier](https://rail.wvu.edu/dspira/hardware/) | [os_radio_astro_hw](https://github.com/WVURAIL/os_radio_astro_hw/tree/new-site) |
| Read what other telescope builders made and measured | [LightWork memos](https://rail.wvu.edu/lightwork/) | [lightwork](https://github.com/WVURAIL/lightwork/tree/new-site) |
| See how a search for pulsars works | [Pulsar search](https://rail.wvu.edu/dspira/research-examples/) | [gr-transient](https://github.com/WVURAIL/gr-transient/tree/new-site) |
| Change the website itself | [rail.wvu.edu](https://rail.wvu.edu/) | [rail.wvu.github.io](https://github.com/WVURAIL/rail.wvu.github.io) |

[This picture](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/.github/REPOSITORIES.md) shows how they fit together.

## Two versions

- **`new-site`**, this branch, is the current version.
- **`main`** is the original site from 2018, online at [wvurail.org/cra](https://wvurail.org/cra/). Lesson plans, papers and other websites link to it, so it gets fixes only.

Never merge one into the other.

The activities first appeared on [wvurail.org/dspira-lessons](https://wvurail.org/dspira-lessons/), which still has the original versions.

## Change something

1. Edit the file on this branch. For a pull request, choose `new-site` as the base; GitHub suggests `main`.
   To correct a worksheet, change its Word file, export the PDF again under the same name, and put both in one pull request.
2. A check builds the whole website with your change.
3. After the merge, the page is online within a day.

You do not need a GitHub account for this. You can email a correction or a draft to rail@wvu.edu.

To work on your own computer, download only this branch:

```sh
git clone --branch new-site --single-branch https://github.com/WVURAIL/cra.git
```

[The contributor guide](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/dspira/CONTRIBUTING.md) explains how to add an activity or a worksheet.
[This page](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/dspira/README.md#preview-the-site) shows how to preview the website with your copy of this branch: add `--classroom` and the name of its folder.

Everything here is public. Keep student records and restricted answer keys in your school's own system.

## License

MIT, see [LICENSE](LICENSE). Keep the author credits in the worksheets and handouts.
