# sandbox_telemetry_parse — 2026-12-18 05:43:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5505027 lines=11941
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5368 |
| `process_role_sample` | 5368 |
| `store_fuse_start` | 1195 |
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
| `chromeBrowserPssKb` | {'int': 5368} |
| `chromeGpuPssKb` | {'int': 5368} |
| `chromeOtherPssKb` | {'int': 5368} |
| `chromeProcesses` | {'int': 5368} |
| `chromeProfiles` | {'int': 5368} |
| `chromeRendererMaxPssKb` | {'int': 5368} |
| `chromeRendererPssKb` | {'int': 5368} |
| `chromeRenderers` | {'int': 5368} |
| `chromeTabs` | {'int': 5368} |
| `chromeTabsProbedProfiles` | {'int': 5368} |
| `chromeUtilityPssKb` | {'int': 5368} |
| `desktopPssKb` | {'int': 5368} |
| `hostPssKb` | {'int': 5368} |
| `kind` | {'str': 5368} |
| `memAvailableKb` | {'int': 5368} |
| `memTotalKb` | {'int': 5368} |
| `otherPssKb` | {'int': 5368} |
| `processes` | {'int': 5368} |
| `pssFallbackProcesses` | {'int': 5368} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5368} |
| `boundedLogPssKb` | {'int': 5368} |
| `boxNodeOtherPssKb` | {'int': 5368} |
| `cookiePersistPssKb` | {'int': 5368} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5368} |
| `execDaemonWindowProcesses` | {'int': 5368} |
| `execDaemonWindowPssKb` | {'int': 5368} |
| `kind` | {'str': 5368} |
| `playwrightServerPssKb` | {'int': 5368} |
| `playwrightWorkerPssKb` | {'int': 5368} |
| `sandHostPssKb` | {'int': 5368} |
| `sessionSyncPssKb` | {'int': 5368} |
| `supervisorPssKb` | {'int': 5368} |
| `uaGovernorPssKb` | {'int': 5368} |
| `unrecognizedNodeProcesses` | {'int': 5368} |
| `unrecognizedNodePssKb` | {'int': 5368} |
| `webBotAuthPssKb` | {'int': 5368} |
| `windowRouterPssKb` | {'int': 5368} |
| `xfcePanelPssKb` | {'int': 5368} |
| `xvfbPssKb` | {'int': 5368} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1195} |
| `kind` | {'str': 1195} |
| `source` | {'str': 1195} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5368 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
