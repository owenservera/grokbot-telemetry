# sandbox_telemetry_parse — 2026-12-15 15:25:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2712736 lines=5952
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2646 |
| `process_role_sample` | 2646 |
| `store_fuse_start` | 652 |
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
| `chromeBrowserPssKb` | {'int': 2646} |
| `chromeGpuPssKb` | {'int': 2646} |
| `chromeOtherPssKb` | {'int': 2646} |
| `chromeProcesses` | {'int': 2646} |
| `chromeProfiles` | {'int': 2646} |
| `chromeRendererMaxPssKb` | {'int': 2646} |
| `chromeRendererPssKb` | {'int': 2646} |
| `chromeRenderers` | {'int': 2646} |
| `chromeTabs` | {'int': 2646} |
| `chromeTabsProbedProfiles` | {'int': 2646} |
| `chromeUtilityPssKb` | {'int': 2646} |
| `desktopPssKb` | {'int': 2646} |
| `hostPssKb` | {'int': 2646} |
| `kind` | {'str': 2646} |
| `memAvailableKb` | {'int': 2646} |
| `memTotalKb` | {'int': 2646} |
| `otherPssKb` | {'int': 2646} |
| `processes` | {'int': 2646} |
| `pssFallbackProcesses` | {'int': 2646} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2646} |
| `boundedLogPssKb` | {'int': 2646} |
| `boxNodeOtherPssKb` | {'int': 2646} |
| `cookiePersistPssKb` | {'int': 2646} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2646} |
| `execDaemonWindowProcesses` | {'int': 2646} |
| `execDaemonWindowPssKb` | {'int': 2646} |
| `kind` | {'str': 2646} |
| `playwrightServerPssKb` | {'int': 2646} |
| `playwrightWorkerPssKb` | {'int': 2646} |
| `sandHostPssKb` | {'int': 2646} |
| `sessionSyncPssKb` | {'int': 2646} |
| `supervisorPssKb` | {'int': 2646} |
| `uaGovernorPssKb` | {'int': 2646} |
| `unrecognizedNodeProcesses` | {'int': 2646} |
| `unrecognizedNodePssKb` | {'int': 2646} |
| `webBotAuthPssKb` | {'int': 2646} |
| `windowRouterPssKb` | {'int': 2646} |
| `xfcePanelPssKb` | {'int': 2646} |
| `xvfbPssKb` | {'int': 2646} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 652} |
| `kind` | {'str': 652} |
| `source` | {'str': 652} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2646 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
