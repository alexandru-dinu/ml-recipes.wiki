## To-do
- [x] add metadata-header to binary / large files -- describing how the file was generated ([ref](https://codereview.stackexchange.com/q/263622))
- [ ] follow-up: come-up with a fail-proof naming scheme
- [ ] algebraic data types
- [ ] [Idiomatic algebraic data types in Python with dataclasses and Union](http://blog.ezyang.com/2020/10/idiomatic-algebraic-data-types-in-python-with-dataclasses-and-union)
- [ ] "one-size-fits-all" logging
- [ ] maybe monad for handling computation that may fail
- [ ] consistent `argparse`
- [ ] [FileType objects](https://docs.python.org/3/library/argparse.html#filetype-objects)
- [ ] ensuring paths exists
- [ ] static analysis -- catch most of the possible runtime errors
- [ ] simplify working with data splits (train / test) - ensure that we never evaluate on train
- [ ] collect logs (as metadata?) from each stage that produces them


## Libraries
- [PyTorch Lightning](https://www.pytorchlightning.ai/)
- [thinc.ai](https://thinc.ai/)
- [MLflow](https://mlflow.org/docs/latest/index.html)
- [Kedro](https://kedro.readthedocs.io/en/stable/index.html) (there's also [kedro-mlflow](https://kedro-mlflow.readthedocs.io/en/stable/))
- [TorchMetrics](https://torchmetrics.readthedocs.io/en/latest/)
- configuration: [hydra](https://hydra.cc)
- parallel processing: [ray/tune](https://docs.ray.io/en/latest/tune/index.html)
- visualizations: [facets](https://github.com/PAIR-code/facets), [dataprep](https://github.com/sfu-db/dataprep)
- [parameter-validation](https://github.com/allrod5/parameters-validation)
- data validation: [pydantic](https://pydantic-docs.helpmanual.io/)
- data augmentation: [AugLy](https://github.com/facebookresearch/AugLy)
- structured logging: [structlog](https://www.structlog.org/en/stable/why.html)
- [computation-graph](https://github.com/hyroai/computation-graph) & related blog post: [graph-programming](https://www.hyro.ai/post/graph-programming)


## Experiment definition
- An experiment must be completely defined by hyperparameters, and uniquely identified by an ID.
- **Input:** hyperparameters
- **Output:** artifacts (trained model, metrics etc.)


## Processing pipelines
- Processing should be viewed as a pipeline, each stage being fully defined by the stages behind it.
- Each stage component expects and input and guarantees an output (modularity).
- This ensures that one component can be changed without breaking other components.
- Starting a new project $\to$ implementing pipeline stages / components.


## Saving & Loading
- Loading an experiment object should correctly initialize / load all related variables / datasets
- save `state_dict` without model class
- define models in a separate dir
- refer to https://stackoverflow.com/a/66652939
- For cases when the `forward` method is fixed, i.e. only the model arch is changed, then we can do this: https://stackoverflow.com/a/66954874


## Querying
- All assets should be linked to an experiment
- **Cleaning after failed experiments**
- suppose you start an experiment, but it won't finish gracefully (e.g. due to some Python error)
- you don't want to manually clean this experiment's data
- what's the best way to approach this?

## File management
1. save (large binary) files together with metadata describing how they were generated
    - must be easily readable without touching the actual data
2. naming scheme for multiple variants of the same conceptual data (maybe an UUID?)
    - primarily avoids putting args in filename, e.g. `dataset_user_splits_2020-2021_neg_factor_4`
3. (for sequential data): fragmented load, e.g. `load(obj + offset, obj + offset + size)`
4. have some sort of checkpoint (or similar) when processing and dumping large data
    - the idea is to have a fallback for cases when something fails after a lot of processing
    - can we abstract this?


## Serving
- See [pytorch/serve](https://github.com/pytorch/serve)


## Good practices
- Seed everything
- Checkpoints
- Hyper-parameter tuning
- Painless cross-validation
- Use pure python as much as possible (i.e. minimize dependencies).
- `argparse.Namespace`
    -  Managing paths in (large) projects
- esp. relative paths that are crucial for certain objects (e.g. `wppl` files in `pplib`)
    - Easy to visualize results
    - e.g. don't hardcode details into filenames
