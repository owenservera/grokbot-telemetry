# sandbox_telemetry_parse — 2027-01-02 00:03:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6913078 lines=9881
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4459 |
| `process_role_sample` | 4459 |
| `store_fuse_start` | 951 |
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
| `chromeBrowserPssKb` | {'int': 4459} |
| `chromeGpuPssKb` | {'int': 4459} |
| `chromeOtherPssKb` | {'int': 4459} |
| `chromeProcesses` | {'int': 4459} |
| `chromeProfiles` | {'int': 4459} |
| `chromeRendererMaxPssKb` | {'int': 4459} |
| `chromeRendererPssKb` | {'int': 4459} |
| `chromeRenderers` | {'int': 4459} |
| `chromeTabs` | {'int': 4459} |
| `chromeTabsProbedProfiles` | {'int': 4459} |
| `chromeUtilityPssKb` | {'int': 4459} |
| `desktopPssKb` | {'int': 4459} |
| `hostPssKb` | {'int': 4459} |
| `initMode` | {'str': 4459} |
| `kind` | {'str': 4459} |
| `memAvailableKb` | {'int': 4459} |
| `memTotalKb` | {'int': 4459} |
| `memoryTuning` | {'bool': 4459} |
| `otherPssKb` | {'int': 4459} |
| `processes` | {'int': 4459} |
| `pssFallbackProcesses` | {'int': 4459} |
| `pssShmemKb` | {'int': 4459} |
| `shmemKb` | {'int': 4459} |
| `systemdProcesses` | {'int': 4459} |
| `systemdPssKb` | {'int': 4459} |
| `tmpfsDevShmKb` | {'int': 4459} |
| `tmpfsOtherKb` | {'int': 4459} |
| `tmpfsRunKb` | {'int': 4459} |
| `tmpfsRunUserKb` | {'int': 4459} |
| `tmpfsTailnetKb` | {'int': 4459} |
| `tmpfsTotalUsedKb` | {'int': 4459} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4459} |
| `boundedLogPssKb` | {'int': 4459} |
| `boxNodeOtherPssKb` | {'int': 4459} |
| `boxSystemPssKb` | {'int': 4459} |
| `cookiePersistPssKb` | {'int': 4459} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4459} |
| `desktopOtherPssKb` | {'int': 4459} |
| `egressTunnelPssKb` | {'int': 4459} |
| `execDaemonPrimaryPssKb` | {'int': 4459} |
| `execDaemonWindowProcesses` | {'int': 4459} |
| `execDaemonWindowPssKb` | {'int': 4459} |
| `exitWatchPssKb` | {'int': 4459} |
| `kind` | {'str': 4459} |
| `memoryTuning` | {'bool': 4459} |
| `memoryWatchPssKb` | {'int': 4459} |
| `picomPssKb` | {'int': 4459} |
| `playwrightServerPssKb` | {'int': 4459} |
| `playwrightWorkerPssKb` | {'int': 4459} |
| `sandHostPssKb` | {'int': 4459} |
| `sessionSyncPssKb` | {'int': 4459} |
| `storeFusePssKb` | {'int': 4459} |
| `supervisorPssKb` | {'int': 4459} |
| `systemdJournaldPssKb` | {'int': 4459} |
| `systemdOtherPssKb` | {'int': 4459} |
| `trustAnchorsPssKb` | {'int': 4459} |
| `uaGovernorPssKb` | {'int': 4459} |
| `unrecognizedNodeProcesses` | {'int': 4459} |
| `unrecognizedNodePssKb` | {'int': 4459} |
| `unrecognizedOtherPssKb` | {'int': 4459} |
| `webBotAuthPssKb` | {'int': 4459} |
| `websockifyPssKb` | {'int': 4459} |
| `windowRouterPssKb` | {'int': 4459} |
| `x11vncPssKb` | {'int': 4459} |
| `xfcePanelPssKb` | {'int': 4459} |
| `xfwm4PssKb` | {'int': 4459} |
| `xvfbPssKb` | {'int': 4459} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 951} |
| `kind` | {'str': 951} |
| `source` | {'str': 951} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4459 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
