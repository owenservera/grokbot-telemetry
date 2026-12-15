# sandbox_telemetry_parse — 2026-12-15 15:28:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2715770 lines=5958
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2649 |
| `process_role_sample` | 2649 |
| `store_fuse_start` | 652 |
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
| `chromeBrowserPssKb` | {'int': 2649} |
| `chromeGpuPssKb` | {'int': 2649} |
| `chromeOtherPssKb` | {'int': 2649} |
| `chromeProcesses` | {'int': 2649} |
| `chromeProfiles` | {'int': 2649} |
| `chromeRendererMaxPssKb` | {'int': 2649} |
| `chromeRendererPssKb` | {'int': 2649} |
| `chromeRenderers` | {'int': 2649} |
| `chromeTabs` | {'int': 2649} |
| `chromeTabsProbedProfiles` | {'int': 2649} |
| `chromeUtilityPssKb` | {'int': 2649} |
| `desktopPssKb` | {'int': 2649} |
| `hostPssKb` | {'int': 2649} |
| `kind` | {'str': 2649} |
| `memAvailableKb` | {'int': 2649} |
| `memTotalKb` | {'int': 2649} |
| `otherPssKb` | {'int': 2649} |
| `processes` | {'int': 2649} |
| `pssFallbackProcesses` | {'int': 2649} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2649} |
| `boundedLogPssKb` | {'int': 2649} |
| `boxNodeOtherPssKb` | {'int': 2649} |
| `cookiePersistPssKb` | {'int': 2649} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2649} |
| `execDaemonWindowProcesses` | {'int': 2649} |
| `execDaemonWindowPssKb` | {'int': 2649} |
| `kind` | {'str': 2649} |
| `playwrightServerPssKb` | {'int': 2649} |
| `playwrightWorkerPssKb` | {'int': 2649} |
| `sandHostPssKb` | {'int': 2649} |
| `sessionSyncPssKb` | {'int': 2649} |
| `supervisorPssKb` | {'int': 2649} |
| `uaGovernorPssKb` | {'int': 2649} |
| `unrecognizedNodeProcesses` | {'int': 2649} |
| `unrecognizedNodePssKb` | {'int': 2649} |
| `webBotAuthPssKb` | {'int': 2649} |
| `windowRouterPssKb` | {'int': 2649} |
| `xfcePanelPssKb` | {'int': 2649} |
| `xvfbPssKb` | {'int': 2649} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 652} |
| `kind` | {'str': 652} |
| `source` | {'str': 652} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2649 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
