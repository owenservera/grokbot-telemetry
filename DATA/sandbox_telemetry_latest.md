# sandbox_telemetry_parse — 2026-12-23 06:00:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8275187 lines=17947
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8072 |
| `process_role_sample` | 8072 |
| `store_fuse_start` | 1791 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 8072} |
| `chromeGpuPssKb` | {'int': 8072} |
| `chromeOtherPssKb` | {'int': 8072} |
| `chromeProcesses` | {'int': 8072} |
| `chromeProfiles` | {'int': 8072} |
| `chromeRendererMaxPssKb` | {'int': 8072} |
| `chromeRendererPssKb` | {'int': 8072} |
| `chromeRenderers` | {'int': 8072} |
| `chromeTabs` | {'int': 8072} |
| `chromeTabsProbedProfiles` | {'int': 8072} |
| `chromeUtilityPssKb` | {'int': 8072} |
| `desktopPssKb` | {'int': 8072} |
| `hostPssKb` | {'int': 8072} |
| `kind` | {'str': 8072} |
| `memAvailableKb` | {'int': 8072} |
| `memTotalKb` | {'int': 8072} |
| `otherPssKb` | {'int': 8072} |
| `processes` | {'int': 8072} |
| `pssFallbackProcesses` | {'int': 8072} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8072} |
| `boundedLogPssKb` | {'int': 8072} |
| `boxNodeOtherPssKb` | {'int': 8072} |
| `cookiePersistPssKb` | {'int': 8072} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8072} |
| `execDaemonWindowProcesses` | {'int': 8072} |
| `execDaemonWindowPssKb` | {'int': 8072} |
| `kind` | {'str': 8072} |
| `playwrightServerPssKb` | {'int': 8072} |
| `playwrightWorkerPssKb` | {'int': 8072} |
| `sandHostPssKb` | {'int': 8072} |
| `sessionSyncPssKb` | {'int': 8072} |
| `supervisorPssKb` | {'int': 8072} |
| `uaGovernorPssKb` | {'int': 8072} |
| `unrecognizedNodeProcesses` | {'int': 8072} |
| `unrecognizedNodePssKb` | {'int': 8072} |
| `webBotAuthPssKb` | {'int': 8072} |
| `windowRouterPssKb` | {'int': 8072} |
| `xfcePanelPssKb` | {'int': 8072} |
| `xvfbPssKb` | {'int': 8072} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1791} |
| `kind` | {'str': 1791} |
| `source` | {'str': 1791} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8072 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
