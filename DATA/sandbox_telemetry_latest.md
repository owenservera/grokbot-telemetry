# sandbox_telemetry_parse — 2026-12-16 06:05:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3345162 lines=7322
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3261 |
| `process_role_sample` | 3261 |
| `store_fuse_start` | 790 |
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
| `chromeBrowserPssKb` | {'int': 3261} |
| `chromeGpuPssKb` | {'int': 3261} |
| `chromeOtherPssKb` | {'int': 3261} |
| `chromeProcesses` | {'int': 3261} |
| `chromeProfiles` | {'int': 3261} |
| `chromeRendererMaxPssKb` | {'int': 3261} |
| `chromeRendererPssKb` | {'int': 3261} |
| `chromeRenderers` | {'int': 3261} |
| `chromeTabs` | {'int': 3261} |
| `chromeTabsProbedProfiles` | {'int': 3261} |
| `chromeUtilityPssKb` | {'int': 3261} |
| `desktopPssKb` | {'int': 3261} |
| `hostPssKb` | {'int': 3261} |
| `kind` | {'str': 3261} |
| `memAvailableKb` | {'int': 3261} |
| `memTotalKb` | {'int': 3261} |
| `otherPssKb` | {'int': 3261} |
| `processes` | {'int': 3261} |
| `pssFallbackProcesses` | {'int': 3261} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3261} |
| `boundedLogPssKb` | {'int': 3261} |
| `boxNodeOtherPssKb` | {'int': 3261} |
| `cookiePersistPssKb` | {'int': 3261} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3261} |
| `execDaemonWindowProcesses` | {'int': 3261} |
| `execDaemonWindowPssKb` | {'int': 3261} |
| `kind` | {'str': 3261} |
| `playwrightServerPssKb` | {'int': 3261} |
| `playwrightWorkerPssKb` | {'int': 3261} |
| `sandHostPssKb` | {'int': 3261} |
| `sessionSyncPssKb` | {'int': 3261} |
| `supervisorPssKb` | {'int': 3261} |
| `uaGovernorPssKb` | {'int': 3261} |
| `unrecognizedNodeProcesses` | {'int': 3261} |
| `unrecognizedNodePssKb` | {'int': 3261} |
| `webBotAuthPssKb` | {'int': 3261} |
| `windowRouterPssKb` | {'int': 3261} |
| `xfcePanelPssKb` | {'int': 3261} |
| `xvfbPssKb` | {'int': 3261} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 790} |
| `kind` | {'str': 790} |
| `source` | {'str': 790} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3261 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
