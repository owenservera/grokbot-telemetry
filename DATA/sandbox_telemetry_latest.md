# sandbox_telemetry_parse — 2027-01-01 20:22:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6680703 lines=9551
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4309 |
| `process_role_sample` | 4309 |
| `store_fuse_start` | 921 |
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
| `chromeBrowserPssKb` | {'int': 4309} |
| `chromeGpuPssKb` | {'int': 4309} |
| `chromeOtherPssKb` | {'int': 4309} |
| `chromeProcesses` | {'int': 4309} |
| `chromeProfiles` | {'int': 4309} |
| `chromeRendererMaxPssKb` | {'int': 4309} |
| `chromeRendererPssKb` | {'int': 4309} |
| `chromeRenderers` | {'int': 4309} |
| `chromeTabs` | {'int': 4309} |
| `chromeTabsProbedProfiles` | {'int': 4309} |
| `chromeUtilityPssKb` | {'int': 4309} |
| `desktopPssKb` | {'int': 4309} |
| `hostPssKb` | {'int': 4309} |
| `initMode` | {'str': 4309} |
| `kind` | {'str': 4309} |
| `memAvailableKb` | {'int': 4309} |
| `memTotalKb` | {'int': 4309} |
| `memoryTuning` | {'bool': 4309} |
| `otherPssKb` | {'int': 4309} |
| `processes` | {'int': 4309} |
| `pssFallbackProcesses` | {'int': 4309} |
| `pssShmemKb` | {'int': 4309} |
| `shmemKb` | {'int': 4309} |
| `systemdProcesses` | {'int': 4309} |
| `systemdPssKb` | {'int': 4309} |
| `tmpfsDevShmKb` | {'int': 4309} |
| `tmpfsOtherKb` | {'int': 4309} |
| `tmpfsRunKb` | {'int': 4309} |
| `tmpfsRunUserKb` | {'int': 4309} |
| `tmpfsTailnetKb` | {'int': 4309} |
| `tmpfsTotalUsedKb` | {'int': 4309} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4309} |
| `boundedLogPssKb` | {'int': 4309} |
| `boxNodeOtherPssKb` | {'int': 4309} |
| `boxSystemPssKb` | {'int': 4309} |
| `cookiePersistPssKb` | {'int': 4309} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4309} |
| `desktopOtherPssKb` | {'int': 4309} |
| `egressTunnelPssKb` | {'int': 4309} |
| `execDaemonPrimaryPssKb` | {'int': 4309} |
| `execDaemonWindowProcesses` | {'int': 4309} |
| `execDaemonWindowPssKb` | {'int': 4309} |
| `exitWatchPssKb` | {'int': 4309} |
| `kind` | {'str': 4309} |
| `memoryTuning` | {'bool': 4309} |
| `memoryWatchPssKb` | {'int': 4309} |
| `picomPssKb` | {'int': 4309} |
| `playwrightServerPssKb` | {'int': 4309} |
| `playwrightWorkerPssKb` | {'int': 4309} |
| `sandHostPssKb` | {'int': 4309} |
| `sessionSyncPssKb` | {'int': 4309} |
| `storeFusePssKb` | {'int': 4309} |
| `supervisorPssKb` | {'int': 4309} |
| `systemdJournaldPssKb` | {'int': 4309} |
| `systemdOtherPssKb` | {'int': 4309} |
| `trustAnchorsPssKb` | {'int': 4309} |
| `uaGovernorPssKb` | {'int': 4309} |
| `unrecognizedNodeProcesses` | {'int': 4309} |
| `unrecognizedNodePssKb` | {'int': 4309} |
| `unrecognizedOtherPssKb` | {'int': 4309} |
| `webBotAuthPssKb` | {'int': 4309} |
| `websockifyPssKb` | {'int': 4309} |
| `windowRouterPssKb` | {'int': 4309} |
| `x11vncPssKb` | {'int': 4309} |
| `xfcePanelPssKb` | {'int': 4309} |
| `xfwm4PssKb` | {'int': 4309} |
| `xvfbPssKb` | {'int': 4309} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 921} |
| `kind` | {'str': 921} |
| `source` | {'str': 921} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4309 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
