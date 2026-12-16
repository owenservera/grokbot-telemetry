# sandbox_telemetry_parse — 2026-12-16 08:27:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3451845 lines=7550
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3365 |
| `process_role_sample` | 3365 |
| `store_fuse_start` | 810 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 3365} |
| `chromeGpuPssKb` | {'int': 3365} |
| `chromeOtherPssKb` | {'int': 3365} |
| `chromeProcesses` | {'int': 3365} |
| `chromeProfiles` | {'int': 3365} |
| `chromeRendererMaxPssKb` | {'int': 3365} |
| `chromeRendererPssKb` | {'int': 3365} |
| `chromeRenderers` | {'int': 3365} |
| `chromeTabs` | {'int': 3365} |
| `chromeTabsProbedProfiles` | {'int': 3365} |
| `chromeUtilityPssKb` | {'int': 3365} |
| `desktopPssKb` | {'int': 3365} |
| `hostPssKb` | {'int': 3365} |
| `kind` | {'str': 3365} |
| `memAvailableKb` | {'int': 3365} |
| `memTotalKb` | {'int': 3365} |
| `otherPssKb` | {'int': 3365} |
| `processes` | {'int': 3365} |
| `pssFallbackProcesses` | {'int': 3365} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3365} |
| `boundedLogPssKb` | {'int': 3365} |
| `boxNodeOtherPssKb` | {'int': 3365} |
| `cookiePersistPssKb` | {'int': 3365} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3365} |
| `execDaemonWindowProcesses` | {'int': 3365} |
| `execDaemonWindowPssKb` | {'int': 3365} |
| `kind` | {'str': 3365} |
| `playwrightServerPssKb` | {'int': 3365} |
| `playwrightWorkerPssKb` | {'int': 3365} |
| `sandHostPssKb` | {'int': 3365} |
| `sessionSyncPssKb` | {'int': 3365} |
| `supervisorPssKb` | {'int': 3365} |
| `uaGovernorPssKb` | {'int': 3365} |
| `unrecognizedNodeProcesses` | {'int': 3365} |
| `unrecognizedNodePssKb` | {'int': 3365} |
| `webBotAuthPssKb` | {'int': 3365} |
| `windowRouterPssKb` | {'int': 3365} |
| `xfcePanelPssKb` | {'int': 3365} |
| `xvfbPssKb` | {'int': 3365} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 810} |
| `kind` | {'str': 810} |
| `source` | {'str': 810} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3365 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
