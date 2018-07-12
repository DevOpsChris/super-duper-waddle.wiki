<!-- TOC START min:1 max:3 link:true update:true -->
  - [Physics: A Gateway to Bayesian Deep Learning](#physics-a-gateway-to-bayesian-deep-learning)
  - [Automated ML (AutoML)](#automated-ml-automl)
  - [Ray: A distributed System for Parallel Python and AI Applications](#ray-a-distributed-system-for-parallel-python-and-ai-applications)
  - [Beyond Scraping: How to Use Machine Learning When You're not Sure Where to Start](#beyond-scraping-how-to-use-machine-learning-when-youre-not-sure-where-to-start)
  - [Apache Arrow: A Cross-language Development Platform for In-memory Data](#apache-arrow-a-cross-language-development-platform-for-in-memory-data)

<!-- TOC END -->



## Physics: A Gateway to Bayesian Deep Learning

Thing          | Explanation
---------------|-------------
rating         |  over my head(cgd)
lecture missed | cython compiling lecture (youtube link later)

- no idea why deep learning works so well
- generalization in dl is not understood
    - the models are overly complex and not understood what the extrapolation of errors
- learn the wights w by minimizing loss
    - it only gives you ONE minimum.  ONLY ONE.  Think 3d graph with multiple mins

- langevin dynamics is what we're going the use to get to utilize dl
    - wt+dt = wt - dt*grad(loss) + sqrt(lambda)*noise ????ooops missed it
- implementing it is via **pytorch sg(l)d package(s)**
- code, links, blog posts, and more in the readme.md
    - https://github.com/henripal/sgld

## Automated ML (AutoML)

Thing          | Explanation
---------------|-------------
rating         | very relatable and on my ground level(cgd)
lecture missed | nothing

- aims to automate the process to generate models for the ml process.
- Automated Machine Learning provides methods and processes to make Machine Learning
  available for non-Machine Learning experts, to improve efficiency of Machine Learning and to accelerate research on Machine Learning.
- for non datasciency software devs, neat!!!
- still requires lots of manual programming this is what it helps try to solve.
- manual process: cleaning raw data -> feature construction/selection -> preprocessing -> param optimization and model validation. Retrain full flow manually.
- grunt work tries to beat it
    - feature selection, feature function and construction
    - then what model selection and why
    - and then you found out you screwed up the model! and try agin.
- this software automates it. Wheee!!
- why automl?
    - why was it built?
    - default parameters are almost always bad
    - there is no best ml alg for most problems
- so big time saver b/c it can handle some of the process for you including data
  cleaning
- it's built as a productivity tool. like what scikit-learn was when it came out.
- early days
    - only focused on paramter tuning and maybe limited model selection
        - grid and random search (no longer called automl anymore)
- days now
    - expanded to the whole of ml processes
- larger search spaces require smaerter organization
    - meta-Learning
    - bayesian optimization
    - genetic programming
- what automl tools look like
    - live demo.....
    - is being done in jupyter notebook
    - love the fact sklearn has datamodels already
    - showed really quick it trying a few models on a problem, and it came back
      with a solid prediction with the modelname (verify w/ video afterwards)
- available automl tools(open source)
    - autosklearn
    - auto-weka
    - TPOT
    - H20.ai AutoML
- ran out of time.
- Future: AutoML will handle most data cleaning, scale to even larger datasets

## Ray: A distributed System for Parallel Python and AI Applications

https://github.com/ray-project/ray

Thing          | Explanation
---------------|-------------
rating         | relevant, understand it, not sure how it'd fit easily in our environment(cgd)
missed lecture?| nothing of interest.

- framework for distributed python and libraries targeting AI workloads. High performance execution engine
- similar to dask, pyspark, celery
- compatible with tensorflow and pytorch
- Example applications: controlling robot in real time. Streaming datasets
- Requirements: millions of tasks per second
- a need for a general purpose ai/ml platform, because while facebook ai and google ai is out
  there, it's not the right api for many problems.  The problems then have to be molded to those platforms or a new ai platform has to be built.
- Ray underlined  serilization of data in Apache Arrow for performance
    - Arrow enables high performance serilization
    - Heck yes. Arrow :)

## Beyond Scraping: How to Use Machine Learning When You're not Sure Where to Start

Lesson learned, ml is thinking statistically vs algorithmically

Thing          | Explanation
---------------|-------------
rating         | easy.  a story of her journey to do machine learning for the 1st time(cgd)
missed lecture?| nothing of interest.

- extracting date of any page is hard
    - get people to do it
        - mechanical turk etc not scalable or quality
    - get programmer to do it
        - patterns can be more difficult than a human can understand
    - get ML to do it.
        - ml can see patterns that are more complex than humans
        - but it's a PITA
- she never did ml before
- how to think of this as a human
    - where and how do we see dates?
    - cues, like linguistics cues, rendering/presentation, close to top title,
      by author, markup cues, not read my humans like HTML tags
- because of this you can typically guess the publication date
- hardest part of ml is setting up the problem so ml can answer
1. train the model
    1. get data - sure it's not the wrong data.
    2. more data, more problems
        1. utf-8/charsets
        2. people mislabel variables
        3. people enter into stuff b/c they don't care, messy
    4. feature selection
        1. look at hueristics b/c they'll help you find what's best to use as a feature
        2. in this set, the features are date author, etc
    3. training the model
        1. NLTK + Naive Baynes, could have used scikit-learn. used the tuorial
            1. it was a dumpster fire.
        2. still got it trained
    3. trained model, put it into production
    4. continue with fine-tuning
        1. did better preprocessing
        2. did better postprocessing
        3. hack somethings together
            1. found blog urls had dates, if date in url, then used that instead of
               parsing dom
1. Results!!
    1. 88% precision over 500,000 articles
2. Found it wasn't good in production, better for research.
3. lessons learned
    1. go trhough whole process w/ small amounts of data
    2.  spreadsheet, give examples
4. use tools or write them to debug the data pipeline


## Apache Arrow: A Cross-language Development Platform for In-memory Data

Homepage: https://arrow.apache.org/

The builder for arrow https://ursalabs.org/tech

Thing          | Explanation
---------------|-------------
rating         | easy.  A discussion of this technology w/o math and advanced concepts
missed lecture?| nothing of interest.

- open standards?
    - awesome
    - simpler/reduce eco system/interoperability/reuse libraries
- std-izing on in-mem data
    - reuse storage and io
- data frames tend to be lanaguage specific and non human readable, ie: numpy
  data frames
- this will be in **Columnar tables**
    - analytic query memory access
    - makes for easy query calls.
- this is language independent
- an analytic db architecture.
    - front end api
        - not important to keep, good for that solution, but how to get at that data
          without going here.
    - computation engine
    - in memory storage
        - only specific to that engine
    - io and serialization
- used by Ray ML framework; Ray ML built the structure for Arrow.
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

nothing
