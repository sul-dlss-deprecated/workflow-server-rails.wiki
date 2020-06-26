If you see an error in Honeybadger like this:
```
RuntimeError: Duplicate workflow step for druid:rn729gn5113 accessionWF sdr-ingest-transfer
```

You may fix this by going to the rails console and finding out which version is causing the trouble:

```ruby
druid = 'druid:rn729gn5113'
WorkflowStep.where(druid: druid,  workflow: 'accessionWF', process: 'sdr-ingest-transfer').order(:id).pluck(:version, :process, :id)
=> [[1, "sdr-ingest-transfer", 79045117],
 [2, "sdr-ingest-transfer", 84412718],
 [2, "sdr-ingest-transfer", 84413318],
 [3, "sdr-ingest-transfer", 168576319]]
```

Here we can see there are two steps for version 2.

Now we see if there are any other duplicate steps in that version. In the case below, there's a whole duplicate workflow.
```ruby
WorkflowStep.where(druid: druid,  workflow: 'accessionWF', version: 2).order(:process, :id).pluck(:version, :process, :id)
=> [[2, "content-metadata", 84412712],
 [2, "content-metadata", 84413305],
 [2, "descriptive-metadata", 84412710],
 [2, "descriptive-metadata", 84413303],
 [2, "end-accession", 84412721],
 [2, "end-accession", 84413325],
 [2, "provenance-metadata", 84412717],
 [2, "provenance-metadata", 84413316],
 [2, "publish", 84412716],
 [2, "publish", 84413314],
 [2, "remediate-object", 84412714],
 [2, "remediate-object", 84413309],
 [2, "reset-workspace", 84412720],
 [2, "reset-workspace", 84413323],
 [2, "rights-metadata", 84412711],
 [2, "rights-metadata", 84413304],
 [2, "sdr-ingest-received", 84412719],
 [2, "sdr-ingest-received", 84413320],
 [2, "sdr-ingest-transfer", 84412718],
 [2, "sdr-ingest-transfer", 84413318],
 [2, "shelve", 84412715],
 [2, "shelve", 84413311],
 [2, "start-accession", 84412709],
 [2, "start-accession", 84413302],
 [2, "technical-metadata", 84412713],
 [2, "technical-metadata", 84413306]]
```

We can remove the second copy of each step:

approach 1:

```ruby
WorkflowStep.find(84413305, 84413303, 84413325, 84413316, 84413314, 84413309, 84413323, 84413304, 84413320, 84413318, 84413311, 84413302, 84413306).map(&:destroy)
```

approach 2:

note the id for the second start accession (84413302 in the example)

```ruby
ids = WorkflowStep.where(druid: druid,  workflow: 'accessionWF', version: 2).where("id >= ?", 84413302).order(:id).pluck(:id).flatten
ids.each { |id| WorkflowStep.find(id).destroy }
```

And finally, go back to https://robot-console-prod.stanford.edu/failed and retry the step.


## A smarter way:

```ruby
def duplicate_version(druid)
  versions = WorkflowStep.where(druid: druid,  workflow: 'accessionWF', process: 'sdr-ingest-transfer').order(:id).pluck(:version)
  versions.detect{ |e| versions.count(e) > 1 }
end

def check(druid)
  version = duplicate_version(druid)
  return 'no duplicates found' unless version

  steps = WorkflowStep.where(druid: druid,  workflow: 'accessionWF', version: version).order(:process, :id).pluck(:process, :id)
  # Double checking here.
  steps.group_by(&:first).each do |process, steps_for_process|
    raise "There are #{steps_for_process.count} steps for #{process}" unless steps_for_process.size == 2

    puts "Deleting #{steps_for_process.last.last}"
    WorkflowStep.find(steps_for_process.last.last).destroy
  end
  puts "Removed duplicate workflow for #{druid} #{version}"
end
```