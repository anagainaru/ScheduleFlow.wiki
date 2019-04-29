The following image presents an overview of the classes used by the simulator (purple rectangles identify internal objects; teal rectangles represent the user defined objects during simulation). 

![ScheduleFlow class diagram](https://github.com/anagainaru/SchedulerSimulator/blob/master/docs/diagram.png)

The **Application** object defines the simulated applications. The user must define:
* the number of processing units required by each application
* the submission_time
* total walltime
* request walltimes (series of request times for consecutive failures)
* optional, a resubmission factor in case the user wishes to resubmit the application until successful

The Application classes uses an **JobChangeType** object internally in order to keep track of changes to any of its parameters. By default, 

The **Scheduler** class defines the methods and policies defined by a scheduler. Currently it has two implementations:
 * a reservation-based batch scheduler that schedules applications in batches (creates reservations for all applications in a batch in advanced)
 * an online scheduler that chooses the next job to schedule each time a job finishes
Both schedulers use a Larger Jobs first policy in which larger jobs are scheduled before small ones (to increase the utilization of the machine). The batch scheduler implements a backfilling algorithm that uses small jobs (that have not yet been given a reservation) to fill in the gaps created by underestimating the walltime (request time < walltime).
Creating a schedule requires:
 * a system
 * the batch size (in case the Batch Scheduler is used)

The **System** object is defined by 
* the total number of processing units
Internally, it keeps track of free and used nodes during the simulation


Simulator
- generate_gif
- check_correctness
- output_method
- run_scenario(scheduler, job_list)
EventQueue
- internal, used by the runtime to implement the event queue
	EventType
	- internal to EventQueue (defines the types of events)

Runtime
- internal used by the simulator to interact with the scheuler
- workload (list of Jobs)
- scheduler

VizEngine
-internal used by the simulator to generate the GIFs
	TexGenerator
	- internal used by VizEngine to create the tex files used by convert


