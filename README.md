# Classroom radio astronomy

Activities for high school classes, with worksheets, answer keys and teacher notes. Most of them need no telescope.

**Who it is for:** teachers who are planning a class.

**Where to read it:** [rail.wvu.edu/dspira/teach](https://rail.wvu.edu/dspira/teach/) lists the activities and what each one needs. Come here to change one, or to add your own.

John Makous started this repository in 2018 for teachers who want radio astronomy in their classrooms. Tad Herman, Howard Chun and John Makous wrote these activities, from 2020 on.

## What is here

| Path | What it is |
| --- | --- |
| [pages/teach.md](pages/teach.md) | The page for teachers, with every lesson by topic |
| [_posts](_posts/) | The classroom activities |
| [assets/worksheets](assets/worksheets/) | Worksheets and answer keys, as PDF and Word |
| [assets/lessons](assets/lessons/) | Teacher notes and background handouts |
| [assets/templates](assets/templates/) | Word and PowerPoint templates for new material |
| [lesson-examples/velocity-curve](lesson-examples/velocity-curve/) | The notebook and sample data of the velocity curve lesson |
| [images](images/) | Pictures, in one folder per topic |

## Which repository do you need?

The lab's telescope projects are in eight repositories, one for each purpose:

| You want to | Repository |
| --- | --- |
| Teach a class with ready activities and worksheets | **This one** |
| Take the whole course, from signals to observations | [dspira](https://github.com/WVURAIL/dspira/tree/new-site) |
| Build a horn telescope and observe with it | [dspira-lessons](https://github.com/WVURAIL/dspira-lessons/tree/new-site) |
| Run the telescope software, or use its GNU Radio blocks | [gr-radio_astro](https://github.com/WVURAIL/gr-radio_astro/tree/new-site), where the package is called gr-rail |
| Make the telescope's amplifier | [os_radio_astro_hw](https://github.com/WVURAIL/os_radio_astro_hw/tree/new-site) |
| Read what other telescope builders made and measured | [lightwork](https://github.com/WVURAIL/lightwork/tree/new-site) |
| See how a search for pulsars works | [gr-transient](https://github.com/WVURAIL/gr-transient/tree/new-site) |
| Change the website itself | [rail.wvu.github.io](https://github.com/WVURAIL/rail.wvu.github.io) |

[This chart](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/.github/REPOSITORIES.md) shows how they are related.

## Two versions

- **`new-site`**, this branch, is the current version.
- **`main`** is the original site from 2018, online at [wvurail.org/cra](https://wvurail.org/cra/). Lesson plans, papers and other websites link to it, so it gets fixes only.

Never merge one into the other.

The activities first appeared on [wvurail.org/dspira-lessons](https://wvurail.org/dspira-lessons/), which still has the original versions.

## Change something

1. Edit the file on this branch. For a pull request, choose `new-site` as the base; GitHub suggests `main`.
2. A check builds the whole website with your change.
3. After the merge, the page is online within a day.

You do not need GitHub for this. You can email a correction or a draft to rail@wvu.edu.

To work on your own computer, download only this branch:

```sh
git clone --branch new-site --single-branch https://github.com/WVURAIL/cra.git
```

[The contributor guide](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/dspira/CONTRIBUTING.md) explains how to add an activity or a worksheet.
[This page](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/dspira/README.md#preview-the-site) shows how to preview the website with your copy of this branch: add `--classroom` and the name of its folder.

Everything here is public. Keep student records and restricted answer keys in your school's own system.

## License

MIT, see [LICENSE](LICENSE). Keep the author credits in the worksheets and handouts.
