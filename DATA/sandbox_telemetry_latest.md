# sandbox_telemetry_parse — 2027-01-02 02:09:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7063022 lines=10090
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4556 |
| `process_role_sample` | 4556 |
| `store_fuse_start` | 966 |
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
| `chromeBrowserPssKb` | {'int': 4556} |
| `chromeGpuPssKb` | {'int': 4556} |
| `chromeOtherPssKb` | {'int': 4556} |
| `chromeProcesses` | {'int': 4556} |
| `chromeProfiles` | {'int': 4556} |
| `chromeRendererMaxPssKb` | {'int': 4556} |
| `chromeRendererPssKb` | {'int': 4556} |
| `chromeRenderers` | {'int': 4556} |
| `chromeTabs` | {'int': 4556} |
| `chromeTabsProbedProfiles` | {'int': 4556} |
| `chromeUtilityPssKb` | {'int': 4556} |
| `desktopPssKb` | {'int': 4556} |
| `hostPssKb` | {'int': 4556} |
| `initMode` | {'str': 4556} |
| `kind` | {'str': 4556} |
| `memAvailableKb` | {'int': 4556} |
| `memTotalKb` | {'int': 4556} |
| `memoryTuning` | {'bool': 4556} |
| `otherPssKb` | {'int': 4556} |
| `processes` | {'int': 4556} |
| `pssFallbackProcesses` | {'int': 4556} |
| `pssShmemKb` | {'int': 4556} |
| `shmemKb` | {'int': 4556} |
| `systemdProcesses` | {'int': 4556} |
| `systemdPssKb` | {'int': 4556} |
| `tmpfsDevShmKb` | {'int': 4556} |
| `tmpfsOtherKb` | {'int': 4556} |
| `tmpfsRunKb` | {'int': 4556} |
| `tmpfsRunUserKb` | {'int': 4556} |
| `tmpfsTailnetKb` | {'int': 4556} |
| `tmpfsTotalUsedKb` | {'int': 4556} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4556} |
| `boundedLogPssKb` | {'int': 4556} |
| `boxNodeOtherPssKb` | {'int': 4556} |
| `boxSystemPssKb` | {'int': 4556} |
| `cookiePersistPssKb` | {'int': 4556} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4556} |
| `desktopOtherPssKb` | {'int': 4556} |
| `egressTunnelPssKb` | {'int': 4556} |
| `execDaemonPrimaryPssKb` | {'int': 4556} |
| `execDaemonWindowProcesses` | {'int': 4556} |
| `execDaemonWindowPssKb` | {'int': 4556} |
| `exitWatchPssKb` | {'int': 4556} |
| `kind` | {'str': 4556} |
| `memoryTuning` | {'bool': 4556} |
| `memoryWatchPssKb` | {'int': 4556} |
| `picomPssKb` | {'int': 4556} |
| `playwrightServerPssKb` | {'int': 4556} |
| `playwrightWorkerPssKb` | {'int': 4556} |
| `sandHostPssKb` | {'int': 4556} |
| `sessionSyncPssKb` | {'int': 4556} |
| `storeFusePssKb` | {'int': 4556} |
| `supervisorPssKb` | {'int': 4556} |
| `systemdJournaldPssKb` | {'int': 4556} |
| `systemdOtherPssKb` | {'int': 4556} |
| `trustAnchorsPssKb` | {'int': 4556} |
| `uaGovernorPssKb` | {'int': 4556} |
| `unrecognizedNodeProcesses` | {'int': 4556} |
| `unrecognizedNodePssKb` | {'int': 4556} |
| `unrecognizedOtherPssKb` | {'int': 4556} |
| `webBotAuthPssKb` | {'int': 4556} |
| `websockifyPssKb` | {'int': 4556} |
| `windowRouterPssKb` | {'int': 4556} |
| `x11vncPssKb` | {'int': 4556} |
| `xfcePanelPssKb` | {'int': 4556} |
| `xfwm4PssKb` | {'int': 4556} |
| `xvfbPssKb` | {'int': 4556} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 966} |
| `kind` | {'str': 966} |
| `source` | {'str': 966} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4556 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
