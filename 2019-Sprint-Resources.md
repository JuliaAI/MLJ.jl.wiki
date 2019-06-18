### General

[Schedule](https://github.com/alan-turing-institute/MLJ.jl/wiki/Joint-2019-MLJ-sktime-Sprint---Schedule)

[Setting up](https://github.com/alan-turing-institute/MLJ.jl/wiki/MLJ-Setup-for-User-Testing) Julia/MLJ 

MLJ [Documentation](https://alan-turing-institute.github.io/MLJ.jl/dev/)

MLJ [tour](https://github.com/alan-turing-institute/MLJ.jl/tree/master/examples/tour)

Julia [package documentation](https://pkg.julialang.org/docs/)

[MLJ/examples](https://github.com/alan-turing-institute/MLJ.jl/tree/master/examples)

### Day One

[Introductory demo](https://github.com/alan-turing-institute/MLJ.jl/blob/master/examples/2019_sprint_demo)

[Exercises for Day 1](https://github.com/alan-turing-institute/MLJ.jl/wiki/2019-Sprint---Exercises-for-Day-1)

[List of models and intructions](https://github.com/alan-turing-institute/MLJ.jl/wiki/Writing-example-notebooks-for-MLJ-registered-models) for contributing model tutorials 

[Folder for user testing notebooks and posting general comments](https://drive.google.com/open?id=1xRjd0UgodrhrkpxYKXDWlEv0bFvDCAs1CABMg14WElY)

### Day two

[List of models and intructions](https://github.com/alan-turing-institute/MLJ.jl/wiki/Writing-example-notebooks-for-MLJ-registered-models) for contributing model tutorials 

[The MLJ model API specification](https://alan-turing-institute.github.io/MLJ.jl/dev/adding_models_for_general_use/) (detailed guide on adding new models)

[Metadata](https://github.com/alan-turing-institute/MLJ.jl/blob/master/material/sklearn_reggressors.csv) for scikit-learn learners that are apparently regressors (needs checking). These are candidates for implementing the MLJ model interface. Can use ElasticNet (already done) in MLJModels/src/ScikitLearn.jl as a template, which is where new wraps will also live. Check the models do not already have implementations by entering `models()` in MLJ.