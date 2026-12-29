# security: deep security pass

One concern, followed past the diff. Most access-control faults sit between a new endpoint and a security configuration that did not change.

## 1. Trace every new or changed endpoint

Follow each one from the outside in, opening the files:

1. **Route**: method and full path.
2. **Access rule**: the first matching rule in `SecurityFilterChain`, in order, because an earlier `permitAll` wins. Then `@PreAuthorize` and the like, and whether method security is switched on.
3. **Identity**: does the user, office or tenant come from the token, or from the request?
4. **Ownership**: which line stops user A from reading or changing user B's record by changing an ID?
5. **Input**: validation, and where each value ends up (query, URL, file path, HTML, log).
6. **Output**: which personal or internal fields leave the system.

Put one line per endpoint at the end of the summary, so the reader can see what was covered:

```markdown
Traced: `GET /api/x/{id}` → authenticated (SecurityConfig.java:18) → no ownership check → bound parameter
```

Do the same for scheduled jobs and message listeners that the change adds. They run without a user, so ask what limits them.

## 2. Backend

- Missing authentication or authorization, including a new path that falls under an old, wider rule
- Client-supplied IDs trusted for ownership (IDOR)
- Input concatenated into JPQL, HQL, native SQL or `JdbcTemplate` strings
- Request bodies without `@Valid`, and entities bound directly from the request
- Secrets in `application*.yml`, `application*.properties`, code or tests. A secret that was ever committed must be replaced, not only removed.
- Personal data or tokens in logs and error messages
- CSRF: disabling it is fine for bearer tokens and a finding for cookie sessions. CORS: wildcard origins with credentials.
- SSRF: outbound URLs built from user input
- File upload and download: path traversal, type and size limits
- Hand-written cryptography, `Math.random` or `java.util.Random` for tokens

## 3. Frontend

- Every `bypassSecurityTrust*` and every direct DOM write (`nativeElement.innerHTML`). Trace where the content comes from. Angular sanitizes a plain `[innerHTML]` binding, so that alone is not XSS.
- URLs built from user or API data (`javascript:` links, open redirects)
- Tokens, keys or personal data in client code, `localStorage`, `sessionStorage` or the console
- Route guards that hide a screen the API still serves, and guards that do not deny by default
- JWTs decoded in the browser and trusted for permissions
- Plain `http://` addresses in production environment files

## 4. Write each finding

Say where it is, how it could be abused, and the fix. Take the abuse line from this code, not from a textbook:

```markdown
### [CRITICAL] Title — path/to/file:line
Issue and why it matters.
Abuse: a signed-in user requests /api/x/2 and receives another user's record.
Recommendation: ...
```

End the summary with: `Limits: this is a code reading. It is not a penetration test and does not replace a SAST tool or Sonar.`
