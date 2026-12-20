# sandbox_telemetry_parse — 2026-12-20 02:24:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6567903 lines=14255
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6407 |
| `process_role_sample` | 6407 |
| `store_fuse_start` | 1429 |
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
| `chromeBrowserPssKb` | {'int': 6407} |
| `chromeGpuPssKb` | {'int': 6407} |
| `chromeOtherPssKb` | {'int': 6407} |
| `chromeProcesses` | {'int': 6407} |
| `chromeProfiles` | {'int': 6407} |
| `chromeRendererMaxPssKb` | {'int': 6407} |
| `chromeRendererPssKb` | {'int': 6407} |
| `chromeRenderers` | {'int': 6407} |
| `chromeTabs` | {'int': 6407} |
| `chromeTabsProbedProfiles` | {'int': 6407} |
| `chromeUtilityPssKb` | {'int': 6407} |
| `desktopPssKb` | {'int': 6407} |
| `hostPssKb` | {'int': 6407} |
| `kind` | {'str': 6407} |
| `memAvailableKb` | {'int': 6407} |
| `memTotalKb` | {'int': 6407} |
| `otherPssKb` | {'int': 6407} |
| `processes` | {'int': 6407} |
| `pssFallbackProcesses` | {'int': 6407} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6407} |
| `boundedLogPssKb` | {'int': 6407} |
| `boxNodeOtherPssKb` | {'int': 6407} |
| `cookiePersistPssKb` | {'int': 6407} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6407} |
| `execDaemonWindowProcesses` | {'int': 6407} |
| `execDaemonWindowPssKb` | {'int': 6407} |
| `kind` | {'str': 6407} |
| `playwrightServerPssKb` | {'int': 6407} |
| `playwrightWorkerPssKb` | {'int': 6407} |
| `sandHostPssKb` | {'int': 6407} |
| `sessionSyncPssKb` | {'int': 6407} |
| `supervisorPssKb` | {'int': 6407} |
| `uaGovernorPssKb` | {'int': 6407} |
| `unrecognizedNodeProcesses` | {'int': 6407} |
| `unrecognizedNodePssKb` | {'int': 6407} |
| `webBotAuthPssKb` | {'int': 6407} |
| `windowRouterPssKb` | {'int': 6407} |
| `xfcePanelPssKb` | {'int': 6407} |
| `xvfbPssKb` | {'int': 6407} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1429} |
| `kind` | {'str': 1429} |
| `source` | {'str': 1429} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6407 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
