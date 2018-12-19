## Plan for migrating from Oracle to PostgreSQL:

1. Scope the problem. Get a count of `workflow` and `workflow_archive`
1. Export `workflow_archive` to a CSV?
1. Import the CSV as `workflows`
1. Export `workflow` to a CSV.
1. Import the CSV, while calculating the current version for each row.
