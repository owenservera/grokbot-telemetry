# sandbox_telemetry_parse — 2026-12-30 14:33:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3225402 lines=4580
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2082 |
| `process_role_sample` | 2082 |
| `store_fuse_start` | 408 |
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
| `chromeBrowserPssKb` | {'int': 2082} |
| `chromeGpuPssKb` | {'int': 2082} |
| `chromeOtherPssKb` | {'int': 2082} |
| `chromeProcesses` | {'int': 2082} |
| `chromeProfiles` | {'int': 2082} |
| `chromeRendererMaxPssKb` | {'int': 2082} |
| `chromeRendererPssKb` | {'int': 2082} |
| `chromeRenderers` | {'int': 2082} |
| `chromeTabs` | {'int': 2082} |
| `chromeTabsProbedProfiles` | {'int': 2082} |
| `chromeUtilityPssKb` | {'int': 2082} |
| `desktopPssKb` | {'int': 2082} |
| `hostPssKb` | {'int': 2082} |
| `initMode` | {'str': 2082} |
| `kind` | {'str': 2082} |
| `memAvailableKb` | {'int': 2082} |
| `memTotalKb` | {'int': 2082} |
| `memoryTuning` | {'bool': 2082} |
| `otherPssKb` | {'int': 2082} |
| `processes` | {'int': 2082} |
| `pssFallbackProcesses` | {'int': 2082} |
| `pssShmemKb` | {'int': 2082} |
| `shmemKb` | {'int': 2082} |
| `systemdProcesses` | {'int': 2082} |
| `systemdPssKb` | {'int': 2082} |
| `tmpfsDevShmKb` | {'int': 2082} |
| `tmpfsOtherKb` | {'int': 2082} |
| `tmpfsRunKb` | {'int': 2082} |
| `tmpfsRunUserKb` | {'int': 2082} |
| `tmpfsTailnetKb` | {'int': 2082} |
| `tmpfsTotalUsedKb` | {'int': 2082} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2082} |
| `boundedLogPssKb` | {'int': 2082} |
| `boxNodeOtherPssKb` | {'int': 2082} |
| `boxSystemPssKb` | {'int': 2082} |
| `cookiePersistPssKb` | {'int': 2082} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2082} |
| `desktopOtherPssKb` | {'int': 2082} |
| `egressTunnelPssKb` | {'int': 2082} |
| `execDaemonPrimaryPssKb` | {'int': 2082} |
| `execDaemonWindowProcesses` | {'int': 2082} |
| `execDaemonWindowPssKb` | {'int': 2082} |
| `exitWatchPssKb` | {'int': 2082} |
| `kind` | {'str': 2082} |
| `memoryTuning` | {'bool': 2082} |
| `memoryWatchPssKb` | {'int': 2082} |
| `picomPssKb` | {'int': 2082} |
| `playwrightServerPssKb` | {'int': 2082} |
| `playwrightWorkerPssKb` | {'int': 2082} |
| `sandHostPssKb` | {'int': 2082} |
| `sessionSyncPssKb` | {'int': 2082} |
| `storeFusePssKb` | {'int': 2082} |
| `supervisorPssKb` | {'int': 2082} |
| `systemdJournaldPssKb` | {'int': 2082} |
| `systemdOtherPssKb` | {'int': 2082} |
| `trustAnchorsPssKb` | {'int': 2082} |
| `uaGovernorPssKb` | {'int': 2082} |
| `unrecognizedNodeProcesses` | {'int': 2082} |
| `unrecognizedNodePssKb` | {'int': 2082} |
| `unrecognizedOtherPssKb` | {'int': 2082} |
| `webBotAuthPssKb` | {'int': 2082} |
| `websockifyPssKb` | {'int': 2082} |
| `windowRouterPssKb` | {'int': 2082} |
| `x11vncPssKb` | {'int': 2082} |
| `xfcePanelPssKb` | {'int': 2082} |
| `xfwm4PssKb` | {'int': 2082} |
| `xvfbPssKb` | {'int': 2082} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 408} |
| `kind` | {'str': 408} |
| `source` | {'str': 408} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2082 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
