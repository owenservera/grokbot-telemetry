# sandbox_telemetry_parse — 2026-12-18 08:03:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5604300 lines=12158
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5465 |
| `process_role_sample` | 5465 |
| `store_fuse_start` | 1218 |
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
| `chromeBrowserPssKb` | {'int': 5465} |
| `chromeGpuPssKb` | {'int': 5465} |
| `chromeOtherPssKb` | {'int': 5465} |
| `chromeProcesses` | {'int': 5465} |
| `chromeProfiles` | {'int': 5465} |
| `chromeRendererMaxPssKb` | {'int': 5465} |
| `chromeRendererPssKb` | {'int': 5465} |
| `chromeRenderers` | {'int': 5465} |
| `chromeTabs` | {'int': 5465} |
| `chromeTabsProbedProfiles` | {'int': 5465} |
| `chromeUtilityPssKb` | {'int': 5465} |
| `desktopPssKb` | {'int': 5465} |
| `hostPssKb` | {'int': 5465} |
| `kind` | {'str': 5465} |
| `memAvailableKb` | {'int': 5465} |
| `memTotalKb` | {'int': 5465} |
| `otherPssKb` | {'int': 5465} |
| `processes` | {'int': 5465} |
| `pssFallbackProcesses` | {'int': 5465} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5465} |
| `boundedLogPssKb` | {'int': 5465} |
| `boxNodeOtherPssKb` | {'int': 5465} |
| `cookiePersistPssKb` | {'int': 5465} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5465} |
| `execDaemonWindowProcesses` | {'int': 5465} |
| `execDaemonWindowPssKb` | {'int': 5465} |
| `kind` | {'str': 5465} |
| `playwrightServerPssKb` | {'int': 5465} |
| `playwrightWorkerPssKb` | {'int': 5465} |
| `sandHostPssKb` | {'int': 5465} |
| `sessionSyncPssKb` | {'int': 5465} |
| `supervisorPssKb` | {'int': 5465} |
| `uaGovernorPssKb` | {'int': 5465} |
| `unrecognizedNodeProcesses` | {'int': 5465} |
| `unrecognizedNodePssKb` | {'int': 5465} |
| `webBotAuthPssKb` | {'int': 5465} |
| `windowRouterPssKb` | {'int': 5465} |
| `xfcePanelPssKb` | {'int': 5465} |
| `xvfbPssKb` | {'int': 5465} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1218} |
| `kind` | {'str': 1218} |
| `source` | {'str': 1218} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5465 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
