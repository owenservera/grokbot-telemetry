# sandbox_telemetry_parse — 2026-12-18 20:57:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6135508 lines=13316
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5984 |
| `process_role_sample` | 5984 |
| `store_fuse_start` | 1338 |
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
| `chromeBrowserPssKb` | {'int': 5984} |
| `chromeGpuPssKb` | {'int': 5984} |
| `chromeOtherPssKb` | {'int': 5984} |
| `chromeProcesses` | {'int': 5984} |
| `chromeProfiles` | {'int': 5984} |
| `chromeRendererMaxPssKb` | {'int': 5984} |
| `chromeRendererPssKb` | {'int': 5984} |
| `chromeRenderers` | {'int': 5984} |
| `chromeTabs` | {'int': 5984} |
| `chromeTabsProbedProfiles` | {'int': 5984} |
| `chromeUtilityPssKb` | {'int': 5984} |
| `desktopPssKb` | {'int': 5984} |
| `hostPssKb` | {'int': 5984} |
| `kind` | {'str': 5984} |
| `memAvailableKb` | {'int': 5984} |
| `memTotalKb` | {'int': 5984} |
| `otherPssKb` | {'int': 5984} |
| `processes` | {'int': 5984} |
| `pssFallbackProcesses` | {'int': 5984} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5984} |
| `boundedLogPssKb` | {'int': 5984} |
| `boxNodeOtherPssKb` | {'int': 5984} |
| `cookiePersistPssKb` | {'int': 5984} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5984} |
| `execDaemonWindowProcesses` | {'int': 5984} |
| `execDaemonWindowPssKb` | {'int': 5984} |
| `kind` | {'str': 5984} |
| `playwrightServerPssKb` | {'int': 5984} |
| `playwrightWorkerPssKb` | {'int': 5984} |
| `sandHostPssKb` | {'int': 5984} |
| `sessionSyncPssKb` | {'int': 5984} |
| `supervisorPssKb` | {'int': 5984} |
| `uaGovernorPssKb` | {'int': 5984} |
| `unrecognizedNodeProcesses` | {'int': 5984} |
| `unrecognizedNodePssKb` | {'int': 5984} |
| `webBotAuthPssKb` | {'int': 5984} |
| `windowRouterPssKb` | {'int': 5984} |
| `xfcePanelPssKb` | {'int': 5984} |
| `xvfbPssKb` | {'int': 5984} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1338} |
| `kind` | {'str': 1338} |
| `source` | {'str': 1338} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5984 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
