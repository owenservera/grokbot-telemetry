# sandbox_telemetry_parse — 2026-12-15 12:49:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2599742 lines=5707
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2536 |
| `process_role_sample` | 2536 |
| `store_fuse_start` | 627 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2536} |
| `chromeGpuPssKb` | {'int': 2536} |
| `chromeOtherPssKb` | {'int': 2536} |
| `chromeProcesses` | {'int': 2536} |
| `chromeProfiles` | {'int': 2536} |
| `chromeRendererMaxPssKb` | {'int': 2536} |
| `chromeRendererPssKb` | {'int': 2536} |
| `chromeRenderers` | {'int': 2536} |
| `chromeTabs` | {'int': 2536} |
| `chromeTabsProbedProfiles` | {'int': 2536} |
| `chromeUtilityPssKb` | {'int': 2536} |
| `desktopPssKb` | {'int': 2536} |
| `hostPssKb` | {'int': 2536} |
| `kind` | {'str': 2536} |
| `memAvailableKb` | {'int': 2536} |
| `memTotalKb` | {'int': 2536} |
| `otherPssKb` | {'int': 2536} |
| `processes` | {'int': 2536} |
| `pssFallbackProcesses` | {'int': 2536} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2536} |
| `boundedLogPssKb` | {'int': 2536} |
| `boxNodeOtherPssKb` | {'int': 2536} |
| `cookiePersistPssKb` | {'int': 2536} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2536} |
| `execDaemonWindowProcesses` | {'int': 2536} |
| `execDaemonWindowPssKb` | {'int': 2536} |
| `kind` | {'str': 2536} |
| `playwrightServerPssKb` | {'int': 2536} |
| `playwrightWorkerPssKb` | {'int': 2536} |
| `sandHostPssKb` | {'int': 2536} |
| `sessionSyncPssKb` | {'int': 2536} |
| `supervisorPssKb` | {'int': 2536} |
| `uaGovernorPssKb` | {'int': 2536} |
| `unrecognizedNodeProcesses` | {'int': 2536} |
| `unrecognizedNodePssKb` | {'int': 2536} |
| `webBotAuthPssKb` | {'int': 2536} |
| `windowRouterPssKb` | {'int': 2536} |
| `xfcePanelPssKb` | {'int': 2536} |
| `xvfbPssKb` | {'int': 2536} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 627} |
| `kind` | {'str': 627} |
| `source` | {'str': 627} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2536 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
