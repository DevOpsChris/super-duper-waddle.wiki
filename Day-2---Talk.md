<!-- TOC START min:1 max:3 link:true update:true -->
  - [Keynote](#keynote)
  - [UMAP: Uniform Manifold Approximation and Projection for Dimension Reduction](#umap-uniform-manifold-approximation-and-projection-for-dimension-reduction)
  - [Detecting Anomalies Using Statistical Distances](#detecting-anomalies-using-statistical-distances)
  - [EarthSim: Flexible Environmental Simulation Workflows Entirely Within Jupyter Notebooks](#earthsim-flexible-environmental-simulation-workflows-entirely-within-jupyter-notebooks)
  - [Jupyter Notebook Driven Development with PYNT (PYthon iNTeractive)](#jupyter-notebook-driven-development-with-pynt-python-interactive)
  - [Sneaking Data into Containers with the Whole Tale](#sneaking-data-into-containers-with-the-whole-tale)
  - [Cloudknot: A Python Library to Run your Existing Code on AWS Batch](#cloudknot-a-python-library-to-run-your-existing-code-on-aws-batch)
  - [Binder 2.0: The Next Generation of Reproducible Scientific Environments with repo2docker and BinderHub](#binder-20-the-next-generation-of-reproducible-scientific-environments-with-repo2docker-and-binderhub)
  - [PyDasl](#pydasl)

<!-- TOC END -->



## Keynote

The Carpentries / software carpentry / [data carpentry](https://datacarpentry.org/)

Thing          | Explanation
---------------|-------------
rating         | easy.
lecture missed | n/a

The theme of both days talkes concern themselves about how to treat
developers and the software development process in the scientific community.

We've seemed to solve this process in the corporate community with agile,
and strictly sticking with agile as best as possible.

It seems the open source community is strapped to time to get useful
libraries out and can't focus on good coding practices and software
releases.

Is this something we can make a talk at the scipy 2019 conf?  If we do
go?  Magnum API is slowly becoming research focused from being mostly a
software dev / dev ops shop that built special packages.  Something to
potentially consider.

Actually maybe not.  Day 2 Keynote is doing a solution to it, it looks
phenomenal as a great start.

Seems like an interesting way to start diving into data science from
software development.  This approach "sounds" like it's a good start.  It's
based to the bio/medical/geo/astronomy research fields.  Not as useful for
our field of focus, but it's a way to see how to help others learn inn
other fields, like SecOps.

## UMAP: Uniform Manifold Approximation and Projection for Dimension Reduction

Thing          | Explanation
---------------|-------------
rating         | over my head in 3 minutes.  Attempting to follow along.
lecture missed | n/a
website        | https://github.com/lmcinnes/umap

- guy is a pure mathematician (Doctorate) and breaking into the development
space.
- this software is a POC, so nothing in production or streamlined.
- What is Dimension Reduction?
    - find the latent features in your data
    - take something that's high dimension to reduce it down
    - Neighbor graphs
- umap builds mathematical theory to justify graph base approach

- (opinion) rapidly becomes irrelevant to our work with the given examples.
  thought this would help with so many unique samples of a feature.
  something we have problems with in our datasets with dlp.

  **This is HIGH mathematics.**

- Does talk about nearest neighbors ALOT.  It may somehow have some sort of relevancy with the data.  But how?

- numba helps, and makes things CLEANER
    - t-SNE vs UMAP
        - UMAP wins everytime.
- this is good as a place in the pipeline to reduce the number of unique
  items in a feature
- combine spaces with different metrics
-

## Detecting Anomalies Using Statistical Distances

Thing          | Explanation
---------------|-------------
rating         | **Advanced ML.** Over my head in 30 seconds. Stats grpahs and mathemtic formulas.
lecture missed | n/a
website        | https://dtdg.co/statistical-distances

- guy talks FAST.
- missed the first two minutes.  They give NO room for breaks.  3-5
  minutes is not enough
- testing with Ho(null hypot)..... something else.  Lost in sea of info
- go watch video if you're interested.

## EarthSim: Flexible Environmental Simulation Workflows Entirely Within Jupyter Notebooks

Thing          | Explanation
---------------|-------------
rating         | fun.
lecture missed | n/a
website        | https://earthsim.pyviz.org

- Really cool.
- Mapping tools
    - uses extensive js.  Get map, nothig big, however points and lines on
      the maps are drawn on the map and then saved to python and other
      graphs
    - then excel like tables and sheets are created bade on the points
      drawn and picked on the map.

## Jupyter Notebook Driven Development with PYNT (PYthon iNTeractive)

Thing          | Explanation
---------------|-------------
rating         | easy.
lecture missed | n/a
website        | https://github.com/ebanner/pynt <br /> https://www.reddit.com/r/emacs/comments/88ocrj/pynt_python_interactive_a_minor_mode_for_getting/

- concept is great. Sole developer and user of project.
- PyNT allows you to identify part of code selected and runs it.
- emacs
- gives it jupyter notebook in your text editor
- it does jupyter notebook management, autogens notebook in the current
  directory
- runs all the cells in the terminal
- code regions
    - runs portions of the code in emacs , import/function levels
- if doc functions, it markdowns it in the notebook
- codelifting
    - stuff can go wrong: put it in the try/except block but it's hidden
    - you can raise the exception/code running to see the intermediate
      data
    - for loops
- breakpoints
- if it crashes
    - then it explains the crash and tries to explain how to prevent it
      from crashing again.
- early lessons
    - makes it eays to write bad code
    - it's easy to get tunnel vision
    - barrier entry to barrier is high.
- other tools
    - pycharm
    - Hydrogen(Atom)

## Sneaking Data into Containers with the Whole Tale

Thing          | Explanation
---------------|-------------
rating         | medium. new concepts for storing slices of data in a story.
lecture missed | n/a
website        | http://wholetale.org <br /> https://github.com/whole-tale

- project name Whole Tale
- collections of Jupyter Notebook journeys preserved when working on data
  progress.
- many sci experiement are very difficult to reproduce, and get originial
  results
  - works to capture and preserve the journmey towards discovery rather
  than just
- living publication that can be shared and replayed.
- tale
    - data drive
    - front end
    - docker container
- like Binder. http://mybinder.org
- uses or references to Girder, Data Management System(platform)
    - shoves the data objects to WholeTail as a db object

## Cloudknot: A Python Library to Run your Existing Code on AWS Batch

Thing          | Explanation
---------------|-------------
rating         | easy, pretty good talk.
lecture missed | n/a
website        | https://richford.github.io/scipy2018-cloudknot-talk/#/cover <br />

- Cloudknot is slower to run when vs Dask and others.  **However** it
  takes an afternoon to implement when vs other taking 6 months
- Favors development time over execution time
- have a love for python ipython/notebook/console
- have a love for aws
    - though it has a learning curve
    - overhead and provisioning resources
    - choosing right instance
- **Challenge** reap the benefits of aws and python
- picloud and pywren good attempts, but failed
- build cloudknow on aws batch
- AWS Batch web console can't be automated????? <---- fake news
- must import deps inside functions

## Binder 2.0: The Next Generation of Reproducible Scientific Environments with repo2docker and BinderHub

Thing          | Explanation
---------------|-------------
rating         | easy. High level excitement of collaboration possibilties
lecture missed | n/a
website        | [https://bit.ly/scipy-2018-binder](slideshow) <br /> http://mybinder.org

- practical reproducibility: enabling others (and yourself) to reproduce
  results without difficulty
- the need: open-source, community driven tools to combine these pieces.
    - all platforms jupyter, docker, etc... to replay
- What it is: Built with 100% open source technology. Fork and deploy
  anywhere
- What it uses: Modern technology in cloud orchestration (Kubernetes),
  interactive computing (Jupyter), scientific computing (the
  open-science ecosystem)
- Who it’s for: Researchers, educators, data scientists, communicators
- What it does:
    - creates reproducible containers from repositories (repo2docker)
    - generates user sessions that serve these containers (JupyterHub)
    - provides an interface to create, share, and use these sessions
      (BinderHub)
    - demonstrates the above as a free public service/tech demo
      (mybinder.org)
- binder from user's perspective: live demo, and video on slideshow
- Build deterministic containers for data science
- creates docker image that you can push to repo and downloadable for
  others
    - `pip install repo2docker`
- jupyterhub + kubernetes
    - deploys notebook (web) servers
    - scalable interactive computing
- Binderhub
    - brings it all together
    - we can deploy our own jupyterhub and binderhub
- Large and growing community
- What's NEXT for Binder?
    - Sustainability and Federation
        - share costs across instituions
        - centralized hub for discoverability
    - Growing Open Source Connections
        - don't make people learn a new thing, co-op preexisting workflow
          in the scientific community
        - Growing a community of deployers + users

## PyDasl
Thing          | Explanation
---------------|-------------
rating         | easy and overview, analytics was tougher to understand. 9 out of 11
lecture missed | n/a
website        | N/A

- High level abstraction of GPU programming in python.
- Integration with Spark
- Sits on top of Numpy, Pandas, Nvida nvGraph
- Built in Analytics (shortest paths, edge nodes, pagerank, community structure within graphs, etc.)
-



nothing

nothing

nothing

nothing

nothing

nothing

nothing

nothing

nothing

nothing

nothing

nothing

nothing
