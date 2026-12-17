# sandbox_telemetry_parse — 2026-12-17 08:44:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4566307 lines=9927
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4452 |
| `process_role_sample` | 4452 |
| `store_fuse_start` | 1013 |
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
| `chromeBrowserPssKb` | {'int': 4452} |
| `chromeGpuPssKb` | {'int': 4452} |
| `chromeOtherPssKb` | {'int': 4452} |
| `chromeProcesses` | {'int': 4452} |
| `chromeProfiles` | {'int': 4452} |
| `chromeRendererMaxPssKb` | {'int': 4452} |
| `chromeRendererPssKb` | {'int': 4452} |
| `chromeRenderers` | {'int': 4452} |
| `chromeTabs` | {'int': 4452} |
| `chromeTabsProbedProfiles` | {'int': 4452} |
| `chromeUtilityPssKb` | {'int': 4452} |
| `desktopPssKb` | {'int': 4452} |
| `hostPssKb` | {'int': 4452} |
| `kind` | {'str': 4452} |
| `memAvailableKb` | {'int': 4452} |
| `memTotalKb` | {'int': 4452} |
| `otherPssKb` | {'int': 4452} |
| `processes` | {'int': 4452} |
| `pssFallbackProcesses` | {'int': 4452} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4452} |
| `boundedLogPssKb` | {'int': 4452} |
| `boxNodeOtherPssKb` | {'int': 4452} |
| `cookiePersistPssKb` | {'int': 4452} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4452} |
| `execDaemonWindowProcesses` | {'int': 4452} |
| `execDaemonWindowPssKb` | {'int': 4452} |
| `kind` | {'str': 4452} |
| `playwrightServerPssKb` | {'int': 4452} |
| `playwrightWorkerPssKb` | {'int': 4452} |
| `sandHostPssKb` | {'int': 4452} |
| `sessionSyncPssKb` | {'int': 4452} |
| `supervisorPssKb` | {'int': 4452} |
| `uaGovernorPssKb` | {'int': 4452} |
| `unrecognizedNodeProcesses` | {'int': 4452} |
| `unrecognizedNodePssKb` | {'int': 4452} |
| `webBotAuthPssKb` | {'int': 4452} |
| `windowRouterPssKb` | {'int': 4452} |
| `xfcePanelPssKb` | {'int': 4452} |
| `xvfbPssKb` | {'int': 4452} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1013} |
| `kind` | {'str': 1013} |
| `source` | {'str': 1013} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4452 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
