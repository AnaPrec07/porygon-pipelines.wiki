## Overview
The Pipeline abstract class provides a standardized, minimal contract for implementing data pipelines within this repository. It centralizes common responsibilities (e.g., `BigQuery` access) and enforces a core methods (e.g. `extract`, `transform`, `load`). The class is intentionally small and focused to encourage clear, testable implementations in subclassed pipelines.

## Goals
- Enforce a consistent interface for pipeline implementations.
- Reduce code duplication across subclassed pipelines.

## Key components
- Initializes a `BigQueryClient` instance at construction time.
- Declares three abstract methods to the defined in subclassed pipelines. 
    - `extract`
    - `transform`
    - `load`

## Usage
To create a pipeline, subclass Pipeline and implement the three abstract methods.

Example: 
```
from src.core.pipeline import Pipeline

class UsersPipeline(Pipeline):
    def extract(self, table_name: str):
        # return a DataFrame or intermediate data structure
        query = f"SELECT * FROM `thelook_ecommerce.{table_name}`"
        result = self.bq_client.run_query(query)
        return result.to_dataframe()

    def transform(self, table_name: str):
        df = self.extract(table_name)
        # perform transformations
        df = df.dropna(subset=["id"])
        # ... more cleaning ...
        self._transformed = df  # store intermediate for load

    def load(self, table_name: str):
        # use self._transformed to load into destination
        df = getattr(self, "_transformed", None)
        if df is None:
            raise RuntimeError("Transform must be run before load")
        # persist df to destination

p = UsersPipeline()
p.run()
```
