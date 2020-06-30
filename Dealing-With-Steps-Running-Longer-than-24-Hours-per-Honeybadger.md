e.g. https://app.honeybadger.io/projects/58890/faults/64252829#notice-summary

This usually happens for `preservationIngestWF transfer-object` step  or for `accessionWF publish` step.

These can be caused by 
A. a step that is taking a loooooooong time to execute, per workflow server 
B. the step being restarted over and over again
C. workflow service never having received the "completed" signal or other indication that the step has stopped actively processing.


## workflow service never having received the "completed" signal or other indication that the step has stopped actively processing

Solution: enqueue the workflow step afresh.

### How do we know we are in this situation?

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
 [1, "publish", "started", 169172456],  # here is the step!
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

