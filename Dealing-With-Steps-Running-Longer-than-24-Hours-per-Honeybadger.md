e.g. https://app.honeybadger.io/projects/58890/faults/64252829#notice-summary

This usually happens for `preservationIngestWF transfer-object` step  or for `accessionWF publish` step.

These can be caused by 
- A. a step that is taking a loooooooong time to execute, per workflow server 
- B. the step is restarted over and over again
- C. workflow service never received the "completed" signal (or other indication that the step has stopped actively processing).

## A.the step is still running

### How do we know we are in this situation?

- the step is currently running
    - check via https://robot-console-prod.stanford.edu/ -- is there an active worker for the step running the druid?  Go to the appropriate queue and determine if any of the running jobs are for the druid in question.

### How do we address this situation?

- wait if the step is still running (e.g. is the transfer-object step still moving data?)
- if the step has stalled, stop it and re-enqueue it
    - NOTE:  this is dangerous for transfer-object as material to be preserved may have been partially removed from old location.  Ask sdr-manager for help.
    - stop it by killing the forked resque worker running the job, and then enqueuing it.  (See instructions for enqueuing workflow-step in C. below)


## B. The step is restarted over and over again

### How do we know we are in this situation?

Look in the sidekiq console on dor-services-app and see if the step is repeating.  See if there are associated errors in Honeybadger that would cause the job to repeat. 

### How do we address this situation?

Fix the problem that is causing the job to fail and let sidekiq retry again.


## C. Workflow service never received the "completed" signal (or other indication that the step has stopped actively processing).

This can happen when the robot can't reach the workflow server to signal the step completed.  Maybe there was a network outage or some other issue along those lines.


Solution: enqueue the workflow step afresh.

### How do we know we are in this situation?

- the step is not currently running
    - check robot logs
    - check via https://robot-console-prod.stanford.edu/ -- is there an active worker for the step running the druid?  Go to the appropriate queue and determine if any of the running jobs are for the druid in question.
- the step has not been run for some time
    - check robot logs
    - check timestamps in workflow step

#### One way to check workflow step timestamps:

from rails console on workflow-server-prod: 

```
[2] pry(main)> WorkflowStep.where(druid: 'druid:vf193ym6861',  workflow: 'accessionWF').order(:version, :id).pluck(:version,:process,:status,:id)

=> [[1, "start-accession", "completed", 169172449],
 [1, "descriptive-metadata", "skipped", 169172450],
 [1, "rights-metadata", "skipped", 169172451],
 [1, "content-metadata", "skipped", 169172452],
 [1, "technical-metadata", "completed", 169172453],
 [1, "remediate-object", "completed", 169172454],
 [1, "shelve", "completed", 169172455],
 [1, "publish", "started", 169172456],             # <-- HERE is the step!
 [1, "provenance-metadata", "waiting", 169172457],
 [1, "sdr-ingest-transfer", "waiting", 169172458],
 [1, "sdr-ingest-received", "waiting", 169172459],
 [1, "reset-workspace", "waiting", 169172460],
 [1, "end-accession", "waiting", 169172461]]

[3] pry(main)> wfs = WorkflowStep.find(169172456)

=> #<WorkflowStep:0x0000000002cec6e0
 id: 169172456,
 druid: "druid:vf193ym6861",
 workflow: "accessionWF",
 process: "publish",
 status: "started",
 error_msg: nil,
 error_txt: nil,
 attempts: 0,
 lifecycle: "published",
 elapsed: 0.1e1,
 version: 1,
 note: "common-accessioning-prod-e.stanford.edu",
 lane_id: "low",
 created_at: Mon, 29 Jun 2020 10:06:55 UTC +00:00,
 updated_at: Mon, 29 Jun 2020 10:07:01 UTC +00:00,  # <--  THIS TIMESTAMP
 active_version: true>

```


### How do we address this situation?

From rails console on workflow-server:

1.  On the workflow-server, find the step:

One way: 

```
[2] pry(main)> WorkflowStep.where(druid: 'druid:vf193ym6861',  workflow: 'accessionWF').order(:version, :id).pluck(:version,:process,:status,:id)

=> [[1, "start-accession", "completed", 169172449],
 [1, "descriptive-metadata", "skipped", 169172450],
 [1, "rights-metadata", "skipped", 169172451],
 [1, "content-metadata", "skipped", 169172452],
 [1, "technical-metadata", "completed", 169172453],
 [1, "remediate-object", "completed", 169172454],
 [1, "shelve", "completed", 169172455],
 [1, "publish", "started", 169172456],            # <-- HERE is the step!
 [1, "provenance-metadata", "waiting", 169172457],
 [1, "sdr-ingest-transfer", "waiting", 169172458],
 [1, "sdr-ingest-received", "waiting", 169172459],
 [1, "reset-workspace", "waiting", 169172460],
 [1, "end-accession", "waiting", 169172461]]

[3] pry(main)> wfs = WorkflowStep.find(169172456)
```

2. Enqueue the step

```
[3] pry(main)> QueueService.enqueue(wfs)
```

3. Ensure the step gets completed, or errors

Often easiest in Argo:

![argo item view workflow steps](https://user-images.githubusercontent.com/96775/86164187-34c77800-bac6-11ea-90fa-7d52ef8cd339.png)

![argo item workflow view showing completed step](https://user-images.githubusercontent.com/96775/86164217-3d1fb300-bac6-11ea-8391-a641ac8f027d.png)


4. If it errors, treat it like any other step error -- does it need SDR manager attention?  Can you fix it?  Etc.

