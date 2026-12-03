# Optional execution metadata

A workflow recipe describes functions and their connections. An exported run can
also record optional execution metadata on each function node:

```json
{
  "id": 2,
  "type": "function",
  "value": "workflow.calculate_qe",
  "working_directory": "calculations/relax",
  "output": {"energy": -12.3, "files": ["result.xml"]}
}
```

`working_directory` is a string path associated with that function's execution.
A relative path is interpreted by the application importing or exporting the
workflow; this model does not resolve it or verify that the directory exists.
For a portable bundle, exporters should use paths relative to their bundle's
workflow file and document that convention.

`output` holds an optional captured result. Use JSON-serializable values when
exporting a workflow to JSON. A filename in an output is an ordinary string;
this field does not attach files or define a filename extension convention.

Both fields default to `None`, so existing recipes remain valid. Standard model
serialization includes these defaults as JSON `null`; callers can request
`exclude_none=True` when exporting. Readers that ignore unknown fields can still
read the recipe, but may discard its execution metadata when re-exporting it.

These fields describe a recorded execution. They do not execute functions,
change their arguments, or update themselves when a workflow engine runs a
recipe. A `working_directory` **input node** still supplies an argument through
an edge; the function-node field records context separately.

An initial use is importing an exported workflow and its calculation files into
NOMAD. NOMAD can retain this context and link graph tasks to parsed calculation
records. Workflow grouping, source-path inference, and archive references belong
to the NOMAD parser; they are not additions to the PWD execution model.
