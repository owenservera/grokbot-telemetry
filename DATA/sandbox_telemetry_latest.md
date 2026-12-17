# sandbox_telemetry_parse — 2026-12-17 16:36:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4925280 lines=10695
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4802 |
| `process_role_sample` | 4802 |
| `store_fuse_start` | 1081 |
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
| `chromeBrowserPssKb` | {'int': 4802} |
| `chromeGpuPssKb` | {'int': 4802} |
| `chromeOtherPssKb` | {'int': 4802} |
| `chromeProcesses` | {'int': 4802} |
| `chromeProfiles` | {'int': 4802} |
| `chromeRendererMaxPssKb` | {'int': 4802} |
| `chromeRendererPssKb` | {'int': 4802} |
| `chromeRenderers` | {'int': 4802} |
| `chromeTabs` | {'int': 4802} |
| `chromeTabsProbedProfiles` | {'int': 4802} |
| `chromeUtilityPssKb` | {'int': 4802} |
| `desktopPssKb` | {'int': 4802} |
| `hostPssKb` | {'int': 4802} |
| `kind` | {'str': 4802} |
| `memAvailableKb` | {'int': 4802} |
| `memTotalKb` | {'int': 4802} |
| `otherPssKb` | {'int': 4802} |
| `processes` | {'int': 4802} |
| `pssFallbackProcesses` | {'int': 4802} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4802} |
| `boundedLogPssKb` | {'int': 4802} |
| `boxNodeOtherPssKb` | {'int': 4802} |
| `cookiePersistPssKb` | {'int': 4802} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4802} |
| `execDaemonWindowProcesses` | {'int': 4802} |
| `execDaemonWindowPssKb` | {'int': 4802} |
| `kind` | {'str': 4802} |
| `playwrightServerPssKb` | {'int': 4802} |
| `playwrightWorkerPssKb` | {'int': 4802} |
| `sandHostPssKb` | {'int': 4802} |
| `sessionSyncPssKb` | {'int': 4802} |
| `supervisorPssKb` | {'int': 4802} |
| `uaGovernorPssKb` | {'int': 4802} |
| `unrecognizedNodeProcesses` | {'int': 4802} |
| `unrecognizedNodePssKb` | {'int': 4802} |
| `webBotAuthPssKb` | {'int': 4802} |
| `windowRouterPssKb` | {'int': 4802} |
| `xfcePanelPssKb` | {'int': 4802} |
| `xvfbPssKb` | {'int': 4802} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1081} |
| `kind` | {'str': 1081} |
| `source` | {'str': 1081} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4802 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
