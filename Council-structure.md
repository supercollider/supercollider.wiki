The development of SuperCollider is currently organized in a council-like structure.
The source code of SuperCollider is therefore divided into several areas.
Each of these areas is assigned to one or more people who are responsible for reviewing incoming PRs and can be contacted for guidance or resolution.
This collective of people is called a _council_.

The council is expected within their area to

* review and merge PRs
* guide a discussion when discrepancies arise in an issue or PR, and provide a way to move forward. They are expected to use their judgment to ask the community, e.g. via the forum, for bigger decisions or disruptions
* guide/on boarding of new developers to provide a welcoming and sustainable environment
* merge bigger PRs (use your own judgement on what are considered bigger PRs)

There are no hard time commitments for being part of a council, but it is expected to provide an initial response within one month, and it is okay to pass the "ownership/assignment" of a PR to another person.
The council is expected to organize themselves in e.g. splitting tasks.

The council is __not__ a team to be contacted about support issues!

The origins of moving towards this structure is tracked in the forum @ https://scsynth.org/t/move-supercollider-development-into-a-council-structure/11365 and this thread can also be used to ask questions or discuss this structure.

## The councils

Names are referring to the GitHub accounts.
Names in brackets are referring to scsynth.org account names.

### Community

#### Forum

* [scysnth moderators](https://scsynth.org/g/moderators/)

#### GitHub

* [scysnth moderators](https://scsynth.org/g/moderators/)

#### Website

* [capital-G](https://github.com/capital-G/) (dscheiba) [technical]

#### Infrastructure & GH Organization

* [jrsurge](https://github.com/jrsurge/) 
* [dyfer](https://github.com/dyfer/) (MarcinP) 

### Code

#### scsynth

* [Spacechild1](https://github.com/spacechild1/) 
* [elgiano](https://github.com/elgiano/) 

#### supernova

* [Spacechild1](https://github.com/spacechild1/) 

#### server plugins

* [joshpar](https://github.com/joshpar) (josh)
* [scztt](https://github.com/scztt/) 

#### IDE/QtCollider

* [dyfer](https://github.com/dyfer/) (MarcinP) 
* [scztt](https://github.com/scztt/) 
* [jrsurge](https://github.com/jrsurge/)

#### sclang

* [JordanHendersonMusic](https://github.com/JordanHendersonMusic) (Jordan)
* [scztt](https://github.com/scztt/) 

#### Class Library

* [jamshark70](https://github.com/jamshark70/)
* [muellmusik](https://github.com/muellmusik/)
* [telephon](https://github.com/telephon/) (Julian)

#### SCDoc

* [tedmoore](https://github.com/tedmoore/)

#### CI/CD

* [dyfer](https://github.com/dyfer/) (MarcinP) 
* [capital-G](https://github.com/capital-G/) (dscheiba)

#### Linux

currently empty

#### macOS

* [capital-G](https://github.com/capital-G/) (dscheiba)
* [joshpar](https://github.com/joshpar) (josh) [signing]

#### Windows

* [Spacechild1](https://github.com/spacechild1/) 
* [jrsurge](https://github.com/jrsurge/)

#### wasm

* [capital-G](https://github.com/capital-G/) (dscheiba)

### Documentation

* [tedmoore](https://github.com/tedmoore/)
* [HotwheelsSisyphus](https://github.com/HotwheelsSisyphus) (girthrub)


## FAQ

### Do we assign PRs to people from the council?

No - PRs should only be assigned by yourself so as not to overwhelm/spam people on the council.
It is okay to ping people, but it is preferable to ping the team rather than individual people.

### Who is merging PRs?

All PRs must be approved by at least one other person than the author - this is a security measure.

Small and uncontroversial PRs such as typos and bug fixes can be merged by anyone with write access during the review process.

Bigger changes can be reviewed by anyone but should be at least reviewed by one of the council members and probably also be merged by them.
Bigger changes include e.g. adding new features to the Class Library, introducing new commands to the server, breaking backwards compatibility etc.
Council members should use their own judgement to ask the community about changes which would impact the community in a bigger manner.

If you approve a PR but do not merge it please leave a comment what are the missing steps towards a merge (e.g. "looks fine to me, but I'd like to have an additional review by X who can then also merge this PR.") so it is always clear what the next step is.

Members of a council are free to merge their own PRs after a successful review.

### How to become part of a council

The preferred method is to articulate this in a development meeting organized via the forum @ scsynth.org.
If no such development meeting is currently scheduled, consider using the forum's [development chat](https://scsynth.org/chat/c/supercollider-development/45) (you must be logged in to see and participate in the chat) or use the [Council structure forum thread](https://scsynth.org/t/move-supercollider-development-into-a-council-structure/11365).

You can start at any time by providing code review for existing PRs, which is expected so that other members can evaluate your contributions as a reviewer.

Please do not hesitate to step up here - this is a community project which flourishes by sharing work and responsibilities!

You may also be asked to become part of a council by its members based on your contributions.

### How to leave a council

If you do not have any motivation or time to participate in a council anymore, please leave a message in the [Development Chat](https://scsynth.org/chat/c/supercollider-development/45) forum or in the [Council Structure Forum Thread](https://scsynth.org/t/move-supercollider-development-into-a-council-structure/11365) and remove yourself from this Wiki page.

### I run into conflicts with the council structure

Please [contact the scysnth.org moderators](https://scsynth.org/t/supercollider-moderation/10134) about any conflicts that arise.

You are also welcome to voice concerns or propose improvements about the structure at dev meetings, in the [Development Chat](https://scsynth.org/chat/c/supercollider-development/45) of the forum, or in the [Council Structure Forum Thread](https://scsynth.org/t/move-supercollider-development-into-a-council-structure/11365).
