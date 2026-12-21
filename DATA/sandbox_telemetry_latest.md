# sandbox_telemetry_parse — 2026-12-22 00:38:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7070059 lines=15329
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6899 |
| `process_role_sample` | 6899 |
| `store_fuse_start` | 1519 |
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
| `chromeBrowserPssKb` | {'int': 6899} |
| `chromeGpuPssKb` | {'int': 6899} |
| `chromeOtherPssKb` | {'int': 6899} |
| `chromeProcesses` | {'int': 6899} |
| `chromeProfiles` | {'int': 6899} |
| `chromeRendererMaxPssKb` | {'int': 6899} |
| `chromeRendererPssKb` | {'int': 6899} |
| `chromeRenderers` | {'int': 6899} |
| `chromeTabs` | {'int': 6899} |
| `chromeTabsProbedProfiles` | {'int': 6899} |
| `chromeUtilityPssKb` | {'int': 6899} |
| `desktopPssKb` | {'int': 6899} |
| `hostPssKb` | {'int': 6899} |
| `kind` | {'str': 6899} |
| `memAvailableKb` | {'int': 6899} |
| `memTotalKb` | {'int': 6899} |
| `otherPssKb` | {'int': 6899} |
| `processes` | {'int': 6899} |
| `pssFallbackProcesses` | {'int': 6899} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6899} |
| `boundedLogPssKb` | {'int': 6899} |
| `boxNodeOtherPssKb` | {'int': 6899} |
| `cookiePersistPssKb` | {'int': 6899} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6899} |
| `execDaemonWindowProcesses` | {'int': 6899} |
| `execDaemonWindowPssKb` | {'int': 6899} |
| `kind` | {'str': 6899} |
| `playwrightServerPssKb` | {'int': 6899} |
| `playwrightWorkerPssKb` | {'int': 6899} |
| `sandHostPssKb` | {'int': 6899} |
| `sessionSyncPssKb` | {'int': 6899} |
| `supervisorPssKb` | {'int': 6899} |
| `uaGovernorPssKb` | {'int': 6899} |
| `unrecognizedNodeProcesses` | {'int': 6899} |
| `unrecognizedNodePssKb` | {'int': 6899} |
| `webBotAuthPssKb` | {'int': 6899} |
| `windowRouterPssKb` | {'int': 6899} |
| `xfcePanelPssKb` | {'int': 6899} |
| `xvfbPssKb` | {'int': 6899} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1519} |
| `kind` | {'str': 1519} |
| `source` | {'str': 1519} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6899 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
