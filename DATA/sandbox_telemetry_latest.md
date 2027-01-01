# sandbox_telemetry_parse — 2027-01-01 17:06:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6483123 lines=9260
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4182 |
| `process_role_sample` | 4182 |
| `store_fuse_start` | 884 |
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
| `chromeBrowserPssKb` | {'int': 4182} |
| `chromeGpuPssKb` | {'int': 4182} |
| `chromeOtherPssKb` | {'int': 4182} |
| `chromeProcesses` | {'int': 4182} |
| `chromeProfiles` | {'int': 4182} |
| `chromeRendererMaxPssKb` | {'int': 4182} |
| `chromeRendererPssKb` | {'int': 4182} |
| `chromeRenderers` | {'int': 4182} |
| `chromeTabs` | {'int': 4182} |
| `chromeTabsProbedProfiles` | {'int': 4182} |
| `chromeUtilityPssKb` | {'int': 4182} |
| `desktopPssKb` | {'int': 4182} |
| `hostPssKb` | {'int': 4182} |
| `initMode` | {'str': 4182} |
| `kind` | {'str': 4182} |
| `memAvailableKb` | {'int': 4182} |
| `memTotalKb` | {'int': 4182} |
| `memoryTuning` | {'bool': 4182} |
| `otherPssKb` | {'int': 4182} |
| `processes` | {'int': 4182} |
| `pssFallbackProcesses` | {'int': 4182} |
| `pssShmemKb` | {'int': 4182} |
| `shmemKb` | {'int': 4182} |
| `systemdProcesses` | {'int': 4182} |
| `systemdPssKb` | {'int': 4182} |
| `tmpfsDevShmKb` | {'int': 4182} |
| `tmpfsOtherKb` | {'int': 4182} |
| `tmpfsRunKb` | {'int': 4182} |
| `tmpfsRunUserKb` | {'int': 4182} |
| `tmpfsTailnetKb` | {'int': 4182} |
| `tmpfsTotalUsedKb` | {'int': 4182} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4182} |
| `boundedLogPssKb` | {'int': 4182} |
| `boxNodeOtherPssKb` | {'int': 4182} |
| `boxSystemPssKb` | {'int': 4182} |
| `cookiePersistPssKb` | {'int': 4182} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4182} |
| `desktopOtherPssKb` | {'int': 4182} |
| `egressTunnelPssKb` | {'int': 4182} |
| `execDaemonPrimaryPssKb` | {'int': 4182} |
| `execDaemonWindowProcesses` | {'int': 4182} |
| `execDaemonWindowPssKb` | {'int': 4182} |
| `exitWatchPssKb` | {'int': 4182} |
| `kind` | {'str': 4182} |
| `memoryTuning` | {'bool': 4182} |
| `memoryWatchPssKb` | {'int': 4182} |
| `picomPssKb` | {'int': 4182} |
| `playwrightServerPssKb` | {'int': 4182} |
| `playwrightWorkerPssKb` | {'int': 4182} |
| `sandHostPssKb` | {'int': 4182} |
| `sessionSyncPssKb` | {'int': 4182} |
| `storeFusePssKb` | {'int': 4182} |
| `supervisorPssKb` | {'int': 4182} |
| `systemdJournaldPssKb` | {'int': 4182} |
| `systemdOtherPssKb` | {'int': 4182} |
| `trustAnchorsPssKb` | {'int': 4182} |
| `uaGovernorPssKb` | {'int': 4182} |
| `unrecognizedNodeProcesses` | {'int': 4182} |
| `unrecognizedNodePssKb` | {'int': 4182} |
| `unrecognizedOtherPssKb` | {'int': 4182} |
| `webBotAuthPssKb` | {'int': 4182} |
| `websockifyPssKb` | {'int': 4182} |
| `windowRouterPssKb` | {'int': 4182} |
| `x11vncPssKb` | {'int': 4182} |
| `xfcePanelPssKb` | {'int': 4182} |
| `xfwm4PssKb` | {'int': 4182} |
| `xvfbPssKb` | {'int': 4182} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 884} |
| `kind` | {'str': 884} |
| `source` | {'str': 884} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4182 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
