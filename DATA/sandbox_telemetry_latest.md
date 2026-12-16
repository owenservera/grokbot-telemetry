# sandbox_telemetry_parse — 2026-12-16 06:16:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3351376 lines=7336
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3267 |
| `process_role_sample` | 3267 |
| `store_fuse_start` | 792 |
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
| `chromeBrowserPssKb` | {'int': 3267} |
| `chromeGpuPssKb` | {'int': 3267} |
| `chromeOtherPssKb` | {'int': 3267} |
| `chromeProcesses` | {'int': 3267} |
| `chromeProfiles` | {'int': 3267} |
| `chromeRendererMaxPssKb` | {'int': 3267} |
| `chromeRendererPssKb` | {'int': 3267} |
| `chromeRenderers` | {'int': 3267} |
| `chromeTabs` | {'int': 3267} |
| `chromeTabsProbedProfiles` | {'int': 3267} |
| `chromeUtilityPssKb` | {'int': 3267} |
| `desktopPssKb` | {'int': 3267} |
| `hostPssKb` | {'int': 3267} |
| `kind` | {'str': 3267} |
| `memAvailableKb` | {'int': 3267} |
| `memTotalKb` | {'int': 3267} |
| `otherPssKb` | {'int': 3267} |
| `processes` | {'int': 3267} |
| `pssFallbackProcesses` | {'int': 3267} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3267} |
| `boundedLogPssKb` | {'int': 3267} |
| `boxNodeOtherPssKb` | {'int': 3267} |
| `cookiePersistPssKb` | {'int': 3267} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3267} |
| `execDaemonWindowProcesses` | {'int': 3267} |
| `execDaemonWindowPssKb` | {'int': 3267} |
| `kind` | {'str': 3267} |
| `playwrightServerPssKb` | {'int': 3267} |
| `playwrightWorkerPssKb` | {'int': 3267} |
| `sandHostPssKb` | {'int': 3267} |
| `sessionSyncPssKb` | {'int': 3267} |
| `supervisorPssKb` | {'int': 3267} |
| `uaGovernorPssKb` | {'int': 3267} |
| `unrecognizedNodeProcesses` | {'int': 3267} |
| `unrecognizedNodePssKb` | {'int': 3267} |
| `webBotAuthPssKb` | {'int': 3267} |
| `windowRouterPssKb` | {'int': 3267} |
| `xfcePanelPssKb` | {'int': 3267} |
| `xvfbPssKb` | {'int': 3267} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 792} |
| `kind` | {'str': 792} |
| `source` | {'str': 792} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3267 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
