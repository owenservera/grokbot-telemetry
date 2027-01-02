# sandbox_telemetry_parse — 2027-01-02 05:40:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7287927 lines=10412
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4701 |
| `process_role_sample` | 4701 |
| `store_fuse_start` | 998 |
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
| `chromeBrowserPssKb` | {'int': 4701} |
| `chromeGpuPssKb` | {'int': 4701} |
| `chromeOtherPssKb` | {'int': 4701} |
| `chromeProcesses` | {'int': 4701} |
| `chromeProfiles` | {'int': 4701} |
| `chromeRendererMaxPssKb` | {'int': 4701} |
| `chromeRendererPssKb` | {'int': 4701} |
| `chromeRenderers` | {'int': 4701} |
| `chromeTabs` | {'int': 4701} |
| `chromeTabsProbedProfiles` | {'int': 4701} |
| `chromeUtilityPssKb` | {'int': 4701} |
| `desktopPssKb` | {'int': 4701} |
| `hostPssKb` | {'int': 4701} |
| `initMode` | {'str': 4701} |
| `kind` | {'str': 4701} |
| `memAvailableKb` | {'int': 4701} |
| `memTotalKb` | {'int': 4701} |
| `memoryTuning` | {'bool': 4701} |
| `otherPssKb` | {'int': 4701} |
| `processes` | {'int': 4701} |
| `pssFallbackProcesses` | {'int': 4701} |
| `pssShmemKb` | {'int': 4701} |
| `shmemKb` | {'int': 4701} |
| `systemdProcesses` | {'int': 4701} |
| `systemdPssKb` | {'int': 4701} |
| `tmpfsDevShmKb` | {'int': 4701} |
| `tmpfsOtherKb` | {'int': 4701} |
| `tmpfsRunKb` | {'int': 4701} |
| `tmpfsRunUserKb` | {'int': 4701} |
| `tmpfsTailnetKb` | {'int': 4701} |
| `tmpfsTotalUsedKb` | {'int': 4701} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4701} |
| `boundedLogPssKb` | {'int': 4701} |
| `boxNodeOtherPssKb` | {'int': 4701} |
| `boxSystemPssKb` | {'int': 4701} |
| `cookiePersistPssKb` | {'int': 4701} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4701} |
| `desktopOtherPssKb` | {'int': 4701} |
| `egressTunnelPssKb` | {'int': 4701} |
| `execDaemonPrimaryPssKb` | {'int': 4701} |
| `execDaemonWindowProcesses` | {'int': 4701} |
| `execDaemonWindowPssKb` | {'int': 4701} |
| `exitWatchPssKb` | {'int': 4701} |
| `kind` | {'str': 4701} |
| `memoryTuning` | {'bool': 4701} |
| `memoryWatchPssKb` | {'int': 4701} |
| `picomPssKb` | {'int': 4701} |
| `playwrightServerPssKb` | {'int': 4701} |
| `playwrightWorkerPssKb` | {'int': 4701} |
| `sandHostPssKb` | {'int': 4701} |
| `sessionSyncPssKb` | {'int': 4701} |
| `storeFusePssKb` | {'int': 4701} |
| `supervisorPssKb` | {'int': 4701} |
| `systemdJournaldPssKb` | {'int': 4701} |
| `systemdOtherPssKb` | {'int': 4701} |
| `trustAnchorsPssKb` | {'int': 4701} |
| `uaGovernorPssKb` | {'int': 4701} |
| `unrecognizedNodeProcesses` | {'int': 4701} |
| `unrecognizedNodePssKb` | {'int': 4701} |
| `unrecognizedOtherPssKb` | {'int': 4701} |
| `webBotAuthPssKb` | {'int': 4701} |
| `websockifyPssKb` | {'int': 4701} |
| `windowRouterPssKb` | {'int': 4701} |
| `x11vncPssKb` | {'int': 4701} |
| `xfcePanelPssKb` | {'int': 4701} |
| `xfwm4PssKb` | {'int': 4701} |
| `xvfbPssKb` | {'int': 4701} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 998} |
| `kind` | {'str': 998} |
| `source` | {'str': 998} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4701 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
