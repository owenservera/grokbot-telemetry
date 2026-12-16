# sandbox_telemetry_parse — 2026-12-16 07:58:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3430306 lines=7504
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3344 |
| `process_role_sample` | 3344 |
| `store_fuse_start` | 806 |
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
| `chromeBrowserPssKb` | {'int': 3344} |
| `chromeGpuPssKb` | {'int': 3344} |
| `chromeOtherPssKb` | {'int': 3344} |
| `chromeProcesses` | {'int': 3344} |
| `chromeProfiles` | {'int': 3344} |
| `chromeRendererMaxPssKb` | {'int': 3344} |
| `chromeRendererPssKb` | {'int': 3344} |
| `chromeRenderers` | {'int': 3344} |
| `chromeTabs` | {'int': 3344} |
| `chromeTabsProbedProfiles` | {'int': 3344} |
| `chromeUtilityPssKb` | {'int': 3344} |
| `desktopPssKb` | {'int': 3344} |
| `hostPssKb` | {'int': 3344} |
| `kind` | {'str': 3344} |
| `memAvailableKb` | {'int': 3344} |
| `memTotalKb` | {'int': 3344} |
| `otherPssKb` | {'int': 3344} |
| `processes` | {'int': 3344} |
| `pssFallbackProcesses` | {'int': 3344} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3344} |
| `boundedLogPssKb` | {'int': 3344} |
| `boxNodeOtherPssKb` | {'int': 3344} |
| `cookiePersistPssKb` | {'int': 3344} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3344} |
| `execDaemonWindowProcesses` | {'int': 3344} |
| `execDaemonWindowPssKb` | {'int': 3344} |
| `kind` | {'str': 3344} |
| `playwrightServerPssKb` | {'int': 3344} |
| `playwrightWorkerPssKb` | {'int': 3344} |
| `sandHostPssKb` | {'int': 3344} |
| `sessionSyncPssKb` | {'int': 3344} |
| `supervisorPssKb` | {'int': 3344} |
| `uaGovernorPssKb` | {'int': 3344} |
| `unrecognizedNodeProcesses` | {'int': 3344} |
| `unrecognizedNodePssKb` | {'int': 3344} |
| `webBotAuthPssKb` | {'int': 3344} |
| `windowRouterPssKb` | {'int': 3344} |
| `xfcePanelPssKb` | {'int': 3344} |
| `xvfbPssKb` | {'int': 3344} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 806} |
| `kind` | {'str': 806} |
| `source` | {'str': 806} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3344 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
