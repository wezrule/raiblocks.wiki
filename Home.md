This lists changes I would like to make:
* Replace std::bind with lambda
* Template parameters need better names
* Template parameters need type trait constraints
* Wiki "Build instructions" incorrect boost path
* Use flat_map, sorted vector or custom block allocator, instead of raw std::map
* Profile hot path and improve efficiencies there
* Add code coverage reports
* Add clang-tidy to pipeline
* Docker images for ci don't need to build boost, as 1.66 seems to be already installed.
* Use more std algorithms
* Range loops, also boost::range?
* Line length to clang format? Lines too long. Conditions can be factored out in if statements.
* Replace std::function with auto, template or another inplaced version
* Reorder member variables to reduce unnecessary packing and less cache misses by joining frequently used data together. Be careful about shared memory as it locks the whole cache line
* Common.hpp another place that namespace std is being polluted