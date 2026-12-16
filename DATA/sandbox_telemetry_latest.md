# sandbox_telemetry_parse — 2026-12-16 08:42:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3467101 lines=7581
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3380 |
| `process_role_sample` | 3380 |
| `store_fuse_start` | 811 |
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
| `chromeBrowserPssKb` | {'int': 3380} |
| `chromeGpuPssKb` | {'int': 3380} |
| `chromeOtherPssKb` | {'int': 3380} |
| `chromeProcesses` | {'int': 3380} |
| `chromeProfiles` | {'int': 3380} |
| `chromeRendererMaxPssKb` | {'int': 3380} |
| `chromeRendererPssKb` | {'int': 3380} |
| `chromeRenderers` | {'int': 3380} |
| `chromeTabs` | {'int': 3380} |
| `chromeTabsProbedProfiles` | {'int': 3380} |
| `chromeUtilityPssKb` | {'int': 3380} |
| `desktopPssKb` | {'int': 3380} |
| `hostPssKb` | {'int': 3380} |
| `kind` | {'str': 3380} |
| `memAvailableKb` | {'int': 3380} |
| `memTotalKb` | {'int': 3380} |
| `otherPssKb` | {'int': 3380} |
| `processes` | {'int': 3380} |
| `pssFallbackProcesses` | {'int': 3380} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3380} |
| `boundedLogPssKb` | {'int': 3380} |
| `boxNodeOtherPssKb` | {'int': 3380} |
| `cookiePersistPssKb` | {'int': 3380} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3380} |
| `execDaemonWindowProcesses` | {'int': 3380} |
| `execDaemonWindowPssKb` | {'int': 3380} |
| `kind` | {'str': 3380} |
| `playwrightServerPssKb` | {'int': 3380} |
| `playwrightWorkerPssKb` | {'int': 3380} |
| `sandHostPssKb` | {'int': 3380} |
| `sessionSyncPssKb` | {'int': 3380} |
| `supervisorPssKb` | {'int': 3380} |
| `uaGovernorPssKb` | {'int': 3380} |
| `unrecognizedNodeProcesses` | {'int': 3380} |
| `unrecognizedNodePssKb` | {'int': 3380} |
| `webBotAuthPssKb` | {'int': 3380} |
| `windowRouterPssKb` | {'int': 3380} |
| `xfcePanelPssKb` | {'int': 3380} |
| `xvfbPssKb` | {'int': 3380} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 811} |
| `kind` | {'str': 811} |
| `source` | {'str': 811} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3380 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
