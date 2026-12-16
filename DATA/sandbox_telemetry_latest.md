# sandbox_telemetry_parse — 2026-12-16 02:26:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3193775 lines=6992
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3114 |
| `process_role_sample` | 3114 |
| `store_fuse_start` | 754 |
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
| `chromeBrowserPssKb` | {'int': 3114} |
| `chromeGpuPssKb` | {'int': 3114} |
| `chromeOtherPssKb` | {'int': 3114} |
| `chromeProcesses` | {'int': 3114} |
| `chromeProfiles` | {'int': 3114} |
| `chromeRendererMaxPssKb` | {'int': 3114} |
| `chromeRendererPssKb` | {'int': 3114} |
| `chromeRenderers` | {'int': 3114} |
| `chromeTabs` | {'int': 3114} |
| `chromeTabsProbedProfiles` | {'int': 3114} |
| `chromeUtilityPssKb` | {'int': 3114} |
| `desktopPssKb` | {'int': 3114} |
| `hostPssKb` | {'int': 3114} |
| `kind` | {'str': 3114} |
| `memAvailableKb` | {'int': 3114} |
| `memTotalKb` | {'int': 3114} |
| `otherPssKb` | {'int': 3114} |
| `processes` | {'int': 3114} |
| `pssFallbackProcesses` | {'int': 3114} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3114} |
| `boundedLogPssKb` | {'int': 3114} |
| `boxNodeOtherPssKb` | {'int': 3114} |
| `cookiePersistPssKb` | {'int': 3114} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3114} |
| `execDaemonWindowProcesses` | {'int': 3114} |
| `execDaemonWindowPssKb` | {'int': 3114} |
| `kind` | {'str': 3114} |
| `playwrightServerPssKb` | {'int': 3114} |
| `playwrightWorkerPssKb` | {'int': 3114} |
| `sandHostPssKb` | {'int': 3114} |
| `sessionSyncPssKb` | {'int': 3114} |
| `supervisorPssKb` | {'int': 3114} |
| `uaGovernorPssKb` | {'int': 3114} |
| `unrecognizedNodeProcesses` | {'int': 3114} |
| `unrecognizedNodePssKb` | {'int': 3114} |
| `webBotAuthPssKb` | {'int': 3114} |
| `windowRouterPssKb` | {'int': 3114} |
| `xfcePanelPssKb` | {'int': 3114} |
| `xvfbPssKb` | {'int': 3114} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 754} |
| `kind` | {'str': 754} |
| `source` | {'str': 754} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3114 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
