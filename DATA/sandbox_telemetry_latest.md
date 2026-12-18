# sandbox_telemetry_parse — 2026-12-18 13:03:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5822018 lines=12629
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5678 |
| `process_role_sample` | 5678 |
| `store_fuse_start` | 1263 |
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
| `chromeBrowserPssKb` | {'int': 5678} |
| `chromeGpuPssKb` | {'int': 5678} |
| `chromeOtherPssKb` | {'int': 5678} |
| `chromeProcesses` | {'int': 5678} |
| `chromeProfiles` | {'int': 5678} |
| `chromeRendererMaxPssKb` | {'int': 5678} |
| `chromeRendererPssKb` | {'int': 5678} |
| `chromeRenderers` | {'int': 5678} |
| `chromeTabs` | {'int': 5678} |
| `chromeTabsProbedProfiles` | {'int': 5678} |
| `chromeUtilityPssKb` | {'int': 5678} |
| `desktopPssKb` | {'int': 5678} |
| `hostPssKb` | {'int': 5678} |
| `kind` | {'str': 5678} |
| `memAvailableKb` | {'int': 5678} |
| `memTotalKb` | {'int': 5678} |
| `otherPssKb` | {'int': 5678} |
| `processes` | {'int': 5678} |
| `pssFallbackProcesses` | {'int': 5678} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5678} |
| `boundedLogPssKb` | {'int': 5678} |
| `boxNodeOtherPssKb` | {'int': 5678} |
| `cookiePersistPssKb` | {'int': 5678} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5678} |
| `execDaemonWindowProcesses` | {'int': 5678} |
| `execDaemonWindowPssKb` | {'int': 5678} |
| `kind` | {'str': 5678} |
| `playwrightServerPssKb` | {'int': 5678} |
| `playwrightWorkerPssKb` | {'int': 5678} |
| `sandHostPssKb` | {'int': 5678} |
| `sessionSyncPssKb` | {'int': 5678} |
| `supervisorPssKb` | {'int': 5678} |
| `uaGovernorPssKb` | {'int': 5678} |
| `unrecognizedNodeProcesses` | {'int': 5678} |
| `unrecognizedNodePssKb` | {'int': 5678} |
| `webBotAuthPssKb` | {'int': 5678} |
| `windowRouterPssKb` | {'int': 5678} |
| `xfcePanelPssKb` | {'int': 5678} |
| `xvfbPssKb` | {'int': 5678} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1263} |
| `kind` | {'str': 1263} |
| `source` | {'str': 1263} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5678 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
