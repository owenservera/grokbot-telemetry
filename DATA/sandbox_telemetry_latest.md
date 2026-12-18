# sandbox_telemetry_parse — 2026-12-18 15:14:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5901898 lines=12804
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5756 |
| `process_role_sample` | 5756 |
| `store_fuse_start` | 1282 |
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
| `chromeBrowserPssKb` | {'int': 5756} |
| `chromeGpuPssKb` | {'int': 5756} |
| `chromeOtherPssKb` | {'int': 5756} |
| `chromeProcesses` | {'int': 5756} |
| `chromeProfiles` | {'int': 5756} |
| `chromeRendererMaxPssKb` | {'int': 5756} |
| `chromeRendererPssKb` | {'int': 5756} |
| `chromeRenderers` | {'int': 5756} |
| `chromeTabs` | {'int': 5756} |
| `chromeTabsProbedProfiles` | {'int': 5756} |
| `chromeUtilityPssKb` | {'int': 5756} |
| `desktopPssKb` | {'int': 5756} |
| `hostPssKb` | {'int': 5756} |
| `kind` | {'str': 5756} |
| `memAvailableKb` | {'int': 5756} |
| `memTotalKb` | {'int': 5756} |
| `otherPssKb` | {'int': 5756} |
| `processes` | {'int': 5756} |
| `pssFallbackProcesses` | {'int': 5756} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5756} |
| `boundedLogPssKb` | {'int': 5756} |
| `boxNodeOtherPssKb` | {'int': 5756} |
| `cookiePersistPssKb` | {'int': 5756} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5756} |
| `execDaemonWindowProcesses` | {'int': 5756} |
| `execDaemonWindowPssKb` | {'int': 5756} |
| `kind` | {'str': 5756} |
| `playwrightServerPssKb` | {'int': 5756} |
| `playwrightWorkerPssKb` | {'int': 5756} |
| `sandHostPssKb` | {'int': 5756} |
| `sessionSyncPssKb` | {'int': 5756} |
| `supervisorPssKb` | {'int': 5756} |
| `uaGovernorPssKb` | {'int': 5756} |
| `unrecognizedNodeProcesses` | {'int': 5756} |
| `unrecognizedNodePssKb` | {'int': 5756} |
| `webBotAuthPssKb` | {'int': 5756} |
| `windowRouterPssKb` | {'int': 5756} |
| `xfcePanelPssKb` | {'int': 5756} |
| `xvfbPssKb` | {'int': 5756} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1282} |
| `kind` | {'str': 1282} |
| `source` | {'str': 1282} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5756 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
