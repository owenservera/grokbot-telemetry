# sandbox_telemetry_parse — 2027-01-01 22:09:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6798216 lines=9715
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4385 |
| `process_role_sample` | 4385 |
| `store_fuse_start` | 933 |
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
| `chromeBrowserPssKb` | {'int': 4385} |
| `chromeGpuPssKb` | {'int': 4385} |
| `chromeOtherPssKb` | {'int': 4385} |
| `chromeProcesses` | {'int': 4385} |
| `chromeProfiles` | {'int': 4385} |
| `chromeRendererMaxPssKb` | {'int': 4385} |
| `chromeRendererPssKb` | {'int': 4385} |
| `chromeRenderers` | {'int': 4385} |
| `chromeTabs` | {'int': 4385} |
| `chromeTabsProbedProfiles` | {'int': 4385} |
| `chromeUtilityPssKb` | {'int': 4385} |
| `desktopPssKb` | {'int': 4385} |
| `hostPssKb` | {'int': 4385} |
| `initMode` | {'str': 4385} |
| `kind` | {'str': 4385} |
| `memAvailableKb` | {'int': 4385} |
| `memTotalKb` | {'int': 4385} |
| `memoryTuning` | {'bool': 4385} |
| `otherPssKb` | {'int': 4385} |
| `processes` | {'int': 4385} |
| `pssFallbackProcesses` | {'int': 4385} |
| `pssShmemKb` | {'int': 4385} |
| `shmemKb` | {'int': 4385} |
| `systemdProcesses` | {'int': 4385} |
| `systemdPssKb` | {'int': 4385} |
| `tmpfsDevShmKb` | {'int': 4385} |
| `tmpfsOtherKb` | {'int': 4385} |
| `tmpfsRunKb` | {'int': 4385} |
| `tmpfsRunUserKb` | {'int': 4385} |
| `tmpfsTailnetKb` | {'int': 4385} |
| `tmpfsTotalUsedKb` | {'int': 4385} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4385} |
| `boundedLogPssKb` | {'int': 4385} |
| `boxNodeOtherPssKb` | {'int': 4385} |
| `boxSystemPssKb` | {'int': 4385} |
| `cookiePersistPssKb` | {'int': 4385} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4385} |
| `desktopOtherPssKb` | {'int': 4385} |
| `egressTunnelPssKb` | {'int': 4385} |
| `execDaemonPrimaryPssKb` | {'int': 4385} |
| `execDaemonWindowProcesses` | {'int': 4385} |
| `execDaemonWindowPssKb` | {'int': 4385} |
| `exitWatchPssKb` | {'int': 4385} |
| `kind` | {'str': 4385} |
| `memoryTuning` | {'bool': 4385} |
| `memoryWatchPssKb` | {'int': 4385} |
| `picomPssKb` | {'int': 4385} |
| `playwrightServerPssKb` | {'int': 4385} |
| `playwrightWorkerPssKb` | {'int': 4385} |
| `sandHostPssKb` | {'int': 4385} |
| `sessionSyncPssKb` | {'int': 4385} |
| `storeFusePssKb` | {'int': 4385} |
| `supervisorPssKb` | {'int': 4385} |
| `systemdJournaldPssKb` | {'int': 4385} |
| `systemdOtherPssKb` | {'int': 4385} |
| `trustAnchorsPssKb` | {'int': 4385} |
| `uaGovernorPssKb` | {'int': 4385} |
| `unrecognizedNodeProcesses` | {'int': 4385} |
| `unrecognizedNodePssKb` | {'int': 4385} |
| `unrecognizedOtherPssKb` | {'int': 4385} |
| `webBotAuthPssKb` | {'int': 4385} |
| `websockifyPssKb` | {'int': 4385} |
| `windowRouterPssKb` | {'int': 4385} |
| `x11vncPssKb` | {'int': 4385} |
| `xfcePanelPssKb` | {'int': 4385} |
| `xfwm4PssKb` | {'int': 4385} |
| `xvfbPssKb` | {'int': 4385} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 933} |
| `kind` | {'str': 933} |
| `source` | {'str': 933} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4385 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
