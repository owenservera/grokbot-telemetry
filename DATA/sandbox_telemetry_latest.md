# sandbox_telemetry_parse — 2026-12-29 11:17:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1413644 lines=2015
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 912 |
| `process_role_sample` | 912 |
| `store_fuse_start` | 183 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 912} |
| `chromeGpuPssKb` | {'int': 912} |
| `chromeOtherPssKb` | {'int': 912} |
| `chromeProcesses` | {'int': 912} |
| `chromeProfiles` | {'int': 912} |
| `chromeRendererMaxPssKb` | {'int': 912} |
| `chromeRendererPssKb` | {'int': 912} |
| `chromeRenderers` | {'int': 912} |
| `chromeTabs` | {'int': 912} |
| `chromeTabsProbedProfiles` | {'int': 912} |
| `chromeUtilityPssKb` | {'int': 912} |
| `desktopPssKb` | {'int': 912} |
| `hostPssKb` | {'int': 912} |
| `initMode` | {'str': 912} |
| `kind` | {'str': 912} |
| `memAvailableKb` | {'int': 912} |
| `memTotalKb` | {'int': 912} |
| `memoryTuning` | {'bool': 912} |
| `otherPssKb` | {'int': 912} |
| `processes` | {'int': 912} |
| `pssFallbackProcesses` | {'int': 912} |
| `pssShmemKb` | {'int': 912} |
| `shmemKb` | {'int': 912} |
| `systemdProcesses` | {'int': 912} |
| `systemdPssKb` | {'int': 912} |
| `tmpfsDevShmKb` | {'int': 912} |
| `tmpfsOtherKb` | {'int': 912} |
| `tmpfsRunKb` | {'int': 912} |
| `tmpfsRunUserKb` | {'int': 912} |
| `tmpfsTailnetKb` | {'int': 912} |
| `tmpfsTotalUsedKb` | {'int': 912} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 912} |
| `boundedLogPssKb` | {'int': 912} |
| `boxNodeOtherPssKb` | {'int': 912} |
| `boxSystemPssKb` | {'int': 912} |
| `cookiePersistPssKb` | {'int': 912} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 912} |
| `desktopOtherPssKb` | {'int': 912} |
| `egressTunnelPssKb` | {'int': 912} |
| `execDaemonPrimaryPssKb` | {'int': 912} |
| `execDaemonWindowProcesses` | {'int': 912} |
| `execDaemonWindowPssKb` | {'int': 912} |
| `exitWatchPssKb` | {'int': 912} |
| `kind` | {'str': 912} |
| `memoryTuning` | {'bool': 912} |
| `memoryWatchPssKb` | {'int': 912} |
| `picomPssKb` | {'int': 912} |
| `playwrightServerPssKb` | {'int': 912} |
| `playwrightWorkerPssKb` | {'int': 912} |
| `sandHostPssKb` | {'int': 912} |
| `sessionSyncPssKb` | {'int': 912} |
| `storeFusePssKb` | {'int': 912} |
| `supervisorPssKb` | {'int': 912} |
| `systemdJournaldPssKb` | {'int': 912} |
| `systemdOtherPssKb` | {'int': 912} |
| `trustAnchorsPssKb` | {'int': 912} |
| `uaGovernorPssKb` | {'int': 912} |
| `unrecognizedNodeProcesses` | {'int': 912} |
| `unrecognizedNodePssKb` | {'int': 912} |
| `unrecognizedOtherPssKb` | {'int': 912} |
| `webBotAuthPssKb` | {'int': 912} |
| `websockifyPssKb` | {'int': 912} |
| `windowRouterPssKb` | {'int': 912} |
| `x11vncPssKb` | {'int': 912} |
| `xfcePanelPssKb` | {'int': 912} |
| `xfwm4PssKb` | {'int': 912} |
| `xvfbPssKb` | {'int': 912} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 183} |
| `kind` | {'str': 183} |
| `source` | {'str': 183} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=912 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
