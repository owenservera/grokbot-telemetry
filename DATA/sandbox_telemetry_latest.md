# sandbox_telemetry_parse — 2026-12-21 16:44:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6726256 lines=14592
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6562 |
| `process_role_sample` | 6562 |
| `store_fuse_start` | 1456 |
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
| `chromeBrowserPssKb` | {'int': 6562} |
| `chromeGpuPssKb` | {'int': 6562} |
| `chromeOtherPssKb` | {'int': 6562} |
| `chromeProcesses` | {'int': 6562} |
| `chromeProfiles` | {'int': 6562} |
| `chromeRendererMaxPssKb` | {'int': 6562} |
| `chromeRendererPssKb` | {'int': 6562} |
| `chromeRenderers` | {'int': 6562} |
| `chromeTabs` | {'int': 6562} |
| `chromeTabsProbedProfiles` | {'int': 6562} |
| `chromeUtilityPssKb` | {'int': 6562} |
| `desktopPssKb` | {'int': 6562} |
| `hostPssKb` | {'int': 6562} |
| `kind` | {'str': 6562} |
| `memAvailableKb` | {'int': 6562} |
| `memTotalKb` | {'int': 6562} |
| `otherPssKb` | {'int': 6562} |
| `processes` | {'int': 6562} |
| `pssFallbackProcesses` | {'int': 6562} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6562} |
| `boundedLogPssKb` | {'int': 6562} |
| `boxNodeOtherPssKb` | {'int': 6562} |
| `cookiePersistPssKb` | {'int': 6562} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6562} |
| `execDaemonWindowProcesses` | {'int': 6562} |
| `execDaemonWindowPssKb` | {'int': 6562} |
| `kind` | {'str': 6562} |
| `playwrightServerPssKb` | {'int': 6562} |
| `playwrightWorkerPssKb` | {'int': 6562} |
| `sandHostPssKb` | {'int': 6562} |
| `sessionSyncPssKb` | {'int': 6562} |
| `supervisorPssKb` | {'int': 6562} |
| `uaGovernorPssKb` | {'int': 6562} |
| `unrecognizedNodeProcesses` | {'int': 6562} |
| `unrecognizedNodePssKb` | {'int': 6562} |
| `webBotAuthPssKb` | {'int': 6562} |
| `windowRouterPssKb` | {'int': 6562} |
| `xfcePanelPssKb` | {'int': 6562} |
| `xvfbPssKb` | {'int': 6562} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1456} |
| `kind` | {'str': 1456} |
| `source` | {'str': 1456} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6562 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
