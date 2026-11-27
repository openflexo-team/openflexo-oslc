# openflexo-oslc — OSLC technology adapter

**Status:** Retired <!-- Active · Frozen · POC · Deprecated · Retired: same as TA-CATALOG.md -->

Client of OSLC service providers: core resources, services and requirements.

| | |
|---|---|
| Technology | OSLC, through Eclipse Lyo and Apache Wink |
| Libraries | `servlet-api` 2.5, `oauth-httpclient4` 20090913, `httpclient` 4.5.14, `oslc-java-client` 3.0.0-20150202.133917-1, `oslc4j-core` 3.0.0-SNAPSHOT, `oslc4j-wink` 2.1.0 |
| Family | `HYB` · `R/W` (see the classification of `openflexo-technology-adapters/TA-CATALOG.md`) |
| Resource factories | `OSLCResourceFactory` (.oslc) |
| Test resource center | none yet |

## FML surface

| Model slot | FML name | Roles | Edition actions and behaviours | Fetch requests |
|---|---|---|---|---|
| `OSLCCoreModelSlot` | `OSLCCoreModelSlot` | `OSLCResourceRole`, `OSLCServiceProviderRole`, `OSLCServiceRole` | `AddOSLCResource`, `AddOSLCServiceProvider` | `SelectOSLCResource`, `SelectOSLCService`, `SelectOSLCServiceProvider` |
| `OSLCRMModelSlot` | `OSLCRMModelSlot` | `OSLCRequirementRole`, `OSLCRequirementCollectionRole` | `AddOSLCRequirement`, `AddOSLCRequirementCollection` | `SelectOSLCRequirement`, `SelectOSLCRequirementCollection` |

## Example

No VirtualModel nor script in the test resource center yet.

## Modules

| Module | Content |
|---|---|
| `oslc-ta` | adapter, model slots, resources, domain model, dictionaries |
| `oslc-ta-ui` | controller, icons, module views, inspectors |

## Build and test

From `openflexo-dev` (local sources of the whole platform):

    ./gradlew --continue :openflexo-oslc:oslc-ta:cleanTest :openflexo-oslc:oslc-ta:test

Tests run with `ignoreFailures = true`: read the `Results:` line, not the exit status.

## Known defects and backlog

- Known defects: [KNOWN_DEFECTS.md](KNOWN_DEFECTS.md) (`OSLC-D-<n>`), fixed ones in `FIXED_DEFECTS.md` (created with the first fixed defect).
- Features, evolutions and user requests: [BACKLOG.md](BACKLOG.md) (`OSLC-F-<n>`).
- Issues: https://github.com/openflexo-team/openflexo-oslc/issues

## License

Dual-licensed under the EUPL (1.1 or later) and the GNU GPL (3 or later), as stated in the header of each source file;
[LICENSE](LICENSE) holds the text of the GPL.
