# sandbox_telemetry_parse — 2026-12-16 06:49:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3378979 lines=7394
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3294 |
| `process_role_sample` | 3294 |
| `store_fuse_start` | 796 |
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
| `chromeBrowserPssKb` | {'int': 3294} |
| `chromeGpuPssKb` | {'int': 3294} |
| `chromeOtherPssKb` | {'int': 3294} |
| `chromeProcesses` | {'int': 3294} |
| `chromeProfiles` | {'int': 3294} |
| `chromeRendererMaxPssKb` | {'int': 3294} |
| `chromeRendererPssKb` | {'int': 3294} |
| `chromeRenderers` | {'int': 3294} |
| `chromeTabs` | {'int': 3294} |
| `chromeTabsProbedProfiles` | {'int': 3294} |
| `chromeUtilityPssKb` | {'int': 3294} |
| `desktopPssKb` | {'int': 3294} |
| `hostPssKb` | {'int': 3294} |
| `kind` | {'str': 3294} |
| `memAvailableKb` | {'int': 3294} |
| `memTotalKb` | {'int': 3294} |
| `otherPssKb` | {'int': 3294} |
| `processes` | {'int': 3294} |
| `pssFallbackProcesses` | {'int': 3294} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3294} |
| `boundedLogPssKb` | {'int': 3294} |
| `boxNodeOtherPssKb` | {'int': 3294} |
| `cookiePersistPssKb` | {'int': 3294} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3294} |
| `execDaemonWindowProcesses` | {'int': 3294} |
| `execDaemonWindowPssKb` | {'int': 3294} |
| `kind` | {'str': 3294} |
| `playwrightServerPssKb` | {'int': 3294} |
| `playwrightWorkerPssKb` | {'int': 3294} |
| `sandHostPssKb` | {'int': 3294} |
| `sessionSyncPssKb` | {'int': 3294} |
| `supervisorPssKb` | {'int': 3294} |
| `uaGovernorPssKb` | {'int': 3294} |
| `unrecognizedNodeProcesses` | {'int': 3294} |
| `unrecognizedNodePssKb` | {'int': 3294} |
| `webBotAuthPssKb` | {'int': 3294} |
| `windowRouterPssKb` | {'int': 3294} |
| `xfcePanelPssKb` | {'int': 3294} |
| `xvfbPssKb` | {'int': 3294} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 796} |
| `kind` | {'str': 796} |
| `source` | {'str': 796} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3294 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
