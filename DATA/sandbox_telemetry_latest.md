# sandbox_telemetry_parse — 2026-12-15 14:26:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2671739 lines=5864
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2606 |
| `process_role_sample` | 2606 |
| `store_fuse_start` | 644 |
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
| `chromeBrowserPssKb` | {'int': 2606} |
| `chromeGpuPssKb` | {'int': 2606} |
| `chromeOtherPssKb` | {'int': 2606} |
| `chromeProcesses` | {'int': 2606} |
| `chromeProfiles` | {'int': 2606} |
| `chromeRendererMaxPssKb` | {'int': 2606} |
| `chromeRendererPssKb` | {'int': 2606} |
| `chromeRenderers` | {'int': 2606} |
| `chromeTabs` | {'int': 2606} |
| `chromeTabsProbedProfiles` | {'int': 2606} |
| `chromeUtilityPssKb` | {'int': 2606} |
| `desktopPssKb` | {'int': 2606} |
| `hostPssKb` | {'int': 2606} |
| `kind` | {'str': 2606} |
| `memAvailableKb` | {'int': 2606} |
| `memTotalKb` | {'int': 2606} |
| `otherPssKb` | {'int': 2606} |
| `processes` | {'int': 2606} |
| `pssFallbackProcesses` | {'int': 2606} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2606} |
| `boundedLogPssKb` | {'int': 2606} |
| `boxNodeOtherPssKb` | {'int': 2606} |
| `cookiePersistPssKb` | {'int': 2606} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2606} |
| `execDaemonWindowProcesses` | {'int': 2606} |
| `execDaemonWindowPssKb` | {'int': 2606} |
| `kind` | {'str': 2606} |
| `playwrightServerPssKb` | {'int': 2606} |
| `playwrightWorkerPssKb` | {'int': 2606} |
| `sandHostPssKb` | {'int': 2606} |
| `sessionSyncPssKb` | {'int': 2606} |
| `supervisorPssKb` | {'int': 2606} |
| `uaGovernorPssKb` | {'int': 2606} |
| `unrecognizedNodeProcesses` | {'int': 2606} |
| `unrecognizedNodePssKb` | {'int': 2606} |
| `webBotAuthPssKb` | {'int': 2606} |
| `windowRouterPssKb` | {'int': 2606} |
| `xfcePanelPssKb` | {'int': 2606} |
| `xvfbPssKb` | {'int': 2606} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 644} |
| `kind` | {'str': 644} |
| `source` | {'str': 644} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2606 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
