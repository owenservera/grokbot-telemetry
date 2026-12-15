# sandbox_telemetry_parse — 2026-12-15 10:36:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2503062 lines=5496
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2442 |
| `process_role_sample` | 2442 |
| `store_fuse_start` | 604 |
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
| `chromeBrowserPssKb` | {'int': 2442} |
| `chromeGpuPssKb` | {'int': 2442} |
| `chromeOtherPssKb` | {'int': 2442} |
| `chromeProcesses` | {'int': 2442} |
| `chromeProfiles` | {'int': 2442} |
| `chromeRendererMaxPssKb` | {'int': 2442} |
| `chromeRendererPssKb` | {'int': 2442} |
| `chromeRenderers` | {'int': 2442} |
| `chromeTabs` | {'int': 2442} |
| `chromeTabsProbedProfiles` | {'int': 2442} |
| `chromeUtilityPssKb` | {'int': 2442} |
| `desktopPssKb` | {'int': 2442} |
| `hostPssKb` | {'int': 2442} |
| `kind` | {'str': 2442} |
| `memAvailableKb` | {'int': 2442} |
| `memTotalKb` | {'int': 2442} |
| `otherPssKb` | {'int': 2442} |
| `processes` | {'int': 2442} |
| `pssFallbackProcesses` | {'int': 2442} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2442} |
| `boundedLogPssKb` | {'int': 2442} |
| `boxNodeOtherPssKb` | {'int': 2442} |
| `cookiePersistPssKb` | {'int': 2442} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2442} |
| `execDaemonWindowProcesses` | {'int': 2442} |
| `execDaemonWindowPssKb` | {'int': 2442} |
| `kind` | {'str': 2442} |
| `playwrightServerPssKb` | {'int': 2442} |
| `playwrightWorkerPssKb` | {'int': 2442} |
| `sandHostPssKb` | {'int': 2442} |
| `sessionSyncPssKb` | {'int': 2442} |
| `supervisorPssKb` | {'int': 2442} |
| `uaGovernorPssKb` | {'int': 2442} |
| `unrecognizedNodeProcesses` | {'int': 2442} |
| `unrecognizedNodePssKb` | {'int': 2442} |
| `webBotAuthPssKb` | {'int': 2442} |
| `windowRouterPssKb` | {'int': 2442} |
| `xfcePanelPssKb` | {'int': 2442} |
| `xvfbPssKb` | {'int': 2442} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 604} |
| `kind` | {'str': 604} |
| `source` | {'str': 604} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2442 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
