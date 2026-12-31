# sandbox_telemetry_parse — 2026-12-31 20:20:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5139833 lines=7331
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3316 |
| `process_role_sample` | 3316 |
| `store_fuse_start` | 687 |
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
| `chromeBrowserPssKb` | {'int': 3316} |
| `chromeGpuPssKb` | {'int': 3316} |
| `chromeOtherPssKb` | {'int': 3316} |
| `chromeProcesses` | {'int': 3316} |
| `chromeProfiles` | {'int': 3316} |
| `chromeRendererMaxPssKb` | {'int': 3316} |
| `chromeRendererPssKb` | {'int': 3316} |
| `chromeRenderers` | {'int': 3316} |
| `chromeTabs` | {'int': 3316} |
| `chromeTabsProbedProfiles` | {'int': 3316} |
| `chromeUtilityPssKb` | {'int': 3316} |
| `desktopPssKb` | {'int': 3316} |
| `hostPssKb` | {'int': 3316} |
| `initMode` | {'str': 3316} |
| `kind` | {'str': 3316} |
| `memAvailableKb` | {'int': 3316} |
| `memTotalKb` | {'int': 3316} |
| `memoryTuning` | {'bool': 3316} |
| `otherPssKb` | {'int': 3316} |
| `processes` | {'int': 3316} |
| `pssFallbackProcesses` | {'int': 3316} |
| `pssShmemKb` | {'int': 3316} |
| `shmemKb` | {'int': 3316} |
| `systemdProcesses` | {'int': 3316} |
| `systemdPssKb` | {'int': 3316} |
| `tmpfsDevShmKb` | {'int': 3316} |
| `tmpfsOtherKb` | {'int': 3316} |
| `tmpfsRunKb` | {'int': 3316} |
| `tmpfsRunUserKb` | {'int': 3316} |
| `tmpfsTailnetKb` | {'int': 3316} |
| `tmpfsTotalUsedKb` | {'int': 3316} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3316} |
| `boundedLogPssKb` | {'int': 3316} |
| `boxNodeOtherPssKb` | {'int': 3316} |
| `boxSystemPssKb` | {'int': 3316} |
| `cookiePersistPssKb` | {'int': 3316} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3316} |
| `desktopOtherPssKb` | {'int': 3316} |
| `egressTunnelPssKb` | {'int': 3316} |
| `execDaemonPrimaryPssKb` | {'int': 3316} |
| `execDaemonWindowProcesses` | {'int': 3316} |
| `execDaemonWindowPssKb` | {'int': 3316} |
| `exitWatchPssKb` | {'int': 3316} |
| `kind` | {'str': 3316} |
| `memoryTuning` | {'bool': 3316} |
| `memoryWatchPssKb` | {'int': 3316} |
| `picomPssKb` | {'int': 3316} |
| `playwrightServerPssKb` | {'int': 3316} |
| `playwrightWorkerPssKb` | {'int': 3316} |
| `sandHostPssKb` | {'int': 3316} |
| `sessionSyncPssKb` | {'int': 3316} |
| `storeFusePssKb` | {'int': 3316} |
| `supervisorPssKb` | {'int': 3316} |
| `systemdJournaldPssKb` | {'int': 3316} |
| `systemdOtherPssKb` | {'int': 3316} |
| `trustAnchorsPssKb` | {'int': 3316} |
| `uaGovernorPssKb` | {'int': 3316} |
| `unrecognizedNodeProcesses` | {'int': 3316} |
| `unrecognizedNodePssKb` | {'int': 3316} |
| `unrecognizedOtherPssKb` | {'int': 3316} |
| `webBotAuthPssKb` | {'int': 3316} |
| `websockifyPssKb` | {'int': 3316} |
| `windowRouterPssKb` | {'int': 3316} |
| `x11vncPssKb` | {'int': 3316} |
| `xfcePanelPssKb` | {'int': 3316} |
| `xfwm4PssKb` | {'int': 3316} |
| `xvfbPssKb` | {'int': 3316} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 687} |
| `kind` | {'str': 687} |
| `source` | {'str': 687} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3316 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
