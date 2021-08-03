## PyTorch datamodel
    ```
    data_source_i ->
    (load) -> Dataset
    (__getitem__ / transform) -> item
    (sampler / collate_fn) -> DataLoader
    -> batch
    ```