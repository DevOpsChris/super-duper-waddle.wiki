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
missed lecture?| nothing

- framework for distributed python and libraries targeting AI workloads. High peformance execution engine
- similar to dask, pyspark, celery
- compatible with tensorflow and pytorch
- Example applications: controlling robot in real time. Streaming datasets
- Requirements: millions of tasks per second
- a need for a general purpose ai/ml platform, because while facebook ai and google ai is out
  there, it's not the right api for many problems.  The problems then have to be molded to those platforms or a new ai platform has to be built.
- Ray underlined  serilization of data in Apache Arrow for performance
    - Arrow enables high performance serilization
    - Heck yes. Arrow :)
 

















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
