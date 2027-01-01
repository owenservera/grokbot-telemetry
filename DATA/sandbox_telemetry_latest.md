# sandbox_telemetry_parse — 2027-01-01 18:29:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6568910 lines=9389
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4237 |
| `process_role_sample` | 4237 |
| `store_fuse_start` | 903 |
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
| `chromeBrowserPssKb` | {'int': 4237} |
| `chromeGpuPssKb` | {'int': 4237} |
| `chromeOtherPssKb` | {'int': 4237} |
| `chromeProcesses` | {'int': 4237} |
| `chromeProfiles` | {'int': 4237} |
| `chromeRendererMaxPssKb` | {'int': 4237} |
| `chromeRendererPssKb` | {'int': 4237} |
| `chromeRenderers` | {'int': 4237} |
| `chromeTabs` | {'int': 4237} |
| `chromeTabsProbedProfiles` | {'int': 4237} |
| `chromeUtilityPssKb` | {'int': 4237} |
| `desktopPssKb` | {'int': 4237} |
| `hostPssKb` | {'int': 4237} |
| `initMode` | {'str': 4237} |
| `kind` | {'str': 4237} |
| `memAvailableKb` | {'int': 4237} |
| `memTotalKb` | {'int': 4237} |
| `memoryTuning` | {'bool': 4237} |
| `otherPssKb` | {'int': 4237} |
| `processes` | {'int': 4237} |
| `pssFallbackProcesses` | {'int': 4237} |
| `pssShmemKb` | {'int': 4237} |
| `shmemKb` | {'int': 4237} |
| `systemdProcesses` | {'int': 4237} |
| `systemdPssKb` | {'int': 4237} |
| `tmpfsDevShmKb` | {'int': 4237} |
| `tmpfsOtherKb` | {'int': 4237} |
| `tmpfsRunKb` | {'int': 4237} |
| `tmpfsRunUserKb` | {'int': 4237} |
| `tmpfsTailnetKb` | {'int': 4237} |
| `tmpfsTotalUsedKb` | {'int': 4237} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4237} |
| `boundedLogPssKb` | {'int': 4237} |
| `boxNodeOtherPssKb` | {'int': 4237} |
| `boxSystemPssKb` | {'int': 4237} |
| `cookiePersistPssKb` | {'int': 4237} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4237} |
| `desktopOtherPssKb` | {'int': 4237} |
| `egressTunnelPssKb` | {'int': 4237} |
| `execDaemonPrimaryPssKb` | {'int': 4237} |
| `execDaemonWindowProcesses` | {'int': 4237} |
| `execDaemonWindowPssKb` | {'int': 4237} |
| `exitWatchPssKb` | {'int': 4237} |
| `kind` | {'str': 4237} |
| `memoryTuning` | {'bool': 4237} |
| `memoryWatchPssKb` | {'int': 4237} |
| `picomPssKb` | {'int': 4237} |
| `playwrightServerPssKb` | {'int': 4237} |
| `playwrightWorkerPssKb` | {'int': 4237} |
| `sandHostPssKb` | {'int': 4237} |
| `sessionSyncPssKb` | {'int': 4237} |
| `storeFusePssKb` | {'int': 4237} |
| `supervisorPssKb` | {'int': 4237} |
| `systemdJournaldPssKb` | {'int': 4237} |
| `systemdOtherPssKb` | {'int': 4237} |
| `trustAnchorsPssKb` | {'int': 4237} |
| `uaGovernorPssKb` | {'int': 4237} |
| `unrecognizedNodeProcesses` | {'int': 4237} |
| `unrecognizedNodePssKb` | {'int': 4237} |
| `unrecognizedOtherPssKb` | {'int': 4237} |
| `webBotAuthPssKb` | {'int': 4237} |
| `websockifyPssKb` | {'int': 4237} |
| `windowRouterPssKb` | {'int': 4237} |
| `x11vncPssKb` | {'int': 4237} |
| `xfcePanelPssKb` | {'int': 4237} |
| `xfwm4PssKb` | {'int': 4237} |
| `xvfbPssKb` | {'int': 4237} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 903} |
| `kind` | {'str': 903} |
| `source` | {'str': 903} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4237 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
