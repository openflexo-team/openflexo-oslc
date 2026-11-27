# Known defects — openflexo-oslc

## OSLC-D-1 — `oslc-ta` is stuck on Apache HttpClient 4  ·  `TODO`

**GitHub:** [openflexo-team/openflexo-oslc#1](https://github.com/openflexo-team/openflexo-oslc/issues/1)

**Symptom.** `oslc-ta` cannot leave HttpClient 4.5.14 (BUILD-F-2 in `openflexo-buildplugin/BACKLOG.md`).

**Verified (2026-10-25).**
- `FlexoOAuthHandlerImpl` calls `org.apache.http.*` directly; `FlexoOAuthHandler` uses
  `net.oauth.client.httpclient4.HttpClient4` from `net.oauth.core:oauth-httpclient4:20090913`.
- The Lyo client is `oslc-java-client` 3.0.0 (2015 snapshot). The latest stable, 4.1.0, still depends on
  `oauth-httpclient4` 20090913, so upgrading Lyo does not remove the dependency (an attempt is commented out in
  `oslc-ta/build.gradle`).

**Way out.** Rewrite the OAuth handling without `oauth-httpclient4` and drop the Lyo client, or wait for a Lyo release
that no longer needs it.

## Test resources

### OSLC-D-2 — Credentials of a Jazz test server are committed in the test resources  ·  `TODO`

**Symptom.** `oslc-ta/src/test/resources/TestResourceCenter/Oslc/jazz.oslc` holds the OAuth settings of a Jazz server
(`https://localhost:9443`): its keys `consumerKey`, `consumerSecret`, `login` and `password` have values, and so has the
history of the repository.

**What is verified (2026-11-26, read).** The four keys are not empty. Their values were not read nor copied anywhere: whether
they are real credentials or the defaults of a local test server is not known.

**What to do.** Check the values. If they are real, have them changed on the server first: removing them from the repository
does not remove them from its history. Then replace them with placeholders, or have the resource read them through the
`SecretsService`, as the REST adapter does with `secretRef`.
