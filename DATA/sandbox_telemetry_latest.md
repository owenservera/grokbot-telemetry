# sandbox_telemetry_parse — 2026-12-18 22:04:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6183530 lines=13420
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6031 |
| `process_role_sample` | 6031 |
| `store_fuse_start` | 1348 |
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
| `chromeBrowserPssKb` | {'int': 6031} |
| `chromeGpuPssKb` | {'int': 6031} |
| `chromeOtherPssKb` | {'int': 6031} |
| `chromeProcesses` | {'int': 6031} |
| `chromeProfiles` | {'int': 6031} |
| `chromeRendererMaxPssKb` | {'int': 6031} |
| `chromeRendererPssKb` | {'int': 6031} |
| `chromeRenderers` | {'int': 6031} |
| `chromeTabs` | {'int': 6031} |
| `chromeTabsProbedProfiles` | {'int': 6031} |
| `chromeUtilityPssKb` | {'int': 6031} |
| `desktopPssKb` | {'int': 6031} |
| `hostPssKb` | {'int': 6031} |
| `kind` | {'str': 6031} |
| `memAvailableKb` | {'int': 6031} |
| `memTotalKb` | {'int': 6031} |
| `otherPssKb` | {'int': 6031} |
| `processes` | {'int': 6031} |
| `pssFallbackProcesses` | {'int': 6031} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6031} |
| `boundedLogPssKb` | {'int': 6031} |
| `boxNodeOtherPssKb` | {'int': 6031} |
| `cookiePersistPssKb` | {'int': 6031} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6031} |
| `execDaemonWindowProcesses` | {'int': 6031} |
| `execDaemonWindowPssKb` | {'int': 6031} |
| `kind` | {'str': 6031} |
| `playwrightServerPssKb` | {'int': 6031} |
| `playwrightWorkerPssKb` | {'int': 6031} |
| `sandHostPssKb` | {'int': 6031} |
| `sessionSyncPssKb` | {'int': 6031} |
| `supervisorPssKb` | {'int': 6031} |
| `uaGovernorPssKb` | {'int': 6031} |
| `unrecognizedNodeProcesses` | {'int': 6031} |
| `unrecognizedNodePssKb` | {'int': 6031} |
| `webBotAuthPssKb` | {'int': 6031} |
| `windowRouterPssKb` | {'int': 6031} |
| `xfcePanelPssKb` | {'int': 6031} |
| `xvfbPssKb` | {'int': 6031} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1348} |
| `kind` | {'str': 1348} |
| `source` | {'str': 1348} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6031 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
