# sandbox_telemetry_parse — 2026-12-15 17:37:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2806538 lines=6158
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2737 |
| `process_role_sample` | 2737 |
| `store_fuse_start` | 674 |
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
| `chromeBrowserPssKb` | {'int': 2737} |
| `chromeGpuPssKb` | {'int': 2737} |
| `chromeOtherPssKb` | {'int': 2737} |
| `chromeProcesses` | {'int': 2737} |
| `chromeProfiles` | {'int': 2737} |
| `chromeRendererMaxPssKb` | {'int': 2737} |
| `chromeRendererPssKb` | {'int': 2737} |
| `chromeRenderers` | {'int': 2737} |
| `chromeTabs` | {'int': 2737} |
| `chromeTabsProbedProfiles` | {'int': 2737} |
| `chromeUtilityPssKb` | {'int': 2737} |
| `desktopPssKb` | {'int': 2737} |
| `hostPssKb` | {'int': 2737} |
| `kind` | {'str': 2737} |
| `memAvailableKb` | {'int': 2737} |
| `memTotalKb` | {'int': 2737} |
| `otherPssKb` | {'int': 2737} |
| `processes` | {'int': 2737} |
| `pssFallbackProcesses` | {'int': 2737} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2737} |
| `boundedLogPssKb` | {'int': 2737} |
| `boxNodeOtherPssKb` | {'int': 2737} |
| `cookiePersistPssKb` | {'int': 2737} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2737} |
| `execDaemonWindowProcesses` | {'int': 2737} |
| `execDaemonWindowPssKb` | {'int': 2737} |
| `kind` | {'str': 2737} |
| `playwrightServerPssKb` | {'int': 2737} |
| `playwrightWorkerPssKb` | {'int': 2737} |
| `sandHostPssKb` | {'int': 2737} |
| `sessionSyncPssKb` | {'int': 2737} |
| `supervisorPssKb` | {'int': 2737} |
| `uaGovernorPssKb` | {'int': 2737} |
| `unrecognizedNodeProcesses` | {'int': 2737} |
| `unrecognizedNodePssKb` | {'int': 2737} |
| `webBotAuthPssKb` | {'int': 2737} |
| `windowRouterPssKb` | {'int': 2737} |
| `xfcePanelPssKb` | {'int': 2737} |
| `xvfbPssKb` | {'int': 2737} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 674} |
| `kind` | {'str': 674} |
| `source` | {'str': 674} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2737 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
