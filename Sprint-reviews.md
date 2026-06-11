# Sprint ending 06/11/2026
* ccsdspy release done, Josh blocked on spac-kit release, Thomas will unblock with authorization
* SWOT blocked because questions on the packet description, and github action not accessible in the JPL github --> asked questions to the SWOT Point of Contact and asked if we can host the swot plugin where the github actions can be used.
* Extract the documentation of SPAc-kit in their own web pages (Add-on to CCSDSpy, scipy/numpy, flask/django): Done except the scipy/numpy comparison
* Heliophysics Python Community 06/29: Ready
* JPL Section 242 presentation: TODO
* Conference in Denver October: need to find other opportunities because call for abstract is closed in this conference.
* Report to be written for JPL and NASA HQ


# Sprint ending 06/04/2026

Demos:
* Documentation update:
    * documentation on ccsdspy github.io pages
    * europa-clipper plugin documentation update
    * spac-kit readme update
    * template update
* SWOT integration

Remaining actions:
* Extract the documentation of SPAc-kit in their own web pages (Add-on to CCSDSpy, scipy/numpy, flask/django)
* Heliophysics Python Community 06/29
* JPL Section 242 presentation
* Conference in Boulder October
* Report to be written for JPL and NASA HQ










# Sprint ending 05/21/2026
Demo the data sample generation tool (Josh):

* need to see how to manage the arrays especially when array shape is "expand"
* sclk could be randomized in a range, or have increasing values starting from current time...
* users would define their own data generators for the simulated packets so that the data is realistic.

Review of the closed tickets this sprint:
* plugin template progresses --> need to be explicit in spac-kit that the tools can be used without complying with the template. Espcially doc generation.

Next sprint planning, options:
- make everything look very good and complete.
   - Release a version.
   - Add a documentation in CCSDSpy pages on documentation generation. Provide a link to the europa-clipper documentation online as an example.
   - Fianlize plugin template doc
   - complete the spac-kit doc
- enable users to generate their own data randomizer, analysis


- implement for other missions:
    - SWOT (Earth Observation)
    - Find out if someone in CCSDSpy community wants to try spac-kit

- improve existing features
- start gateway to XTCE and F-Prime
    

# Sprint ending 05/07/2026

Auto-generated Documentation review

Simulated dataset generator:

* plan
* spac-ls demo
* encode packet PR review

Review of the roadmap:
* the project is on track with 1 month left for development in the project 
* 2 remaining funded tasks are not scheduled yet though:
   - integrate another mission besides Europa-Clipper in the framework, action: after the developer guides is updated and validated, Thomas can reach out to developers who have open-source packet definitions for a mission and they/we could migrate them in the Spac-Kit framework for demo.
   - outreach in workshops and conferences:
       - Daniel can introduce the Spac-Kit framework in one of the bi-weekly "python and heliophysics" workshops
       - The conference Space Software could be used https://www.spacesoftwaresummit.com/home


 

# Sprint ending 04/23/2026

Show latest version of the documentation locally

Will be published when spac-kit and europa-clipper have stable dependencies on ccsdspy

Status on encode branch, see https://github.com/CCSDSPy/SPaC-Kit/issues/58#issuecomment-4245015183

User scenario for simulated packets:

```
> spac-ls --> returns list of packet definition available`
> spac_generate {packet definition} -n {number_of_packets} --> generate packet data randomly
```



# Sprint ending 03/12/2026

[github status](https://github.com/orgs/CCSDSPy/projects/1/views/1?filterQuery=iteration%3A%40previous)

- Still working on CI consolidation
- Bug fix on packaet discovery for parser/autodoc
- Plan for next [project increment/milestone](https://github.com/orgs/CCSDSPy/projects/1/views/4)

Project funding can run until 06/15


# Sprint ending 01/29/2026

[github status](https://github.com/orgs/CCSDSPy/projects/1/views/1?filterQuery=iteration_older%3A%40previous)

- Documentation generator, second iteration (Josh)
- New doc related fields in CCSDSpy (Daniel, Josh)
- Zenodo automated (Josh)
- Communication Framework https://github.com/CCSDSPy/SPaC-Kit/issues/42 (Thomas)

Questions:
- CCSDS header ?
- Ideas for converter ?


# Sprint ending 01/08/2026, 

- F-prime contact (Thomas)
- Documentation generation trade study and design conclusion (Josh)
- Documentation generator, first iteration (Josh)
- Forecast presentation at https://gsaw.org/


