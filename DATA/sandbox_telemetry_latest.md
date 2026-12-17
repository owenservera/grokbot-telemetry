# sandbox_telemetry_parse — 2026-12-17 23:58:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5250882 lines=11398
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5119 |
| `process_role_sample` | 5119 |
| `store_fuse_start` | 1150 |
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
| `chromeBrowserPssKb` | {'int': 5119} |
| `chromeGpuPssKb` | {'int': 5119} |
| `chromeOtherPssKb` | {'int': 5119} |
| `chromeProcesses` | {'int': 5119} |
| `chromeProfiles` | {'int': 5119} |
| `chromeRendererMaxPssKb` | {'int': 5119} |
| `chromeRendererPssKb` | {'int': 5119} |
| `chromeRenderers` | {'int': 5119} |
| `chromeTabs` | {'int': 5119} |
| `chromeTabsProbedProfiles` | {'int': 5119} |
| `chromeUtilityPssKb` | {'int': 5119} |
| `desktopPssKb` | {'int': 5119} |
| `hostPssKb` | {'int': 5119} |
| `kind` | {'str': 5119} |
| `memAvailableKb` | {'int': 5119} |
| `memTotalKb` | {'int': 5119} |
| `otherPssKb` | {'int': 5119} |
| `processes` | {'int': 5119} |
| `pssFallbackProcesses` | {'int': 5119} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5119} |
| `boundedLogPssKb` | {'int': 5119} |
| `boxNodeOtherPssKb` | {'int': 5119} |
| `cookiePersistPssKb` | {'int': 5119} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5119} |
| `execDaemonWindowProcesses` | {'int': 5119} |
| `execDaemonWindowPssKb` | {'int': 5119} |
| `kind` | {'str': 5119} |
| `playwrightServerPssKb` | {'int': 5119} |
| `playwrightWorkerPssKb` | {'int': 5119} |
| `sandHostPssKb` | {'int': 5119} |
| `sessionSyncPssKb` | {'int': 5119} |
| `supervisorPssKb` | {'int': 5119} |
| `uaGovernorPssKb` | {'int': 5119} |
| `unrecognizedNodeProcesses` | {'int': 5119} |
| `unrecognizedNodePssKb` | {'int': 5119} |
| `webBotAuthPssKb` | {'int': 5119} |
| `windowRouterPssKb` | {'int': 5119} |
| `xfcePanelPssKb` | {'int': 5119} |
| `xvfbPssKb` | {'int': 5119} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1150} |
| `kind` | {'str': 1150} |
| `source` | {'str': 1150} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5119 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
