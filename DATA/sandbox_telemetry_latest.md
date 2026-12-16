# sandbox_telemetry_parse — 2026-12-17 00:24:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4175261 lines=9088
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4071 |
| `process_role_sample` | 4071 |
| `store_fuse_start` | 936 |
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
| `chromeBrowserPssKb` | {'int': 4071} |
| `chromeGpuPssKb` | {'int': 4071} |
| `chromeOtherPssKb` | {'int': 4071} |
| `chromeProcesses` | {'int': 4071} |
| `chromeProfiles` | {'int': 4071} |
| `chromeRendererMaxPssKb` | {'int': 4071} |
| `chromeRendererPssKb` | {'int': 4071} |
| `chromeRenderers` | {'int': 4071} |
| `chromeTabs` | {'int': 4071} |
| `chromeTabsProbedProfiles` | {'int': 4071} |
| `chromeUtilityPssKb` | {'int': 4071} |
| `desktopPssKb` | {'int': 4071} |
| `hostPssKb` | {'int': 4071} |
| `kind` | {'str': 4071} |
| `memAvailableKb` | {'int': 4071} |
| `memTotalKb` | {'int': 4071} |
| `otherPssKb` | {'int': 4071} |
| `processes` | {'int': 4071} |
| `pssFallbackProcesses` | {'int': 4071} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4071} |
| `boundedLogPssKb` | {'int': 4071} |
| `boxNodeOtherPssKb` | {'int': 4071} |
| `cookiePersistPssKb` | {'int': 4071} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4071} |
| `execDaemonWindowProcesses` | {'int': 4071} |
| `execDaemonWindowPssKb` | {'int': 4071} |
| `kind` | {'str': 4071} |
| `playwrightServerPssKb` | {'int': 4071} |
| `playwrightWorkerPssKb` | {'int': 4071} |
| `sandHostPssKb` | {'int': 4071} |
| `sessionSyncPssKb` | {'int': 4071} |
| `supervisorPssKb` | {'int': 4071} |
| `uaGovernorPssKb` | {'int': 4071} |
| `unrecognizedNodeProcesses` | {'int': 4071} |
| `unrecognizedNodePssKb` | {'int': 4071} |
| `webBotAuthPssKb` | {'int': 4071} |
| `windowRouterPssKb` | {'int': 4071} |
| `xfcePanelPssKb` | {'int': 4071} |
| `xvfbPssKb` | {'int': 4071} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 936} |
| `kind` | {'str': 936} |
| `source` | {'str': 936} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4071 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
