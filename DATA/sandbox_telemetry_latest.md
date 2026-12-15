# sandbox_telemetry_parse — 2026-12-15 13:43:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2638737 lines=5791
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2574 |
| `process_role_sample` | 2574 |
| `store_fuse_start` | 635 |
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
| `chromeBrowserPssKb` | {'int': 2574} |
| `chromeGpuPssKb` | {'int': 2574} |
| `chromeOtherPssKb` | {'int': 2574} |
| `chromeProcesses` | {'int': 2574} |
| `chromeProfiles` | {'int': 2574} |
| `chromeRendererMaxPssKb` | {'int': 2574} |
| `chromeRendererPssKb` | {'int': 2574} |
| `chromeRenderers` | {'int': 2574} |
| `chromeTabs` | {'int': 2574} |
| `chromeTabsProbedProfiles` | {'int': 2574} |
| `chromeUtilityPssKb` | {'int': 2574} |
| `desktopPssKb` | {'int': 2574} |
| `hostPssKb` | {'int': 2574} |
| `kind` | {'str': 2574} |
| `memAvailableKb` | {'int': 2574} |
| `memTotalKb` | {'int': 2574} |
| `otherPssKb` | {'int': 2574} |
| `processes` | {'int': 2574} |
| `pssFallbackProcesses` | {'int': 2574} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2574} |
| `boundedLogPssKb` | {'int': 2574} |
| `boxNodeOtherPssKb` | {'int': 2574} |
| `cookiePersistPssKb` | {'int': 2574} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2574} |
| `execDaemonWindowProcesses` | {'int': 2574} |
| `execDaemonWindowPssKb` | {'int': 2574} |
| `kind` | {'str': 2574} |
| `playwrightServerPssKb` | {'int': 2574} |
| `playwrightWorkerPssKb` | {'int': 2574} |
| `sandHostPssKb` | {'int': 2574} |
| `sessionSyncPssKb` | {'int': 2574} |
| `supervisorPssKb` | {'int': 2574} |
| `uaGovernorPssKb` | {'int': 2574} |
| `unrecognizedNodeProcesses` | {'int': 2574} |
| `unrecognizedNodePssKb` | {'int': 2574} |
| `webBotAuthPssKb` | {'int': 2574} |
| `windowRouterPssKb` | {'int': 2574} |
| `xfcePanelPssKb` | {'int': 2574} |
| `xvfbPssKb` | {'int': 2574} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 635} |
| `kind` | {'str': 635} |
| `source` | {'str': 635} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2574 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
