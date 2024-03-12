## Workflow changes and the Argo UI

Workflows can change over time as new robot steps are added or removed. The workflow database records the entire history of workflow steps for each druid, including steps that are no longer included in current workflow definitions. Argo has UI features that display workflow progress, but Argo only displays the steps that correspond to the current definitions of each workflow. 

This can lead to situations where:

- After a new workflow step is created, Argo displays a gap or blank space where that step would appear when that step does not exist in the workflow database for a specific druid. This commonly happens when the last time the druid ran through the workflow was prior to the new step having been added to the definition. Argo's workflow UI displays workflow steps using a template based on the current workflow definition, regardless of whether each individual druid has actually completed all of the steps in the current definition. The steps Argo displays are those corresponding to the most recent "run" of each workflow being displayed.

Example (the assemblyWF has changed in the 10+ years since this druid last ran assembly):
> <img width="750" alt="workflow-step-blank" src="https://github.com/sul-dlss/workflow-server-rails/assets/8975583/48dcbef2-1763-4a4d-a9a1-f372bcd931f6">

- After a workflow step is removed, Argo will not display that workflow step anymore even if that step does exist in the workflow database

Both of these situations may sound and look odd but most of the time they will not prevent further modifications to druids. In most cases, the new workflow definition will be applied automatically the next time the druid is updated. But there are a few situations where druids will need some remediation in order to work with a new workflow definition.

## Statuses where workflow remediation may be necessary

If a druid has an "active" workflow for the workflow that is being changed, some action is necessary. An "active" workflow is one where:

- the druid is in an error state and the workflow has not been completed as a result of that error
- the druid is currently running a step in the workflow and has not completed it yet

There are two choices for handling druids that have active workflows:

1. Get the druid out of the active workflow by whatever strategy is appropriate. This could mean fixing errors, manually marking the workflow steps as complete (not always a possibility), or other more drastic measures. Once the workflow is no longer active, the druid will be in the category of "statuses that do not require remediation" described below under the next heading.
2. Modify the workflow steps for that druid in the workflow database itself.
  - If adding a workflow step to the definition, it also must be added to the workflow database for all druids with that workflow in progress.
     - [How to add a missing workflow step](https://github.com/sul-dlss/workflow-server-rails/wiki/How-to-add-missing-workflow-steps)
  - If removing a workflow step from the definition, the step does not necessarily have to be removed from the workflow database. But it does have to be set to a status of "skipped" or "completed". Otherwise the workflow will remain "active" even if all other steps are completed.

Be careful when modifying the workflows for the druid. It should only be necessary to modify the workflow steps corresponding to the current version of the druid. Do not modify workflow steps corresponding to previous versions of the druid.

Failure to remediate druids in this category will mean that the druids will never complete the workflow on their own:

- if a step was removed, the workflow will remain active even if the Argo UI suggests that all steps are completed. The problem here is that the non-completed step is still in the database but not displayed in the Argo UI anymore.
- if a step was added, the workflow will not complete on its own because the new step has not been created for the druid. Argo will show a blank space where the step should appear but Argo users will never be able to create the step and make sure it gets run.

Remembering to remediate when a workflow definition is changed will save future users (and developers and repository managers) from "mysterious" situations where a druid won't complete accessioning for reasons that are not entirely visible in the Argo UI.

## Statuses where no remediation is necessary

No change is necessary for any druid where:

- the druid has never run that workflow before
- the druid has run the workflow before and completed it successfully

In these cases, the next time the druid runs the workflow, all of the steps will be created according to the new definition and then those steps will run for that new version of the druid. Until a new version of the druid uses the new workflow definition, the Argo UI will still show blank spaces where new step(s) would be, but this will not block further versioning of the object.

