# Why you might need to cancel an accessioning workflow while it's in progress

A druid in the process of being accessioned can end up in an error state where the best approach to resolving the problem is to completely stop the accession, reset the workflow statuses to the state they were in before accessioning began, remove the files that were copied into the accessioning pipeline, and then start the accessioning process over from the beginning.

This most commonly happens when corrupt files are found in an accession and the accessioner needs to start over with fixed files. In these cases, the steps that fail are usually either `jp2-create` or `technical-metadata` since these steps need to parse entire files to get information out of them. This kind off issue can't be resolved easily while the druid is in the middle of the accessioning process.

NOTE: These instructions apply most to accessions run via Preassembly or Goobi. Because workflows are varied and methods of accessioning and updating druids vary, it may not apply to all situations.

# Where to go to cancel an accessioning workflow

The Argo interface will show which steps are in error on the workflow grid, but the Argo interface can only be used to manually skip, complete, or retry individual steps. It cannot be used to cancel an accession and start over. Instead, this must be done by going directly to two different SDR systems:

1. The workflow server, where the workflow steps can be deleted
2. A server with read/write access to the /dor mount, where the files can be deleted from the accessioning pipeline

# Prerequisite: check if a druid is in a state that can be reset

To cancel an in-progress accession, the druid must meet these requirements:

1. It must be in an errored state, with no step actively running
2. It must not have progressed far enough through the accessionWF to have placed files in a preservation Moab

This means that if the druid is in one of the following states, it's possible to cancel the accessioning run:

- in an active assemblyWF
- in an active accessionWF, but at a step prior to the initiation of the preservationIngestWF. The preservationIngestWF begins after the `sdr-ingest-transfer` step completes successfully.

WARNING: Once the preservationIngestWF has begun, further investigation would be needed to determine if the accession can still be canceled. If it can't, the best course of action is to find a way to complete the accession (even with corrupt or incorrect files) and then have the accessioner start over on a new version. 

# How to cancel an in-progress accession

Once you've verified that an accession can be reset, you will need to follow these steps:

1. Make note of the following information:
  - druid
  - version number of the version in progress of being accessioned
  - which workflow is currently active (assemblyWF or accessionWF)
    - if the accessionWF is active, **and there's an assemblyWF for the same version**, then you will need to remove both the accessionWF and the assemblyWF for that version of the druid
    - if the assemblyWF is active, then you will only need to remove the assemblyWF for that version
2. Connect to the workflow server. This is where you'll be deleting the relevant workflow steps
3. To be safe, check the workflow statuses before doing anything. 
  - In the example below, the workflow we will be deleting is version 1 of the assemblyWF for druid:bj956kp2534. Note the `jp2-create` error.

```ruby
3.2.0 :001 > druid = 'druid:bj956kp2534' 
 => "druid:bj956kp2534" 
3.2.0 :002 > WorkflowStep.where(druid: druid, workflow: 'assemblyWF', version: 1).pluck(:process,:status)
 => 
[["jp2-create", "error"],
 ["checksum-compute", "waiting"],
 ["start-assembly", "completed"],
 ["exif-collect", "waiting"],
 ["accessioning-initiate", "waiting"],
 ["content-metadata-create", "skipped"]] 
```

4. "Cancel" the workflow for that version by destroying all steps.

```ruby
3.2.0 :003 > WorkflowStep.where(druid: druid, workflow: 'assemblyWF', version: 1).destroy_all
```

5. Once you have finished deleting the workflow steps, go back to Argo and re-index the druid. It should now show the druid in the state prior to when the accessioning process for the latest version began. If version 1 was being accessioned, this means the druid should show "Registered" status again. If the new version is 2+, then the druid should still show workflows from the previously accessioned version(s), but not from the version that you canceled.

6. Go to a server that has access to the `/dor` mount. 
7. Delete the files that were copied into the relevant areas of the `/dor` mount
  - If you deleted the latest version of the accessionWF, you'll need to find the files associated with that druid and workflow at `/dor/workspace/{druid_tree}`, for example: `/dor/workspace/bj/956/kp/2534`
  - If you deleted the latest version of the assemblyWF, you'll need to find the files associated with that druid and workflow at `/dor/workspace/{druid_tree}`, for example: `/dor/assembly/bj/956/kp/2534`
8. Contact the user and let them know they can run accessioning again

Note: Argo will continue to display the same file list even after the files are deleted from the filesystem. This is because Argo is working off of the latest Cocina metadata, which the above steps do not reset. This Cocina will be replaced with the appropriate Cocina the next time the druid is accessioned.