# sandbox_telemetry_parse — 2027-01-02 04:15:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7194922 lines=10280
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4641 |
| `process_role_sample` | 4641 |
| `store_fuse_start` | 986 |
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
| `chromeBrowserPssKb` | {'int': 4641} |
| `chromeGpuPssKb` | {'int': 4641} |
| `chromeOtherPssKb` | {'int': 4641} |
| `chromeProcesses` | {'int': 4641} |
| `chromeProfiles` | {'int': 4641} |
| `chromeRendererMaxPssKb` | {'int': 4641} |
| `chromeRendererPssKb` | {'int': 4641} |
| `chromeRenderers` | {'int': 4641} |
| `chromeTabs` | {'int': 4641} |
| `chromeTabsProbedProfiles` | {'int': 4641} |
| `chromeUtilityPssKb` | {'int': 4641} |
| `desktopPssKb` | {'int': 4641} |
| `hostPssKb` | {'int': 4641} |
| `initMode` | {'str': 4641} |
| `kind` | {'str': 4641} |
| `memAvailableKb` | {'int': 4641} |
| `memTotalKb` | {'int': 4641} |
| `memoryTuning` | {'bool': 4641} |
| `otherPssKb` | {'int': 4641} |
| `processes` | {'int': 4641} |
| `pssFallbackProcesses` | {'int': 4641} |
| `pssShmemKb` | {'int': 4641} |
| `shmemKb` | {'int': 4641} |
| `systemdProcesses` | {'int': 4641} |
| `systemdPssKb` | {'int': 4641} |
| `tmpfsDevShmKb` | {'int': 4641} |
| `tmpfsOtherKb` | {'int': 4641} |
| `tmpfsRunKb` | {'int': 4641} |
| `tmpfsRunUserKb` | {'int': 4641} |
| `tmpfsTailnetKb` | {'int': 4641} |
| `tmpfsTotalUsedKb` | {'int': 4641} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4641} |
| `boundedLogPssKb` | {'int': 4641} |
| `boxNodeOtherPssKb` | {'int': 4641} |
| `boxSystemPssKb` | {'int': 4641} |
| `cookiePersistPssKb` | {'int': 4641} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4641} |
| `desktopOtherPssKb` | {'int': 4641} |
| `egressTunnelPssKb` | {'int': 4641} |
| `execDaemonPrimaryPssKb` | {'int': 4641} |
| `execDaemonWindowProcesses` | {'int': 4641} |
| `execDaemonWindowPssKb` | {'int': 4641} |
| `exitWatchPssKb` | {'int': 4641} |
| `kind` | {'str': 4641} |
| `memoryTuning` | {'bool': 4641} |
| `memoryWatchPssKb` | {'int': 4641} |
| `picomPssKb` | {'int': 4641} |
| `playwrightServerPssKb` | {'int': 4641} |
| `playwrightWorkerPssKb` | {'int': 4641} |
| `sandHostPssKb` | {'int': 4641} |
| `sessionSyncPssKb` | {'int': 4641} |
| `storeFusePssKb` | {'int': 4641} |
| `supervisorPssKb` | {'int': 4641} |
| `systemdJournaldPssKb` | {'int': 4641} |
| `systemdOtherPssKb` | {'int': 4641} |
| `trustAnchorsPssKb` | {'int': 4641} |
| `uaGovernorPssKb` | {'int': 4641} |
| `unrecognizedNodeProcesses` | {'int': 4641} |
| `unrecognizedNodePssKb` | {'int': 4641} |
| `unrecognizedOtherPssKb` | {'int': 4641} |
| `webBotAuthPssKb` | {'int': 4641} |
| `websockifyPssKb` | {'int': 4641} |
| `windowRouterPssKb` | {'int': 4641} |
| `x11vncPssKb` | {'int': 4641} |
| `xfcePanelPssKb` | {'int': 4641} |
| `xfwm4PssKb` | {'int': 4641} |
| `xvfbPssKb` | {'int': 4641} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 986} |
| `kind` | {'str': 986} |
| `source` | {'str': 986} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4641 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
