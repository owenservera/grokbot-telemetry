# sandbox_telemetry_parse — 2026-12-16 14:29:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3713330 lines=8108
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3620 |
| `process_role_sample` | 3620 |
| `store_fuse_start` | 858 |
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
| `chromeBrowserPssKb` | {'int': 3620} |
| `chromeGpuPssKb` | {'int': 3620} |
| `chromeOtherPssKb` | {'int': 3620} |
| `chromeProcesses` | {'int': 3620} |
| `chromeProfiles` | {'int': 3620} |
| `chromeRendererMaxPssKb` | {'int': 3620} |
| `chromeRendererPssKb` | {'int': 3620} |
| `chromeRenderers` | {'int': 3620} |
| `chromeTabs` | {'int': 3620} |
| `chromeTabsProbedProfiles` | {'int': 3620} |
| `chromeUtilityPssKb` | {'int': 3620} |
| `desktopPssKb` | {'int': 3620} |
| `hostPssKb` | {'int': 3620} |
| `kind` | {'str': 3620} |
| `memAvailableKb` | {'int': 3620} |
| `memTotalKb` | {'int': 3620} |
| `otherPssKb` | {'int': 3620} |
| `processes` | {'int': 3620} |
| `pssFallbackProcesses` | {'int': 3620} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3620} |
| `boundedLogPssKb` | {'int': 3620} |
| `boxNodeOtherPssKb` | {'int': 3620} |
| `cookiePersistPssKb` | {'int': 3620} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3620} |
| `execDaemonWindowProcesses` | {'int': 3620} |
| `execDaemonWindowPssKb` | {'int': 3620} |
| `kind` | {'str': 3620} |
| `playwrightServerPssKb` | {'int': 3620} |
| `playwrightWorkerPssKb` | {'int': 3620} |
| `sandHostPssKb` | {'int': 3620} |
| `sessionSyncPssKb` | {'int': 3620} |
| `supervisorPssKb` | {'int': 3620} |
| `uaGovernorPssKb` | {'int': 3620} |
| `unrecognizedNodeProcesses` | {'int': 3620} |
| `unrecognizedNodePssKb` | {'int': 3620} |
| `webBotAuthPssKb` | {'int': 3620} |
| `windowRouterPssKb` | {'int': 3620} |
| `xfcePanelPssKb` | {'int': 3620} |
| `xvfbPssKb` | {'int': 3620} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 858} |
| `kind` | {'str': 858} |
| `source` | {'str': 858} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3620 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
