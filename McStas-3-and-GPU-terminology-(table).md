## This document is WORK IN PROGRESS

| Keyword / feature  | Description |
| ------------- | ------------- |
| GPU kernel  | Section of code performing calculations on GPU. |
| Compute section | Section performing calculations, either on CPU or in a GPU kernel |
| non-```FUNNEL``` mode (default) | All TRACE code from all components is assembled in a single Compute section / GPU kernel. Each neutron thread is calculated from start to end of the instrument. On CPU this happens in series, on GPU in parallel. |
| ```FUNNEL``` mode | Calculations are performed for a bunch of neutrons within in multiple Compute sections / GPU kernels. Component code is put together in such sections until either a  ```SPLIT``` occurs in the instrument or where passing from GPU to CPU or vice versa is needed, see ```CPU COMPONENT``` and ```NOACC``` | 