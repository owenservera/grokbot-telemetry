# sandbox_telemetry_parse — 2026-12-15 11:52:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2561619 lines=5623
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2499 |
| `process_role_sample` | 2499 |
| `store_fuse_start` | 617 |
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
| `chromeBrowserPssKb` | {'int': 2499} |
| `chromeGpuPssKb` | {'int': 2499} |
| `chromeOtherPssKb` | {'int': 2499} |
| `chromeProcesses` | {'int': 2499} |
| `chromeProfiles` | {'int': 2499} |
| `chromeRendererMaxPssKb` | {'int': 2499} |
| `chromeRendererPssKb` | {'int': 2499} |
| `chromeRenderers` | {'int': 2499} |
| `chromeTabs` | {'int': 2499} |
| `chromeTabsProbedProfiles` | {'int': 2499} |
| `chromeUtilityPssKb` | {'int': 2499} |
| `desktopPssKb` | {'int': 2499} |
| `hostPssKb` | {'int': 2499} |
| `kind` | {'str': 2499} |
| `memAvailableKb` | {'int': 2499} |
| `memTotalKb` | {'int': 2499} |
| `otherPssKb` | {'int': 2499} |
| `processes` | {'int': 2499} |
| `pssFallbackProcesses` | {'int': 2499} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2499} |
| `boundedLogPssKb` | {'int': 2499} |
| `boxNodeOtherPssKb` | {'int': 2499} |
| `cookiePersistPssKb` | {'int': 2499} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2499} |
| `execDaemonWindowProcesses` | {'int': 2499} |
| `execDaemonWindowPssKb` | {'int': 2499} |
| `kind` | {'str': 2499} |
| `playwrightServerPssKb` | {'int': 2499} |
| `playwrightWorkerPssKb` | {'int': 2499} |
| `sandHostPssKb` | {'int': 2499} |
| `sessionSyncPssKb` | {'int': 2499} |
| `supervisorPssKb` | {'int': 2499} |
| `uaGovernorPssKb` | {'int': 2499} |
| `unrecognizedNodeProcesses` | {'int': 2499} |
| `unrecognizedNodePssKb` | {'int': 2499} |
| `webBotAuthPssKb` | {'int': 2499} |
| `windowRouterPssKb` | {'int': 2499} |
| `xfcePanelPssKb` | {'int': 2499} |
| `xvfbPssKb` | {'int': 2499} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 617} |
| `kind` | {'str': 617} |
| `source` | {'str': 617} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2499 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
