# sandbox_telemetry_parse — 2027-01-02 17:30:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8075402 lines=11533
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5209 |
| `process_role_sample` | 5209 |
| `store_fuse_start` | 1101 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 5209} |
| `chromeGpuPssKb` | {'int': 5209} |
| `chromeOtherPssKb` | {'int': 5209} |
| `chromeProcesses` | {'int': 5209} |
| `chromeProfiles` | {'int': 5209} |
| `chromeRendererMaxPssKb` | {'int': 5209} |
| `chromeRendererPssKb` | {'int': 5209} |
| `chromeRenderers` | {'int': 5209} |
| `chromeTabs` | {'int': 5209} |
| `chromeTabsProbedProfiles` | {'int': 5209} |
| `chromeUtilityPssKb` | {'int': 5209} |
| `desktopPssKb` | {'int': 5209} |
| `hostPssKb` | {'int': 5209} |
| `initMode` | {'str': 5209} |
| `kind` | {'str': 5209} |
| `memAvailableKb` | {'int': 5209} |
| `memTotalKb` | {'int': 5209} |
| `memoryTuning` | {'bool': 5209} |
| `otherPssKb` | {'int': 5209} |
| `processes` | {'int': 5209} |
| `pssFallbackProcesses` | {'int': 5209} |
| `pssShmemKb` | {'int': 5209} |
| `shmemKb` | {'int': 5209} |
| `systemdProcesses` | {'int': 5209} |
| `systemdPssKb` | {'int': 5209} |
| `tmpfsDevShmKb` | {'int': 5209} |
| `tmpfsOtherKb` | {'int': 5209} |
| `tmpfsRunKb` | {'int': 5209} |
| `tmpfsRunUserKb` | {'int': 5209} |
| `tmpfsTailnetKb` | {'int': 5209} |
| `tmpfsTotalUsedKb` | {'int': 5209} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5209} |
| `boundedLogPssKb` | {'int': 5209} |
| `boxNodeOtherPssKb` | {'int': 5209} |
| `boxSystemPssKb` | {'int': 5209} |
| `cookiePersistPssKb` | {'int': 5209} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5209} |
| `desktopOtherPssKb` | {'int': 5209} |
| `egressTunnelPssKb` | {'int': 5209} |
| `execDaemonPrimaryPssKb` | {'int': 5209} |
| `execDaemonWindowProcesses` | {'int': 5209} |
| `execDaemonWindowPssKb` | {'int': 5209} |
| `exitWatchPssKb` | {'int': 5209} |
| `kind` | {'str': 5209} |
| `memoryTuning` | {'bool': 5209} |
| `memoryWatchPssKb` | {'int': 5209} |
| `picomPssKb` | {'int': 5209} |
| `playwrightServerPssKb` | {'int': 5209} |
| `playwrightWorkerPssKb` | {'int': 5209} |
| `sandHostPssKb` | {'int': 5209} |
| `sessionSyncPssKb` | {'int': 5209} |
| `storeFusePssKb` | {'int': 5209} |
| `supervisorPssKb` | {'int': 5209} |
| `systemdJournaldPssKb` | {'int': 5209} |
| `systemdOtherPssKb` | {'int': 5209} |
| `trustAnchorsPssKb` | {'int': 5209} |
| `uaGovernorPssKb` | {'int': 5209} |
| `unrecognizedNodeProcesses` | {'int': 5209} |
| `unrecognizedNodePssKb` | {'int': 5209} |
| `unrecognizedOtherPssKb` | {'int': 5209} |
| `webBotAuthPssKb` | {'int': 5209} |
| `websockifyPssKb` | {'int': 5209} |
| `windowRouterPssKb` | {'int': 5209} |
| `x11vncPssKb` | {'int': 5209} |
| `xfcePanelPssKb` | {'int': 5209} |
| `xfwm4PssKb` | {'int': 5209} |
| `xvfbPssKb` | {'int': 5209} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1101} |
| `kind` | {'str': 1101} |
| `source` | {'str': 1101} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5209 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
