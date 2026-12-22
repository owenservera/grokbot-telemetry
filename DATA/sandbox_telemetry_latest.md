# sandbox_telemetry_parse — 2026-12-22 12:21:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7548398 lines=16375
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7365 |
| `process_role_sample` | 7365 |
| `store_fuse_start` | 1633 |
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
| `chromeBrowserPssKb` | {'int': 7365} |
| `chromeGpuPssKb` | {'int': 7365} |
| `chromeOtherPssKb` | {'int': 7365} |
| `chromeProcesses` | {'int': 7365} |
| `chromeProfiles` | {'int': 7365} |
| `chromeRendererMaxPssKb` | {'int': 7365} |
| `chromeRendererPssKb` | {'int': 7365} |
| `chromeRenderers` | {'int': 7365} |
| `chromeTabs` | {'int': 7365} |
| `chromeTabsProbedProfiles` | {'int': 7365} |
| `chromeUtilityPssKb` | {'int': 7365} |
| `desktopPssKb` | {'int': 7365} |
| `hostPssKb` | {'int': 7365} |
| `kind` | {'str': 7365} |
| `memAvailableKb` | {'int': 7365} |
| `memTotalKb` | {'int': 7365} |
| `otherPssKb` | {'int': 7365} |
| `processes` | {'int': 7365} |
| `pssFallbackProcesses` | {'int': 7365} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7365} |
| `boundedLogPssKb` | {'int': 7365} |
| `boxNodeOtherPssKb` | {'int': 7365} |
| `cookiePersistPssKb` | {'int': 7365} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7365} |
| `execDaemonWindowProcesses` | {'int': 7365} |
| `execDaemonWindowPssKb` | {'int': 7365} |
| `kind` | {'str': 7365} |
| `playwrightServerPssKb` | {'int': 7365} |
| `playwrightWorkerPssKb` | {'int': 7365} |
| `sandHostPssKb` | {'int': 7365} |
| `sessionSyncPssKb` | {'int': 7365} |
| `supervisorPssKb` | {'int': 7365} |
| `uaGovernorPssKb` | {'int': 7365} |
| `unrecognizedNodeProcesses` | {'int': 7365} |
| `unrecognizedNodePssKb` | {'int': 7365} |
| `webBotAuthPssKb` | {'int': 7365} |
| `windowRouterPssKb` | {'int': 7365} |
| `xfcePanelPssKb` | {'int': 7365} |
| `xvfbPssKb` | {'int': 7365} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1633} |
| `kind` | {'str': 1633} |
| `source` | {'str': 1633} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7365 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
