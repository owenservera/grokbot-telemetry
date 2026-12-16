# sandbox_telemetry_parse — 2026-12-16 20:57:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4015114 lines=8744
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3915 |
| `process_role_sample` | 3915 |
| `store_fuse_start` | 904 |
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
| `chromeBrowserPssKb` | {'int': 3915} |
| `chromeGpuPssKb` | {'int': 3915} |
| `chromeOtherPssKb` | {'int': 3915} |
| `chromeProcesses` | {'int': 3915} |
| `chromeProfiles` | {'int': 3915} |
| `chromeRendererMaxPssKb` | {'int': 3915} |
| `chromeRendererPssKb` | {'int': 3915} |
| `chromeRenderers` | {'int': 3915} |
| `chromeTabs` | {'int': 3915} |
| `chromeTabsProbedProfiles` | {'int': 3915} |
| `chromeUtilityPssKb` | {'int': 3915} |
| `desktopPssKb` | {'int': 3915} |
| `hostPssKb` | {'int': 3915} |
| `kind` | {'str': 3915} |
| `memAvailableKb` | {'int': 3915} |
| `memTotalKb` | {'int': 3915} |
| `otherPssKb` | {'int': 3915} |
| `processes` | {'int': 3915} |
| `pssFallbackProcesses` | {'int': 3915} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3915} |
| `boundedLogPssKb` | {'int': 3915} |
| `boxNodeOtherPssKb` | {'int': 3915} |
| `cookiePersistPssKb` | {'int': 3915} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3915} |
| `execDaemonWindowProcesses` | {'int': 3915} |
| `execDaemonWindowPssKb` | {'int': 3915} |
| `kind` | {'str': 3915} |
| `playwrightServerPssKb` | {'int': 3915} |
| `playwrightWorkerPssKb` | {'int': 3915} |
| `sandHostPssKb` | {'int': 3915} |
| `sessionSyncPssKb` | {'int': 3915} |
| `supervisorPssKb` | {'int': 3915} |
| `uaGovernorPssKb` | {'int': 3915} |
| `unrecognizedNodeProcesses` | {'int': 3915} |
| `unrecognizedNodePssKb` | {'int': 3915} |
| `webBotAuthPssKb` | {'int': 3915} |
| `windowRouterPssKb` | {'int': 3915} |
| `xfcePanelPssKb` | {'int': 3915} |
| `xvfbPssKb` | {'int': 3915} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 904} |
| `kind` | {'str': 904} |
| `source` | {'str': 904} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3915 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
