At first - thanks for supporting this project, much appreciated!

To keep things clean and avoid chaos, please follow this simple branch workflow if you want help us developing the integration further.

## Branch structure

<br/>

```mermaid

    %%{init: {"themeCSS": ".nodeLabel, .nodeLabel p, .edgeLabel, .edgeLabel p { font-size: 10px !important; line-height: 1.2 !important; background-color: transparent !important; } .labelBkg { background-color: transparent !important; } .edgeLabel rect { fill: transparent !important; opacity: 0 !important; } "}}%%

    flowchart TB

    main["<b>:main branch</b>
    Holds current release
    Locked - *NO* PR's!"]

    develop["<b>:develop branch</b>
    central mergepoint,
    development + beta code
    Fork from here!"]

    main ~~~ develop
    develop -.->|New release only:<br/>Fast Forward merging.| main

    develop_tom[":develop_tom
    working branch

    my changes go here"]

    develop_you["<b>:develop_you</b>
    your working branch
    (made from :develop)
    → your changes here ←"]

    develop_someone[":develop_someone
    working branch

    their changes go here"]

    develop_sometwo[":develop_sometwo
    working branch

    their changes go here"]

    develop <-.->|My changes| develop_tom
    develop <-.->|Your PR's| develop_you
    develop <-.->|Their PR's| develop_someone
    develop <-.->|Their PR's| develop_sometwo

    style main stroke:red,color:red
    style develop stroke:green,color:green
    style develop_you stroke:green,color:green
```

## Contributions: Step-by-step

- **Fork this repository first**<br/>
  Please fork the repository and do your work in your own copy.

- **Create your own working branch**<br/>
  Create your branch based on `develop` (select develop branch, then create your own working branch from it).

      git checkout develop
      git pull
      git checkout -b develop_yourname

- **Keep your branch up to date**<br/>
  Before opening or updating a PR, please sync your branch with the latest `develop`.

- **Always create your pull request against `develop`**<br/>
  All new features, fixes and experiments must go into `develop` first. The `main` branch is configured to auto-reject direct PR's.

- **Please enable editable pull requests**<br/>
  When opening the PR, keep **Allow edits by maintainers** enabled. This makes it much easier to help with small fixes, cleanup or merge conflicts.

- **Keep your branch focused**<br/>
  One topic per pull request is much easier to review than one huge mixed change.

- **Short description helps a lot**<br/>
  Please briefly describe what you changed, why you changed it, and whether you already tested it.

**And again: Thank you for contributing!!!**
