# sandbox_telemetry_parse — 2026-12-19 05:34:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6508364 lines=14123
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6349 |
| `process_role_sample` | 6349 |
| `store_fuse_start` | 1415 |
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
| `chromeBrowserPssKb` | {'int': 6349} |
| `chromeGpuPssKb` | {'int': 6349} |
| `chromeOtherPssKb` | {'int': 6349} |
| `chromeProcesses` | {'int': 6349} |
| `chromeProfiles` | {'int': 6349} |
| `chromeRendererMaxPssKb` | {'int': 6349} |
| `chromeRendererPssKb` | {'int': 6349} |
| `chromeRenderers` | {'int': 6349} |
| `chromeTabs` | {'int': 6349} |
| `chromeTabsProbedProfiles` | {'int': 6349} |
| `chromeUtilityPssKb` | {'int': 6349} |
| `desktopPssKb` | {'int': 6349} |
| `hostPssKb` | {'int': 6349} |
| `kind` | {'str': 6349} |
| `memAvailableKb` | {'int': 6349} |
| `memTotalKb` | {'int': 6349} |
| `otherPssKb` | {'int': 6349} |
| `processes` | {'int': 6349} |
| `pssFallbackProcesses` | {'int': 6349} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6349} |
| `boundedLogPssKb` | {'int': 6349} |
| `boxNodeOtherPssKb` | {'int': 6349} |
| `cookiePersistPssKb` | {'int': 6349} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6349} |
| `execDaemonWindowProcesses` | {'int': 6349} |
| `execDaemonWindowPssKb` | {'int': 6349} |
| `kind` | {'str': 6349} |
| `playwrightServerPssKb` | {'int': 6349} |
| `playwrightWorkerPssKb` | {'int': 6349} |
| `sandHostPssKb` | {'int': 6349} |
| `sessionSyncPssKb` | {'int': 6349} |
| `supervisorPssKb` | {'int': 6349} |
| `uaGovernorPssKb` | {'int': 6349} |
| `unrecognizedNodeProcesses` | {'int': 6349} |
| `unrecognizedNodePssKb` | {'int': 6349} |
| `webBotAuthPssKb` | {'int': 6349} |
| `windowRouterPssKb` | {'int': 6349} |
| `xfcePanelPssKb` | {'int': 6349} |
| `xvfbPssKb` | {'int': 6349} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1415} |
| `kind` | {'str': 1415} |
| `source` | {'str': 1415} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6349 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
