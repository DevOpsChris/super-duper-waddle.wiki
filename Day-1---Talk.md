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
