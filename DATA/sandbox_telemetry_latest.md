# sandbox_telemetry_parse — 2026-12-30 21:28:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3675152 lines=5224
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2372 |
| `process_role_sample` | 2372 |
| `store_fuse_start` | 470 |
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
| `chromeBrowserPssKb` | {'int': 2372} |
| `chromeGpuPssKb` | {'int': 2372} |
| `chromeOtherPssKb` | {'int': 2372} |
| `chromeProcesses` | {'int': 2372} |
| `chromeProfiles` | {'int': 2372} |
| `chromeRendererMaxPssKb` | {'int': 2372} |
| `chromeRendererPssKb` | {'int': 2372} |
| `chromeRenderers` | {'int': 2372} |
| `chromeTabs` | {'int': 2372} |
| `chromeTabsProbedProfiles` | {'int': 2372} |
| `chromeUtilityPssKb` | {'int': 2372} |
| `desktopPssKb` | {'int': 2372} |
| `hostPssKb` | {'int': 2372} |
| `initMode` | {'str': 2372} |
| `kind` | {'str': 2372} |
| `memAvailableKb` | {'int': 2372} |
| `memTotalKb` | {'int': 2372} |
| `memoryTuning` | {'bool': 2372} |
| `otherPssKb` | {'int': 2372} |
| `processes` | {'int': 2372} |
| `pssFallbackProcesses` | {'int': 2372} |
| `pssShmemKb` | {'int': 2372} |
| `shmemKb` | {'int': 2372} |
| `systemdProcesses` | {'int': 2372} |
| `systemdPssKb` | {'int': 2372} |
| `tmpfsDevShmKb` | {'int': 2372} |
| `tmpfsOtherKb` | {'int': 2372} |
| `tmpfsRunKb` | {'int': 2372} |
| `tmpfsRunUserKb` | {'int': 2372} |
| `tmpfsTailnetKb` | {'int': 2372} |
| `tmpfsTotalUsedKb` | {'int': 2372} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2372} |
| `boundedLogPssKb` | {'int': 2372} |
| `boxNodeOtherPssKb` | {'int': 2372} |
| `boxSystemPssKb` | {'int': 2372} |
| `cookiePersistPssKb` | {'int': 2372} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2372} |
| `desktopOtherPssKb` | {'int': 2372} |
| `egressTunnelPssKb` | {'int': 2372} |
| `execDaemonPrimaryPssKb` | {'int': 2372} |
| `execDaemonWindowProcesses` | {'int': 2372} |
| `execDaemonWindowPssKb` | {'int': 2372} |
| `exitWatchPssKb` | {'int': 2372} |
| `kind` | {'str': 2372} |
| `memoryTuning` | {'bool': 2372} |
| `memoryWatchPssKb` | {'int': 2372} |
| `picomPssKb` | {'int': 2372} |
| `playwrightServerPssKb` | {'int': 2372} |
| `playwrightWorkerPssKb` | {'int': 2372} |
| `sandHostPssKb` | {'int': 2372} |
| `sessionSyncPssKb` | {'int': 2372} |
| `storeFusePssKb` | {'int': 2372} |
| `supervisorPssKb` | {'int': 2372} |
| `systemdJournaldPssKb` | {'int': 2372} |
| `systemdOtherPssKb` | {'int': 2372} |
| `trustAnchorsPssKb` | {'int': 2372} |
| `uaGovernorPssKb` | {'int': 2372} |
| `unrecognizedNodeProcesses` | {'int': 2372} |
| `unrecognizedNodePssKb` | {'int': 2372} |
| `unrecognizedOtherPssKb` | {'int': 2372} |
| `webBotAuthPssKb` | {'int': 2372} |
| `websockifyPssKb` | {'int': 2372} |
| `windowRouterPssKb` | {'int': 2372} |
| `x11vncPssKb` | {'int': 2372} |
| `xfcePanelPssKb` | {'int': 2372} |
| `xfwm4PssKb` | {'int': 2372} |
| `xvfbPssKb` | {'int': 2372} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 470} |
| `kind` | {'str': 470} |
| `source` | {'str': 470} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2372 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
