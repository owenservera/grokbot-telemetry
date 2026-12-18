# sandbox_telemetry_parse — 2026-12-18 12:18:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5793108 lines=12563
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5650 |
| `process_role_sample` | 5650 |
| `store_fuse_start` | 1253 |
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
| `chromeBrowserPssKb` | {'int': 5650} |
| `chromeGpuPssKb` | {'int': 5650} |
| `chromeOtherPssKb` | {'int': 5650} |
| `chromeProcesses` | {'int': 5650} |
| `chromeProfiles` | {'int': 5650} |
| `chromeRendererMaxPssKb` | {'int': 5650} |
| `chromeRendererPssKb` | {'int': 5650} |
| `chromeRenderers` | {'int': 5650} |
| `chromeTabs` | {'int': 5650} |
| `chromeTabsProbedProfiles` | {'int': 5650} |
| `chromeUtilityPssKb` | {'int': 5650} |
| `desktopPssKb` | {'int': 5650} |
| `hostPssKb` | {'int': 5650} |
| `kind` | {'str': 5650} |
| `memAvailableKb` | {'int': 5650} |
| `memTotalKb` | {'int': 5650} |
| `otherPssKb` | {'int': 5650} |
| `processes` | {'int': 5650} |
| `pssFallbackProcesses` | {'int': 5650} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5650} |
| `boundedLogPssKb` | {'int': 5650} |
| `boxNodeOtherPssKb` | {'int': 5650} |
| `cookiePersistPssKb` | {'int': 5650} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5650} |
| `execDaemonWindowProcesses` | {'int': 5650} |
| `execDaemonWindowPssKb` | {'int': 5650} |
| `kind` | {'str': 5650} |
| `playwrightServerPssKb` | {'int': 5650} |
| `playwrightWorkerPssKb` | {'int': 5650} |
| `sandHostPssKb` | {'int': 5650} |
| `sessionSyncPssKb` | {'int': 5650} |
| `supervisorPssKb` | {'int': 5650} |
| `uaGovernorPssKb` | {'int': 5650} |
| `unrecognizedNodeProcesses` | {'int': 5650} |
| `unrecognizedNodePssKb` | {'int': 5650} |
| `webBotAuthPssKb` | {'int': 5650} |
| `windowRouterPssKb` | {'int': 5650} |
| `xfcePanelPssKb` | {'int': 5650} |
| `xvfbPssKb` | {'int': 5650} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1253} |
| `kind` | {'str': 1253} |
| `source` | {'str': 1253} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5650 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
