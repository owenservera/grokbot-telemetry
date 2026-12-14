# sandbox_telemetry_parse — 2026-12-14 23:12:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2015018 lines=4437
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1967 |
| `process_role_sample` | 1967 |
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
| `chromeBrowserPssKb` | {'int': 1967} |
| `chromeGpuPssKb` | {'int': 1967} |
| `chromeOtherPssKb` | {'int': 1967} |
| `chromeProcesses` | {'int': 1967} |
| `chromeProfiles` | {'int': 1967} |
| `chromeRendererMaxPssKb` | {'int': 1967} |
| `chromeRendererPssKb` | {'int': 1967} |
| `chromeRenderers` | {'int': 1967} |
| `chromeTabs` | {'int': 1967} |
| `chromeTabsProbedProfiles` | {'int': 1967} |
| `chromeUtilityPssKb` | {'int': 1967} |
| `desktopPssKb` | {'int': 1967} |
| `hostPssKb` | {'int': 1967} |
| `kind` | {'str': 1967} |
| `memAvailableKb` | {'int': 1967} |
| `memTotalKb` | {'int': 1967} |
| `otherPssKb` | {'int': 1967} |
| `processes` | {'int': 1967} |
| `pssFallbackProcesses` | {'int': 1967} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1967} |
| `boundedLogPssKb` | {'int': 1967} |
| `boxNodeOtherPssKb` | {'int': 1967} |
| `cookiePersistPssKb` | {'int': 1967} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1967} |
| `execDaemonWindowProcesses` | {'int': 1967} |
| `execDaemonWindowPssKb` | {'int': 1967} |
| `kind` | {'str': 1967} |
| `playwrightServerPssKb` | {'int': 1967} |
| `playwrightWorkerPssKb` | {'int': 1967} |
| `sandHostPssKb` | {'int': 1967} |
| `sessionSyncPssKb` | {'int': 1967} |
| `supervisorPssKb` | {'int': 1967} |
| `uaGovernorPssKb` | {'int': 1967} |
| `unrecognizedNodeProcesses` | {'int': 1967} |
| `unrecognizedNodePssKb` | {'int': 1967} |
| `webBotAuthPssKb` | {'int': 1967} |
| `windowRouterPssKb` | {'int': 1967} |
| `xfcePanelPssKb` | {'int': 1967} |
| `xvfbPssKb` | {'int': 1967} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 495} |
| `kind` | {'str': 495} |
| `source` | {'str': 495} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1967 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
