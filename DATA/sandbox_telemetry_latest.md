# sandbox_telemetry_parse — 2027-01-01 04:33:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5671859 lines=8095
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3659 |
| `process_role_sample` | 3659 |
| `store_fuse_start` | 765 |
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
| `chromeBrowserPssKb` | {'int': 3659} |
| `chromeGpuPssKb` | {'int': 3659} |
| `chromeOtherPssKb` | {'int': 3659} |
| `chromeProcesses` | {'int': 3659} |
| `chromeProfiles` | {'int': 3659} |
| `chromeRendererMaxPssKb` | {'int': 3659} |
| `chromeRendererPssKb` | {'int': 3659} |
| `chromeRenderers` | {'int': 3659} |
| `chromeTabs` | {'int': 3659} |
| `chromeTabsProbedProfiles` | {'int': 3659} |
| `chromeUtilityPssKb` | {'int': 3659} |
| `desktopPssKb` | {'int': 3659} |
| `hostPssKb` | {'int': 3659} |
| `initMode` | {'str': 3659} |
| `kind` | {'str': 3659} |
| `memAvailableKb` | {'int': 3659} |
| `memTotalKb` | {'int': 3659} |
| `memoryTuning` | {'bool': 3659} |
| `otherPssKb` | {'int': 3659} |
| `processes` | {'int': 3659} |
| `pssFallbackProcesses` | {'int': 3659} |
| `pssShmemKb` | {'int': 3659} |
| `shmemKb` | {'int': 3659} |
| `systemdProcesses` | {'int': 3659} |
| `systemdPssKb` | {'int': 3659} |
| `tmpfsDevShmKb` | {'int': 3659} |
| `tmpfsOtherKb` | {'int': 3659} |
| `tmpfsRunKb` | {'int': 3659} |
| `tmpfsRunUserKb` | {'int': 3659} |
| `tmpfsTailnetKb` | {'int': 3659} |
| `tmpfsTotalUsedKb` | {'int': 3659} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3659} |
| `boundedLogPssKb` | {'int': 3659} |
| `boxNodeOtherPssKb` | {'int': 3659} |
| `boxSystemPssKb` | {'int': 3659} |
| `cookiePersistPssKb` | {'int': 3659} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3659} |
| `desktopOtherPssKb` | {'int': 3659} |
| `egressTunnelPssKb` | {'int': 3659} |
| `execDaemonPrimaryPssKb` | {'int': 3659} |
| `execDaemonWindowProcesses` | {'int': 3659} |
| `execDaemonWindowPssKb` | {'int': 3659} |
| `exitWatchPssKb` | {'int': 3659} |
| `kind` | {'str': 3659} |
| `memoryTuning` | {'bool': 3659} |
| `memoryWatchPssKb` | {'int': 3659} |
| `picomPssKb` | {'int': 3659} |
| `playwrightServerPssKb` | {'int': 3659} |
| `playwrightWorkerPssKb` | {'int': 3659} |
| `sandHostPssKb` | {'int': 3659} |
| `sessionSyncPssKb` | {'int': 3659} |
| `storeFusePssKb` | {'int': 3659} |
| `supervisorPssKb` | {'int': 3659} |
| `systemdJournaldPssKb` | {'int': 3659} |
| `systemdOtherPssKb` | {'int': 3659} |
| `trustAnchorsPssKb` | {'int': 3659} |
| `uaGovernorPssKb` | {'int': 3659} |
| `unrecognizedNodeProcesses` | {'int': 3659} |
| `unrecognizedNodePssKb` | {'int': 3659} |
| `unrecognizedOtherPssKb` | {'int': 3659} |
| `webBotAuthPssKb` | {'int': 3659} |
| `websockifyPssKb` | {'int': 3659} |
| `windowRouterPssKb` | {'int': 3659} |
| `x11vncPssKb` | {'int': 3659} |
| `xfcePanelPssKb` | {'int': 3659} |
| `xfwm4PssKb` | {'int': 3659} |
| `xvfbPssKb` | {'int': 3659} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 765} |
| `kind` | {'str': 765} |
| `source` | {'str': 765} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3659 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
