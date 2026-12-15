# sandbox_telemetry_parse — 2026-12-15 14:57:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2690219 lines=5904
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2624 |
| `process_role_sample` | 2624 |
| `store_fuse_start` | 648 |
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
| `chromeBrowserPssKb` | {'int': 2624} |
| `chromeGpuPssKb` | {'int': 2624} |
| `chromeOtherPssKb` | {'int': 2624} |
| `chromeProcesses` | {'int': 2624} |
| `chromeProfiles` | {'int': 2624} |
| `chromeRendererMaxPssKb` | {'int': 2624} |
| `chromeRendererPssKb` | {'int': 2624} |
| `chromeRenderers` | {'int': 2624} |
| `chromeTabs` | {'int': 2624} |
| `chromeTabsProbedProfiles` | {'int': 2624} |
| `chromeUtilityPssKb` | {'int': 2624} |
| `desktopPssKb` | {'int': 2624} |
| `hostPssKb` | {'int': 2624} |
| `kind` | {'str': 2624} |
| `memAvailableKb` | {'int': 2624} |
| `memTotalKb` | {'int': 2624} |
| `otherPssKb` | {'int': 2624} |
| `processes` | {'int': 2624} |
| `pssFallbackProcesses` | {'int': 2624} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2624} |
| `boundedLogPssKb` | {'int': 2624} |
| `boxNodeOtherPssKb` | {'int': 2624} |
| `cookiePersistPssKb` | {'int': 2624} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2624} |
| `execDaemonWindowProcesses` | {'int': 2624} |
| `execDaemonWindowPssKb` | {'int': 2624} |
| `kind` | {'str': 2624} |
| `playwrightServerPssKb` | {'int': 2624} |
| `playwrightWorkerPssKb` | {'int': 2624} |
| `sandHostPssKb` | {'int': 2624} |
| `sessionSyncPssKb` | {'int': 2624} |
| `supervisorPssKb` | {'int': 2624} |
| `uaGovernorPssKb` | {'int': 2624} |
| `unrecognizedNodeProcesses` | {'int': 2624} |
| `unrecognizedNodePssKb` | {'int': 2624} |
| `webBotAuthPssKb` | {'int': 2624} |
| `windowRouterPssKb` | {'int': 2624} |
| `xfcePanelPssKb` | {'int': 2624} |
| `xvfbPssKb` | {'int': 2624} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 648} |
| `kind` | {'str': 648} |
| `source` | {'str': 648} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2624 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
