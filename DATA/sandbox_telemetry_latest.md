# sandbox_telemetry_parse — 2027-01-01 16:13:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6425780 lines=9179
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4145 |
| `process_role_sample` | 4145 |
| `store_fuse_start` | 877 |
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
| `chromeBrowserPssKb` | {'int': 4145} |
| `chromeGpuPssKb` | {'int': 4145} |
| `chromeOtherPssKb` | {'int': 4145} |
| `chromeProcesses` | {'int': 4145} |
| `chromeProfiles` | {'int': 4145} |
| `chromeRendererMaxPssKb` | {'int': 4145} |
| `chromeRendererPssKb` | {'int': 4145} |
| `chromeRenderers` | {'int': 4145} |
| `chromeTabs` | {'int': 4145} |
| `chromeTabsProbedProfiles` | {'int': 4145} |
| `chromeUtilityPssKb` | {'int': 4145} |
| `desktopPssKb` | {'int': 4145} |
| `hostPssKb` | {'int': 4145} |
| `initMode` | {'str': 4145} |
| `kind` | {'str': 4145} |
| `memAvailableKb` | {'int': 4145} |
| `memTotalKb` | {'int': 4145} |
| `memoryTuning` | {'bool': 4145} |
| `otherPssKb` | {'int': 4145} |
| `processes` | {'int': 4145} |
| `pssFallbackProcesses` | {'int': 4145} |
| `pssShmemKb` | {'int': 4145} |
| `shmemKb` | {'int': 4145} |
| `systemdProcesses` | {'int': 4145} |
| `systemdPssKb` | {'int': 4145} |
| `tmpfsDevShmKb` | {'int': 4145} |
| `tmpfsOtherKb` | {'int': 4145} |
| `tmpfsRunKb` | {'int': 4145} |
| `tmpfsRunUserKb` | {'int': 4145} |
| `tmpfsTailnetKb` | {'int': 4145} |
| `tmpfsTotalUsedKb` | {'int': 4145} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4145} |
| `boundedLogPssKb` | {'int': 4145} |
| `boxNodeOtherPssKb` | {'int': 4145} |
| `boxSystemPssKb` | {'int': 4145} |
| `cookiePersistPssKb` | {'int': 4145} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4145} |
| `desktopOtherPssKb` | {'int': 4145} |
| `egressTunnelPssKb` | {'int': 4145} |
| `execDaemonPrimaryPssKb` | {'int': 4145} |
| `execDaemonWindowProcesses` | {'int': 4145} |
| `execDaemonWindowPssKb` | {'int': 4145} |
| `exitWatchPssKb` | {'int': 4145} |
| `kind` | {'str': 4145} |
| `memoryTuning` | {'bool': 4145} |
| `memoryWatchPssKb` | {'int': 4145} |
| `picomPssKb` | {'int': 4145} |
| `playwrightServerPssKb` | {'int': 4145} |
| `playwrightWorkerPssKb` | {'int': 4145} |
| `sandHostPssKb` | {'int': 4145} |
| `sessionSyncPssKb` | {'int': 4145} |
| `storeFusePssKb` | {'int': 4145} |
| `supervisorPssKb` | {'int': 4145} |
| `systemdJournaldPssKb` | {'int': 4145} |
| `systemdOtherPssKb` | {'int': 4145} |
| `trustAnchorsPssKb` | {'int': 4145} |
| `uaGovernorPssKb` | {'int': 4145} |
| `unrecognizedNodeProcesses` | {'int': 4145} |
| `unrecognizedNodePssKb` | {'int': 4145} |
| `unrecognizedOtherPssKb` | {'int': 4145} |
| `webBotAuthPssKb` | {'int': 4145} |
| `websockifyPssKb` | {'int': 4145} |
| `windowRouterPssKb` | {'int': 4145} |
| `x11vncPssKb` | {'int': 4145} |
| `xfcePanelPssKb` | {'int': 4145} |
| `xfwm4PssKb` | {'int': 4145} |
| `xvfbPssKb` | {'int': 4145} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 877} |
| `kind` | {'str': 877} |
| `source` | {'str': 877} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4145 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
