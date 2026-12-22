# sandbox_telemetry_parse — 2026-12-22 05:06:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7258395 lines=15741
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7083 |
| `process_role_sample` | 7083 |
| `store_fuse_start` | 1563 |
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
| `chromeBrowserPssKb` | {'int': 7083} |
| `chromeGpuPssKb` | {'int': 7083} |
| `chromeOtherPssKb` | {'int': 7083} |
| `chromeProcesses` | {'int': 7083} |
| `chromeProfiles` | {'int': 7083} |
| `chromeRendererMaxPssKb` | {'int': 7083} |
| `chromeRendererPssKb` | {'int': 7083} |
| `chromeRenderers` | {'int': 7083} |
| `chromeTabs` | {'int': 7083} |
| `chromeTabsProbedProfiles` | {'int': 7083} |
| `chromeUtilityPssKb` | {'int': 7083} |
| `desktopPssKb` | {'int': 7083} |
| `hostPssKb` | {'int': 7083} |
| `kind` | {'str': 7083} |
| `memAvailableKb` | {'int': 7083} |
| `memTotalKb` | {'int': 7083} |
| `otherPssKb` | {'int': 7083} |
| `processes` | {'int': 7083} |
| `pssFallbackProcesses` | {'int': 7083} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7083} |
| `boundedLogPssKb` | {'int': 7083} |
| `boxNodeOtherPssKb` | {'int': 7083} |
| `cookiePersistPssKb` | {'int': 7083} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7083} |
| `execDaemonWindowProcesses` | {'int': 7083} |
| `execDaemonWindowPssKb` | {'int': 7083} |
| `kind` | {'str': 7083} |
| `playwrightServerPssKb` | {'int': 7083} |
| `playwrightWorkerPssKb` | {'int': 7083} |
| `sandHostPssKb` | {'int': 7083} |
| `sessionSyncPssKb` | {'int': 7083} |
| `supervisorPssKb` | {'int': 7083} |
| `uaGovernorPssKb` | {'int': 7083} |
| `unrecognizedNodeProcesses` | {'int': 7083} |
| `unrecognizedNodePssKb` | {'int': 7083} |
| `webBotAuthPssKb` | {'int': 7083} |
| `windowRouterPssKb` | {'int': 7083} |
| `xfcePanelPssKb` | {'int': 7083} |
| `xvfbPssKb` | {'int': 7083} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1563} |
| `kind` | {'str': 1563} |
| `source` | {'str': 1563} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7083 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
