# sandbox_telemetry_parse — 2027-01-02 00:34:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6945681 lines=9928
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4480 |
| `process_role_sample` | 4480 |
| `store_fuse_start` | 956 |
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
| `chromeBrowserPssKb` | {'int': 4480} |
| `chromeGpuPssKb` | {'int': 4480} |
| `chromeOtherPssKb` | {'int': 4480} |
| `chromeProcesses` | {'int': 4480} |
| `chromeProfiles` | {'int': 4480} |
| `chromeRendererMaxPssKb` | {'int': 4480} |
| `chromeRendererPssKb` | {'int': 4480} |
| `chromeRenderers` | {'int': 4480} |
| `chromeTabs` | {'int': 4480} |
| `chromeTabsProbedProfiles` | {'int': 4480} |
| `chromeUtilityPssKb` | {'int': 4480} |
| `desktopPssKb` | {'int': 4480} |
| `hostPssKb` | {'int': 4480} |
| `initMode` | {'str': 4480} |
| `kind` | {'str': 4480} |
| `memAvailableKb` | {'int': 4480} |
| `memTotalKb` | {'int': 4480} |
| `memoryTuning` | {'bool': 4480} |
| `otherPssKb` | {'int': 4480} |
| `processes` | {'int': 4480} |
| `pssFallbackProcesses` | {'int': 4480} |
| `pssShmemKb` | {'int': 4480} |
| `shmemKb` | {'int': 4480} |
| `systemdProcesses` | {'int': 4480} |
| `systemdPssKb` | {'int': 4480} |
| `tmpfsDevShmKb` | {'int': 4480} |
| `tmpfsOtherKb` | {'int': 4480} |
| `tmpfsRunKb` | {'int': 4480} |
| `tmpfsRunUserKb` | {'int': 4480} |
| `tmpfsTailnetKb` | {'int': 4480} |
| `tmpfsTotalUsedKb` | {'int': 4480} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4480} |
| `boundedLogPssKb` | {'int': 4480} |
| `boxNodeOtherPssKb` | {'int': 4480} |
| `boxSystemPssKb` | {'int': 4480} |
| `cookiePersistPssKb` | {'int': 4480} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4480} |
| `desktopOtherPssKb` | {'int': 4480} |
| `egressTunnelPssKb` | {'int': 4480} |
| `execDaemonPrimaryPssKb` | {'int': 4480} |
| `execDaemonWindowProcesses` | {'int': 4480} |
| `execDaemonWindowPssKb` | {'int': 4480} |
| `exitWatchPssKb` | {'int': 4480} |
| `kind` | {'str': 4480} |
| `memoryTuning` | {'bool': 4480} |
| `memoryWatchPssKb` | {'int': 4480} |
| `picomPssKb` | {'int': 4480} |
| `playwrightServerPssKb` | {'int': 4480} |
| `playwrightWorkerPssKb` | {'int': 4480} |
| `sandHostPssKb` | {'int': 4480} |
| `sessionSyncPssKb` | {'int': 4480} |
| `storeFusePssKb` | {'int': 4480} |
| `supervisorPssKb` | {'int': 4480} |
| `systemdJournaldPssKb` | {'int': 4480} |
| `systemdOtherPssKb` | {'int': 4480} |
| `trustAnchorsPssKb` | {'int': 4480} |
| `uaGovernorPssKb` | {'int': 4480} |
| `unrecognizedNodeProcesses` | {'int': 4480} |
| `unrecognizedNodePssKb` | {'int': 4480} |
| `unrecognizedOtherPssKb` | {'int': 4480} |
| `webBotAuthPssKb` | {'int': 4480} |
| `websockifyPssKb` | {'int': 4480} |
| `windowRouterPssKb` | {'int': 4480} |
| `x11vncPssKb` | {'int': 4480} |
| `xfcePanelPssKb` | {'int': 4480} |
| `xfwm4PssKb` | {'int': 4480} |
| `xvfbPssKb` | {'int': 4480} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 956} |
| `kind` | {'str': 956} |
| `source` | {'str': 956} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4480 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
