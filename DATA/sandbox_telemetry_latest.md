# sandbox_telemetry_parse — 2026-12-30 13:33:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3169349 lines=4497
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2046 |
| `process_role_sample` | 2046 |
| `store_fuse_start` | 397 |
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
| `chromeBrowserPssKb` | {'int': 2046} |
| `chromeGpuPssKb` | {'int': 2046} |
| `chromeOtherPssKb` | {'int': 2046} |
| `chromeProcesses` | {'int': 2046} |
| `chromeProfiles` | {'int': 2046} |
| `chromeRendererMaxPssKb` | {'int': 2046} |
| `chromeRendererPssKb` | {'int': 2046} |
| `chromeRenderers` | {'int': 2046} |
| `chromeTabs` | {'int': 2046} |
| `chromeTabsProbedProfiles` | {'int': 2046} |
| `chromeUtilityPssKb` | {'int': 2046} |
| `desktopPssKb` | {'int': 2046} |
| `hostPssKb` | {'int': 2046} |
| `initMode` | {'str': 2046} |
| `kind` | {'str': 2046} |
| `memAvailableKb` | {'int': 2046} |
| `memTotalKb` | {'int': 2046} |
| `memoryTuning` | {'bool': 2046} |
| `otherPssKb` | {'int': 2046} |
| `processes` | {'int': 2046} |
| `pssFallbackProcesses` | {'int': 2046} |
| `pssShmemKb` | {'int': 2046} |
| `shmemKb` | {'int': 2046} |
| `systemdProcesses` | {'int': 2046} |
| `systemdPssKb` | {'int': 2046} |
| `tmpfsDevShmKb` | {'int': 2046} |
| `tmpfsOtherKb` | {'int': 2046} |
| `tmpfsRunKb` | {'int': 2046} |
| `tmpfsRunUserKb` | {'int': 2046} |
| `tmpfsTailnetKb` | {'int': 2046} |
| `tmpfsTotalUsedKb` | {'int': 2046} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2046} |
| `boundedLogPssKb` | {'int': 2046} |
| `boxNodeOtherPssKb` | {'int': 2046} |
| `boxSystemPssKb` | {'int': 2046} |
| `cookiePersistPssKb` | {'int': 2046} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2046} |
| `desktopOtherPssKb` | {'int': 2046} |
| `egressTunnelPssKb` | {'int': 2046} |
| `execDaemonPrimaryPssKb` | {'int': 2046} |
| `execDaemonWindowProcesses` | {'int': 2046} |
| `execDaemonWindowPssKb` | {'int': 2046} |
| `exitWatchPssKb` | {'int': 2046} |
| `kind` | {'str': 2046} |
| `memoryTuning` | {'bool': 2046} |
| `memoryWatchPssKb` | {'int': 2046} |
| `picomPssKb` | {'int': 2046} |
| `playwrightServerPssKb` | {'int': 2046} |
| `playwrightWorkerPssKb` | {'int': 2046} |
| `sandHostPssKb` | {'int': 2046} |
| `sessionSyncPssKb` | {'int': 2046} |
| `storeFusePssKb` | {'int': 2046} |
| `supervisorPssKb` | {'int': 2046} |
| `systemdJournaldPssKb` | {'int': 2046} |
| `systemdOtherPssKb` | {'int': 2046} |
| `trustAnchorsPssKb` | {'int': 2046} |
| `uaGovernorPssKb` | {'int': 2046} |
| `unrecognizedNodeProcesses` | {'int': 2046} |
| `unrecognizedNodePssKb` | {'int': 2046} |
| `unrecognizedOtherPssKb` | {'int': 2046} |
| `webBotAuthPssKb` | {'int': 2046} |
| `websockifyPssKb` | {'int': 2046} |
| `windowRouterPssKb` | {'int': 2046} |
| `x11vncPssKb` | {'int': 2046} |
| `xfcePanelPssKb` | {'int': 2046} |
| `xfwm4PssKb` | {'int': 2046} |
| `xvfbPssKb` | {'int': 2046} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 397} |
| `kind` | {'str': 397} |
| `source` | {'str': 397} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2046 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
