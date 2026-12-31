# sandbox_telemetry_parse — 2027-01-01 00:04:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5386283 lines=7683
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3475 |
| `process_role_sample` | 3475 |
| `store_fuse_start` | 721 |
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
| `chromeBrowserPssKb` | {'int': 3475} |
| `chromeGpuPssKb` | {'int': 3475} |
| `chromeOtherPssKb` | {'int': 3475} |
| `chromeProcesses` | {'int': 3475} |
| `chromeProfiles` | {'int': 3475} |
| `chromeRendererMaxPssKb` | {'int': 3475} |
| `chromeRendererPssKb` | {'int': 3475} |
| `chromeRenderers` | {'int': 3475} |
| `chromeTabs` | {'int': 3475} |
| `chromeTabsProbedProfiles` | {'int': 3475} |
| `chromeUtilityPssKb` | {'int': 3475} |
| `desktopPssKb` | {'int': 3475} |
| `hostPssKb` | {'int': 3475} |
| `initMode` | {'str': 3475} |
| `kind` | {'str': 3475} |
| `memAvailableKb` | {'int': 3475} |
| `memTotalKb` | {'int': 3475} |
| `memoryTuning` | {'bool': 3475} |
| `otherPssKb` | {'int': 3475} |
| `processes` | {'int': 3475} |
| `pssFallbackProcesses` | {'int': 3475} |
| `pssShmemKb` | {'int': 3475} |
| `shmemKb` | {'int': 3475} |
| `systemdProcesses` | {'int': 3475} |
| `systemdPssKb` | {'int': 3475} |
| `tmpfsDevShmKb` | {'int': 3475} |
| `tmpfsOtherKb` | {'int': 3475} |
| `tmpfsRunKb` | {'int': 3475} |
| `tmpfsRunUserKb` | {'int': 3475} |
| `tmpfsTailnetKb` | {'int': 3475} |
| `tmpfsTotalUsedKb` | {'int': 3475} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3475} |
| `boundedLogPssKb` | {'int': 3475} |
| `boxNodeOtherPssKb` | {'int': 3475} |
| `boxSystemPssKb` | {'int': 3475} |
| `cookiePersistPssKb` | {'int': 3475} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3475} |
| `desktopOtherPssKb` | {'int': 3475} |
| `egressTunnelPssKb` | {'int': 3475} |
| `execDaemonPrimaryPssKb` | {'int': 3475} |
| `execDaemonWindowProcesses` | {'int': 3475} |
| `execDaemonWindowPssKb` | {'int': 3475} |
| `exitWatchPssKb` | {'int': 3475} |
| `kind` | {'str': 3475} |
| `memoryTuning` | {'bool': 3475} |
| `memoryWatchPssKb` | {'int': 3475} |
| `picomPssKb` | {'int': 3475} |
| `playwrightServerPssKb` | {'int': 3475} |
| `playwrightWorkerPssKb` | {'int': 3475} |
| `sandHostPssKb` | {'int': 3475} |
| `sessionSyncPssKb` | {'int': 3475} |
| `storeFusePssKb` | {'int': 3475} |
| `supervisorPssKb` | {'int': 3475} |
| `systemdJournaldPssKb` | {'int': 3475} |
| `systemdOtherPssKb` | {'int': 3475} |
| `trustAnchorsPssKb` | {'int': 3475} |
| `uaGovernorPssKb` | {'int': 3475} |
| `unrecognizedNodeProcesses` | {'int': 3475} |
| `unrecognizedNodePssKb` | {'int': 3475} |
| `unrecognizedOtherPssKb` | {'int': 3475} |
| `webBotAuthPssKb` | {'int': 3475} |
| `websockifyPssKb` | {'int': 3475} |
| `windowRouterPssKb` | {'int': 3475} |
| `x11vncPssKb` | {'int': 3475} |
| `xfcePanelPssKb` | {'int': 3475} |
| `xfwm4PssKb` | {'int': 3475} |
| `xvfbPssKb` | {'int': 3475} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 721} |
| `kind` | {'str': 721} |
| `source` | {'str': 721} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3475 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
