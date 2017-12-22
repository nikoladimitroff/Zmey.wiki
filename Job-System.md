# Overview

Job (Task) System is based on fibers. The main idea is that there is no driver (controller|main) thread, just jobs executing on all available cores. Only the first job is special as it is launched from `EngineLoop::Run`.

The idea is taken from https://www.gdcvault.com/play/1022186/Parallelizing-the-Naughty-Dog-Engine.

# System Details

The system is initialized with `Job::CreateJobSystem(..);` with the following arguments

1. The the amount of cores will be used. ( std::thread::hardware_concurrency() for max utilization of the CPU)
2. Number of fibers.
3. Stack size for fibers.

The Job system spawns threads for each core we will be using. This threads are converted to fibers and then start the fiber main loop which is checking for jobs to be executed and executes them. When some job needs to wait for another this fiber is put to sleep until it is wait condition is completed and then it is rescheduled to be executed by the next free core.

# Usage

There are 2 main functions and 2 structs needed for jobs.

Structs:
1. 
```cpp
struct JobDecl
{
	JobEntryPoint EntryPoint;
	void* Data;
};
```
This is simple struct intended to be created on the stack of the caller and filled with details of a new job to execute. EntryPoint is pointer to function which returns void and receives void* : `using JobEntryPoint = void(*)(void*);`
Data is void* pointer passed to the EntryPoint upon execution.

2. struct Counter. This struct should be treated as opaque object used for waiting for a group of jobs. This can be created on the stack.

Functions:
1. `void RunJobs(const char* name, JobDecl* jobs, uint32_t numJobs, Counter* counter = nullptr)`. This is the only way to schedule new jobs for execution. Name is used for debugging + profiling. `jobs` is pointer to array pf `JobDecl` with size `numJobs`. `counter` is optional pointer to `Counter` used for keeping track of how many of the jobs are finished from this `RunJobs` call. **This can be called from another job, or from other random thread.**

2. `void WaitForCounter(Counter* counter, uint32_t value)`. This is used for waiting for jobs to finish. `counter` should be the counter given to `RunJobs` for the jobs we need to wait for. After `RunJobs` the counter has value equals to `numJobs`. We can then use this method for waiting for this counter to reach `value`, as every finished job is decrementing the counter. This means `WaitForCounter(counter, 0);` will wait for all jobs issued with `RunJobs` associated with `counter`. **This must be called inside another job.**

# Profiling

Every job executing has profiling block with the name given to it and index of the job if there are more than 1 for specific `RunJobs` execution.

# Sample Usage

* Calling single function with a job:

```cpp
struct SimulateData
{
	<some data needed for job>
};
void SimulateFrame(void* data)
{
	auto simulateData = (SimulateData*)data;
        <simulate code>
}
```

```cpp
SimulateData simulateData{ ... };
Job::Counter simulateCounter;
Job::JobDecl simulateJob{ SimulateFrame, &simulateData };
Modules::JobSystem->RunJobs("Simulate", &simulateJob, 1, &simulateCounter);
Modules::JobSystem->WaitForCounter(&simulateCounter, 0);
```

The waiting can be done later or can avoid calling WaitForCounters of all if you don't need to wait for the result. `simulateData` should be alive until the jobs had finished its work.

* Issuing multiple jobs:

```cpp
TEMP_ALLOCATOR_SCOPE;
tmp::vector<Job::JobDecl> jobs;
tmp::vector<MeshRendererGatherJobData> jobsData;
jobs.reserve(meshes.size());
jobsData.reserve(meshes.size());
for (auto i = 0u; i < meshes.size(); ++i)
{
	jobsData.push_back(MeshRendererGatherJobData{ ... });
	jobs.push_back(Job::JobDecl{ GatherDataEntryPoint, &jobsData[i] });
}
Job::Counter counter;
Modules::JobSystem->RunJobs("Mesh Gather Data", jobs.data(), uint32_t(jobs.size()), &counter);
Modules::JobSystem->WaitForCounter(&counter, 0);
```

# Notes

As we are using fibers using `WaitForCounter` can wake you up in another thread on another core. This means avoid thread local storage. There is a fiber-safe TLS storage in MSVC but double check the assembly that every time you access TLS is fetching it and not caching it. Or just avoid using TLS in functions with `WaitForCounter`.

As we are based on fiber which are coroutines in other languages, there are some mental twists about the whole execution model. Every function can be put to sleep and then be resumed at later stage. This lends to very liner code, which is not serial as it is waiting for jobs, and while waiting other jobs can be executed on the same core.