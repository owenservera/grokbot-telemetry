# sandbox_telemetry_parse — 2026-12-21 20:27:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6886399 lines=14934
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6719 |
| `process_role_sample` | 6719 |
| `store_fuse_start` | 1484 |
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
| `chromeBrowserPssKb` | {'int': 6719} |
| `chromeGpuPssKb` | {'int': 6719} |
| `chromeOtherPssKb` | {'int': 6719} |
| `chromeProcesses` | {'int': 6719} |
| `chromeProfiles` | {'int': 6719} |
| `chromeRendererMaxPssKb` | {'int': 6719} |
| `chromeRendererPssKb` | {'int': 6719} |
| `chromeRenderers` | {'int': 6719} |
| `chromeTabs` | {'int': 6719} |
| `chromeTabsProbedProfiles` | {'int': 6719} |
| `chromeUtilityPssKb` | {'int': 6719} |
| `desktopPssKb` | {'int': 6719} |
| `hostPssKb` | {'int': 6719} |
| `kind` | {'str': 6719} |
| `memAvailableKb` | {'int': 6719} |
| `memTotalKb` | {'int': 6719} |
| `otherPssKb` | {'int': 6719} |
| `processes` | {'int': 6719} |
| `pssFallbackProcesses` | {'int': 6719} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6719} |
| `boundedLogPssKb` | {'int': 6719} |
| `boxNodeOtherPssKb` | {'int': 6719} |
| `cookiePersistPssKb` | {'int': 6719} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6719} |
| `execDaemonWindowProcesses` | {'int': 6719} |
| `execDaemonWindowPssKb` | {'int': 6719} |
| `kind` | {'str': 6719} |
| `playwrightServerPssKb` | {'int': 6719} |
| `playwrightWorkerPssKb` | {'int': 6719} |
| `sandHostPssKb` | {'int': 6719} |
| `sessionSyncPssKb` | {'int': 6719} |
| `supervisorPssKb` | {'int': 6719} |
| `uaGovernorPssKb` | {'int': 6719} |
| `unrecognizedNodeProcesses` | {'int': 6719} |
| `unrecognizedNodePssKb` | {'int': 6719} |
| `webBotAuthPssKb` | {'int': 6719} |
| `windowRouterPssKb` | {'int': 6719} |
| `xfcePanelPssKb` | {'int': 6719} |
| `xvfbPssKb` | {'int': 6719} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1484} |
| `kind` | {'str': 1484} |
| `source` | {'str': 1484} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6719 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
