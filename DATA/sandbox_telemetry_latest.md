# sandbox_telemetry_parse — 2026-12-15 22:38:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3034993 lines=6643
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2960 |
| `process_role_sample` | 2960 |
| `store_fuse_start` | 713 |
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
| `chromeBrowserPssKb` | {'int': 2960} |
| `chromeGpuPssKb` | {'int': 2960} |
| `chromeOtherPssKb` | {'int': 2960} |
| `chromeProcesses` | {'int': 2960} |
| `chromeProfiles` | {'int': 2960} |
| `chromeRendererMaxPssKb` | {'int': 2960} |
| `chromeRendererPssKb` | {'int': 2960} |
| `chromeRenderers` | {'int': 2960} |
| `chromeTabs` | {'int': 2960} |
| `chromeTabsProbedProfiles` | {'int': 2960} |
| `chromeUtilityPssKb` | {'int': 2960} |
| `desktopPssKb` | {'int': 2960} |
| `hostPssKb` | {'int': 2960} |
| `kind` | {'str': 2960} |
| `memAvailableKb` | {'int': 2960} |
| `memTotalKb` | {'int': 2960} |
| `otherPssKb` | {'int': 2960} |
| `processes` | {'int': 2960} |
| `pssFallbackProcesses` | {'int': 2960} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2960} |
| `boundedLogPssKb` | {'int': 2960} |
| `boxNodeOtherPssKb` | {'int': 2960} |
| `cookiePersistPssKb` | {'int': 2960} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2960} |
| `execDaemonWindowProcesses` | {'int': 2960} |
| `execDaemonWindowPssKb` | {'int': 2960} |
| `kind` | {'str': 2960} |
| `playwrightServerPssKb` | {'int': 2960} |
| `playwrightWorkerPssKb` | {'int': 2960} |
| `sandHostPssKb` | {'int': 2960} |
| `sessionSyncPssKb` | {'int': 2960} |
| `supervisorPssKb` | {'int': 2960} |
| `uaGovernorPssKb` | {'int': 2960} |
| `unrecognizedNodeProcesses` | {'int': 2960} |
| `unrecognizedNodePssKb` | {'int': 2960} |
| `webBotAuthPssKb` | {'int': 2960} |
| `windowRouterPssKb` | {'int': 2960} |
| `xfcePanelPssKb` | {'int': 2960} |
| `xvfbPssKb` | {'int': 2960} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 713} |
| `kind` | {'str': 713} |
| `source` | {'str': 713} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2960 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
