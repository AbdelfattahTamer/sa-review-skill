# perf: deep performance pass

Find what gets slower as data or users grow. You cannot measure anything here, so say what the cost depends on ("one query per claim, for every claim in the table") and do not invent timings.

## 1. Follow the hot paths

For each new or changed endpoint, job or screen, follow the data from the database to the user. Note how many queries, rows and calls one request causes, and which of them grow with the data. Open the entity mappings, repository methods and migrations even when they are not in the diff: lazy or eager loading, paging and indexes are decided there.

## 2. Backend

- N+1: lazy associations touched in a loop, a stream or a DTO mapper. Fix with `JOIN FETCH`, `@EntityGraph` or batch fetching.
- `findAll()` or a custom query without paging on a table that grows, and filtering in Java what the query could filter
- Whole entities loaded where a projection would do
- `FetchType.EAGER`, including the default on `@ManyToOne` and `@OneToOne`
- Outbound calls without connect and read timeouts, or made inside a transaction
- Per-row saves, deletes or calls that could be batched
- Filter, join and sort columns without an index. Check the migrations. A `like '%x%'` filter cannot use a normal index.

## 3. Frontend

- Subscriptions that are never closed, and nested subscriptions
- A request per keystroke: no `debounceTime`, or no `switchMap` to drop old answers
- `*ngFor` without `trackBy`, or `@for` tracked by `$index` on a list that changes
- Method calls and heavy pipes in templates
- Components without `OnPush`. From Angular 22 it is the default, so look for `ChangeDetectionStrategy.Eager` there.
- Long lists without paging or virtual scrolling
- Eagerly loaded routes, and large libraries imported at the top of a file

## 4. Load script, only when asked

If the request does not ask for one, end your reply by offering a k6 or JMeter script for the changed endpoint.

When it is asked for, write k6 unless the developer or the project uses JMeter. Save it next to the report, as `.sa-review/<date>-perf-<branch>.k6.js` or `.jmx`. The script:

- Starts with a comment: for test environments only, never production
- Reads the base URL, token and test data from environment variables, and stops with an error when the base URL is missing. It has no default address.
- Starts with a small smoke profile, with a larger load profile as an option
- Marks request rates and thresholds as assumptions to replace with real targets
- Warns about side effects of the endpoint, such as notifications or writes

The developer runs it. You do not.

End the summary with: `Limits: nothing was measured. These findings come from reading the code.`
