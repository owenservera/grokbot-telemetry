# sandbox_telemetry_parse — 2026-12-17 14:51:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4847234 lines=10527
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4726 |
| `process_role_sample` | 4726 |
| `store_fuse_start` | 1065 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4726} |
| `chromeGpuPssKb` | {'int': 4726} |
| `chromeOtherPssKb` | {'int': 4726} |
| `chromeProcesses` | {'int': 4726} |
| `chromeProfiles` | {'int': 4726} |
| `chromeRendererMaxPssKb` | {'int': 4726} |
| `chromeRendererPssKb` | {'int': 4726} |
| `chromeRenderers` | {'int': 4726} |
| `chromeTabs` | {'int': 4726} |
| `chromeTabsProbedProfiles` | {'int': 4726} |
| `chromeUtilityPssKb` | {'int': 4726} |
| `desktopPssKb` | {'int': 4726} |
| `hostPssKb` | {'int': 4726} |
| `kind` | {'str': 4726} |
| `memAvailableKb` | {'int': 4726} |
| `memTotalKb` | {'int': 4726} |
| `otherPssKb` | {'int': 4726} |
| `processes` | {'int': 4726} |
| `pssFallbackProcesses` | {'int': 4726} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4726} |
| `boundedLogPssKb` | {'int': 4726} |
| `boxNodeOtherPssKb` | {'int': 4726} |
| `cookiePersistPssKb` | {'int': 4726} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4726} |
| `execDaemonWindowProcesses` | {'int': 4726} |
| `execDaemonWindowPssKb` | {'int': 4726} |
| `kind` | {'str': 4726} |
| `playwrightServerPssKb` | {'int': 4726} |
| `playwrightWorkerPssKb` | {'int': 4726} |
| `sandHostPssKb` | {'int': 4726} |
| `sessionSyncPssKb` | {'int': 4726} |
| `supervisorPssKb` | {'int': 4726} |
| `uaGovernorPssKb` | {'int': 4726} |
| `unrecognizedNodeProcesses` | {'int': 4726} |
| `unrecognizedNodePssKb` | {'int': 4726} |
| `webBotAuthPssKb` | {'int': 4726} |
| `windowRouterPssKb` | {'int': 4726} |
| `xfcePanelPssKb` | {'int': 4726} |
| `xvfbPssKb` | {'int': 4726} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1065} |
| `kind` | {'str': 1065} |
| `source` | {'str': 1065} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4726 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
