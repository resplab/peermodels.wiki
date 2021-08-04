The core of PRISM is OpenCPU, an open-source platform that enables HTTP APIs for calling R functions remotely.

The main feature of OpenCPU is its general 'stateless' design: an HTTP call to an R function results in the initiation of an R process that process the calls and is then terminated. This results in server resources being judiciously used and the server always remaining in a stable condition (as the R process always starts anew).

By default, OpenCPU exposes all the functions in an R package of interest including the source code. This might pause security risks and prevent protection of the intellectual property of modelers who do not wish to expose all their code. Further, OpenCPU by default does not possess a hierarchical access policy (so the model is by default open-source and open-access to all). 

To create a more flexible platform, PRISM wraps OpenCPU around a custom-built router layer that manages access and hides the source code if desired.

