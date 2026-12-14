# sandbox_telemetry_parse — 2026-12-14 23:14:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2016028 lines=4439
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1968 |
| `process_role_sample` | 1968 |
| `store_fuse_start` | 495 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1968} |
| `chromeGpuPssKb` | {'int': 1968} |
| `chromeOtherPssKb` | {'int': 1968} |
| `chromeProcesses` | {'int': 1968} |
| `chromeProfiles` | {'int': 1968} |
| `chromeRendererMaxPssKb` | {'int': 1968} |
| `chromeRendererPssKb` | {'int': 1968} |
| `chromeRenderers` | {'int': 1968} |
| `chromeTabs` | {'int': 1968} |
| `chromeTabsProbedProfiles` | {'int': 1968} |
| `chromeUtilityPssKb` | {'int': 1968} |
| `desktopPssKb` | {'int': 1968} |
| `hostPssKb` | {'int': 1968} |
| `kind` | {'str': 1968} |
| `memAvailableKb` | {'int': 1968} |
| `memTotalKb` | {'int': 1968} |
| `otherPssKb` | {'int': 1968} |
| `processes` | {'int': 1968} |
| `pssFallbackProcesses` | {'int': 1968} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1968} |
| `boundedLogPssKb` | {'int': 1968} |
| `boxNodeOtherPssKb` | {'int': 1968} |
| `cookiePersistPssKb` | {'int': 1968} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1968} |
| `execDaemonWindowProcesses` | {'int': 1968} |
| `execDaemonWindowPssKb` | {'int': 1968} |
| `kind` | {'str': 1968} |
| `playwrightServerPssKb` | {'int': 1968} |
| `playwrightWorkerPssKb` | {'int': 1968} |
| `sandHostPssKb` | {'int': 1968} |
| `sessionSyncPssKb` | {'int': 1968} |
| `supervisorPssKb` | {'int': 1968} |
| `uaGovernorPssKb` | {'int': 1968} |
| `unrecognizedNodeProcesses` | {'int': 1968} |
| `unrecognizedNodePssKb` | {'int': 1968} |
| `webBotAuthPssKb` | {'int': 1968} |
| `windowRouterPssKb` | {'int': 1968} |
| `xfcePanelPssKb` | {'int': 1968} |
| `xvfbPssKb` | {'int': 1968} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 495} |
| `kind` | {'str': 495} |
| `source` | {'str': 495} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1968 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
