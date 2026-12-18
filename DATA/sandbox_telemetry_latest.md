# sandbox_telemetry_parse — 2026-12-18 15:26:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5908080 lines=12818
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5762 |
| `process_role_sample` | 5762 |
| `store_fuse_start` | 1284 |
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
| `chromeBrowserPssKb` | {'int': 5762} |
| `chromeGpuPssKb` | {'int': 5762} |
| `chromeOtherPssKb` | {'int': 5762} |
| `chromeProcesses` | {'int': 5762} |
| `chromeProfiles` | {'int': 5762} |
| `chromeRendererMaxPssKb` | {'int': 5762} |
| `chromeRendererPssKb` | {'int': 5762} |
| `chromeRenderers` | {'int': 5762} |
| `chromeTabs` | {'int': 5762} |
| `chromeTabsProbedProfiles` | {'int': 5762} |
| `chromeUtilityPssKb` | {'int': 5762} |
| `desktopPssKb` | {'int': 5762} |
| `hostPssKb` | {'int': 5762} |
| `kind` | {'str': 5762} |
| `memAvailableKb` | {'int': 5762} |
| `memTotalKb` | {'int': 5762} |
| `otherPssKb` | {'int': 5762} |
| `processes` | {'int': 5762} |
| `pssFallbackProcesses` | {'int': 5762} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5762} |
| `boundedLogPssKb` | {'int': 5762} |
| `boxNodeOtherPssKb` | {'int': 5762} |
| `cookiePersistPssKb` | {'int': 5762} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5762} |
| `execDaemonWindowProcesses` | {'int': 5762} |
| `execDaemonWindowPssKb` | {'int': 5762} |
| `kind` | {'str': 5762} |
| `playwrightServerPssKb` | {'int': 5762} |
| `playwrightWorkerPssKb` | {'int': 5762} |
| `sandHostPssKb` | {'int': 5762} |
| `sessionSyncPssKb` | {'int': 5762} |
| `supervisorPssKb` | {'int': 5762} |
| `uaGovernorPssKb` | {'int': 5762} |
| `unrecognizedNodeProcesses` | {'int': 5762} |
| `unrecognizedNodePssKb` | {'int': 5762} |
| `webBotAuthPssKb` | {'int': 5762} |
| `windowRouterPssKb` | {'int': 5762} |
| `xfcePanelPssKb` | {'int': 5762} |
| `xvfbPssKb` | {'int': 5762} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1284} |
| `kind` | {'str': 1284} |
| `source` | {'str': 1284} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5762 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
