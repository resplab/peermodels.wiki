A 'Model' in PRISM is an R package. The principle behind PRISM is minimal enforcement of standards on the side of model developers. As such, for a model to be PRISM-compatible, only the following minimal standards are applicable:

- The model should expose a function named model_run(), with the first argument should be a list consisting of model_input. This function should return a list, with a first-level item a variable called 'status', which should be 0 if the model_run has been successful.

For example, this simple function that returns the input parameter and a status=0 variable satisfies all the requirements for PRISM:

```{R}
model_run <- function(...)
{
   return(list(status=0,...))
}
```

