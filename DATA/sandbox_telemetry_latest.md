# sandbox_telemetry_parse — 2027-01-02 10:16:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7587177 lines=10840
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4894 |
| `process_role_sample` | 4894 |
| `store_fuse_start` | 1040 |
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
| `chromeBrowserPssKb` | {'int': 4894} |
| `chromeGpuPssKb` | {'int': 4894} |
| `chromeOtherPssKb` | {'int': 4894} |
| `chromeProcesses` | {'int': 4894} |
| `chromeProfiles` | {'int': 4894} |
| `chromeRendererMaxPssKb` | {'int': 4894} |
| `chromeRendererPssKb` | {'int': 4894} |
| `chromeRenderers` | {'int': 4894} |
| `chromeTabs` | {'int': 4894} |
| `chromeTabsProbedProfiles` | {'int': 4894} |
| `chromeUtilityPssKb` | {'int': 4894} |
| `desktopPssKb` | {'int': 4894} |
| `hostPssKb` | {'int': 4894} |
| `initMode` | {'str': 4894} |
| `kind` | {'str': 4894} |
| `memAvailableKb` | {'int': 4894} |
| `memTotalKb` | {'int': 4894} |
| `memoryTuning` | {'bool': 4894} |
| `otherPssKb` | {'int': 4894} |
| `processes` | {'int': 4894} |
| `pssFallbackProcesses` | {'int': 4894} |
| `pssShmemKb` | {'int': 4894} |
| `shmemKb` | {'int': 4894} |
| `systemdProcesses` | {'int': 4894} |
| `systemdPssKb` | {'int': 4894} |
| `tmpfsDevShmKb` | {'int': 4894} |
| `tmpfsOtherKb` | {'int': 4894} |
| `tmpfsRunKb` | {'int': 4894} |
| `tmpfsRunUserKb` | {'int': 4894} |
| `tmpfsTailnetKb` | {'int': 4894} |
| `tmpfsTotalUsedKb` | {'int': 4894} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4894} |
| `boundedLogPssKb` | {'int': 4894} |
| `boxNodeOtherPssKb` | {'int': 4894} |
| `boxSystemPssKb` | {'int': 4894} |
| `cookiePersistPssKb` | {'int': 4894} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4894} |
| `desktopOtherPssKb` | {'int': 4894} |
| `egressTunnelPssKb` | {'int': 4894} |
| `execDaemonPrimaryPssKb` | {'int': 4894} |
| `execDaemonWindowProcesses` | {'int': 4894} |
| `execDaemonWindowPssKb` | {'int': 4894} |
| `exitWatchPssKb` | {'int': 4894} |
| `kind` | {'str': 4894} |
| `memoryTuning` | {'bool': 4894} |
| `memoryWatchPssKb` | {'int': 4894} |
| `picomPssKb` | {'int': 4894} |
| `playwrightServerPssKb` | {'int': 4894} |
| `playwrightWorkerPssKb` | {'int': 4894} |
| `sandHostPssKb` | {'int': 4894} |
| `sessionSyncPssKb` | {'int': 4894} |
| `storeFusePssKb` | {'int': 4894} |
| `supervisorPssKb` | {'int': 4894} |
| `systemdJournaldPssKb` | {'int': 4894} |
| `systemdOtherPssKb` | {'int': 4894} |
| `trustAnchorsPssKb` | {'int': 4894} |
| `uaGovernorPssKb` | {'int': 4894} |
| `unrecognizedNodeProcesses` | {'int': 4894} |
| `unrecognizedNodePssKb` | {'int': 4894} |
| `unrecognizedOtherPssKb` | {'int': 4894} |
| `webBotAuthPssKb` | {'int': 4894} |
| `websockifyPssKb` | {'int': 4894} |
| `windowRouterPssKb` | {'int': 4894} |
| `x11vncPssKb` | {'int': 4894} |
| `xfcePanelPssKb` | {'int': 4894} |
| `xfwm4PssKb` | {'int': 4894} |
| `xvfbPssKb` | {'int': 4894} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1040} |
| `kind` | {'str': 1040} |
| `source` | {'str': 1040} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4894 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
