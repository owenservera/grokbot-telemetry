# sandbox_telemetry_parse — 2026-12-29 14:39:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1621469 lines=2315
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1046 |
| `process_role_sample` | 1046 |
| `store_fuse_start` | 215 |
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
| `chromeBrowserPssKb` | {'int': 1046} |
| `chromeGpuPssKb` | {'int': 1046} |
| `chromeOtherPssKb` | {'int': 1046} |
| `chromeProcesses` | {'int': 1046} |
| `chromeProfiles` | {'int': 1046} |
| `chromeRendererMaxPssKb` | {'int': 1046} |
| `chromeRendererPssKb` | {'int': 1046} |
| `chromeRenderers` | {'int': 1046} |
| `chromeTabs` | {'int': 1046} |
| `chromeTabsProbedProfiles` | {'int': 1046} |
| `chromeUtilityPssKb` | {'int': 1046} |
| `desktopPssKb` | {'int': 1046} |
| `hostPssKb` | {'int': 1046} |
| `initMode` | {'str': 1046} |
| `kind` | {'str': 1046} |
| `memAvailableKb` | {'int': 1046} |
| `memTotalKb` | {'int': 1046} |
| `memoryTuning` | {'bool': 1046} |
| `otherPssKb` | {'int': 1046} |
| `processes` | {'int': 1046} |
| `pssFallbackProcesses` | {'int': 1046} |
| `pssShmemKb` | {'int': 1046} |
| `shmemKb` | {'int': 1046} |
| `systemdProcesses` | {'int': 1046} |
| `systemdPssKb` | {'int': 1046} |
| `tmpfsDevShmKb` | {'int': 1046} |
| `tmpfsOtherKb` | {'int': 1046} |
| `tmpfsRunKb` | {'int': 1046} |
| `tmpfsRunUserKb` | {'int': 1046} |
| `tmpfsTailnetKb` | {'int': 1046} |
| `tmpfsTotalUsedKb` | {'int': 1046} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1046} |
| `boundedLogPssKb` | {'int': 1046} |
| `boxNodeOtherPssKb` | {'int': 1046} |
| `boxSystemPssKb` | {'int': 1046} |
| `cookiePersistPssKb` | {'int': 1046} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1046} |
| `desktopOtherPssKb` | {'int': 1046} |
| `egressTunnelPssKb` | {'int': 1046} |
| `execDaemonPrimaryPssKb` | {'int': 1046} |
| `execDaemonWindowProcesses` | {'int': 1046} |
| `execDaemonWindowPssKb` | {'int': 1046} |
| `exitWatchPssKb` | {'int': 1046} |
| `kind` | {'str': 1046} |
| `memoryTuning` | {'bool': 1046} |
| `memoryWatchPssKb` | {'int': 1046} |
| `picomPssKb` | {'int': 1046} |
| `playwrightServerPssKb` | {'int': 1046} |
| `playwrightWorkerPssKb` | {'int': 1046} |
| `sandHostPssKb` | {'int': 1046} |
| `sessionSyncPssKb` | {'int': 1046} |
| `storeFusePssKb` | {'int': 1046} |
| `supervisorPssKb` | {'int': 1046} |
| `systemdJournaldPssKb` | {'int': 1046} |
| `systemdOtherPssKb` | {'int': 1046} |
| `trustAnchorsPssKb` | {'int': 1046} |
| `uaGovernorPssKb` | {'int': 1046} |
| `unrecognizedNodeProcesses` | {'int': 1046} |
| `unrecognizedNodePssKb` | {'int': 1046} |
| `unrecognizedOtherPssKb` | {'int': 1046} |
| `webBotAuthPssKb` | {'int': 1046} |
| `websockifyPssKb` | {'int': 1046} |
| `windowRouterPssKb` | {'int': 1046} |
| `x11vncPssKb` | {'int': 1046} |
| `xfcePanelPssKb` | {'int': 1046} |
| `xfwm4PssKb` | {'int': 1046} |
| `xvfbPssKb` | {'int': 1046} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 215} |
| `kind` | {'str': 215} |
| `source` | {'str': 215} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1046 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
