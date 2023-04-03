## Background

The R project would like to create a dashboard that can help the R community quickly understand the status of translations currently achieved for the language. Discussions around this project started in the #core-translations R-Devel Slack channel.

## Related work

A now-defunct translation dashboard (seen [here](https://web.archive.org/web/20081121220205/http://www.feferraz.net/en/P/R-Project_Translation_Status)) that can only be found through the Wayback machine written Perl.

## Details of your coding project

This dashboard will highlight the current status of translations and emphasize areas of need from volunteers in the community.

Two inspirational pieces (see links below) to help motivate what we have in mind are 
1. A now-defunct version of the dashboard (seen [here](https://web.archive.org/web/20081121220205/http://www.feferraz.net/en/P/R-Project_Translation_Status) archivally) and 
2. A similar site for [GNOME Translation Teams](https://l10n.gnome.org/teams/) (e.g. for Arabic Translation Team - [Arabic](https://l10n.gnome.org/teams/ar/)).

The input data are the .po and .pot files for the development version of the R language (maintained on SVN; GitHub mirror [here](https://github.com/r-devel/r-svn), e.g. here are the [Italian translations of the `tools` package](https://github.com/r-devel/r-svn/blob/master/src/library/tools/po/it.po)). These file types are associated with the [`gettext`](https://www.gnu.org/software/gettext/) program. The [`potools`](https://github.com/MichaelChirico/potools) package is available to help work with these files from R.

Translations are also coming in via Weblate (a web interface that simplifies the translation process). In this regard, the proposed dashboard is expected to report:

*     A summary of contributions to a specific version of R for a given individual or set of individuals (e.g. people that attended a hackathon)
*     A summary of translations in the pipeline, i.e. on weblate but not committed to R sources yet
*     Weblate leaderboards over different time scales? E.g. last quarter motivates current contributors, while all-time credits all contributors.


## Skills

R, JavaScript

## Expected impact

This project has the potential to become a central tool for exploring and understanding the translation status made for particular language. Many community developers, stakeholders and organizers who are looking for translations status for a particular language could have this tool as a starting point.

Planning diversity packages require data. This tool proposes to provide a global reporting on the translation status of messages in different languages used across world-wide community. This will also recognize the efforts of regional volunteers who spend a lot of time and effort to translate a message to a particular language.

This project hopes to build the framework for proper monitoring of the R translations status. It will also help to track what more efforts can be made to a particular language to increase its translated messages count and reduce its untranslated/fuzzy messages count.

## Mentors

- EVALUATING MENTOR: Ben Ubah (ubah.ben22@gmail.com) is the primary maintainer of R Community Explorer, an R package author, GCI mentor and has prior GSoC experience. He is also a part of the global organizing committee (Technology) for useR! 2021

- SECOND MENTOR: Michael Chirico (michaelchirico4@gmail.com) is a translation expert and author of the [potools](https://cran.rstudio.com/web/packages/potools/index.html) R package


## Tests

Contributors, please do one or more of the following tests before contacting the mentors above.

- Easy: NA
- Medium: Show evidence of knowledge of flexdashboard (past work done or a basic flexdashboard that is styled using CSS - a sidebar layout)
- Hard: install `potools` R package and provide a simple example of using it.

## Solutions of tests

Contributors, please post a link to your test results here.


- Youcef Amine MECHKAK, [medium test](https://github.com/youcefMchkk/medium_test_Translation_Status), [hard test](https://github.com/youcefMchkk/hard_test_Translation_Status) 
- [Shrish Shete](https://github.com/shrish-shete20),[TESTS RESULT](https://github.com/shrish-shete20/GSOC/tree/main)
- [Sarah Lauser](https://github.com/saritonin) · flexdashboard [Rmd code](https://github.com/saritonin/r-track-translation-status/blob/main/flexdashboardExample.Rmd) and [live on shinyapps.io](https://saritonin.shinyapps.io/r-track-translation-status/) · potools [R code](https://github.com/saritonin/r-track-translation-status/blob/main/potoolsExample.R), [Rmd code](https://github.com/saritonin/r-track-translation-status/blob/main/potoolsDashboard.Rmd) and [live on shinyapps.io](https://saritonin.shinyapps.io/potoolsDashboard/)