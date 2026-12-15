# sandbox_telemetry_parse — 2026-12-15 15:30:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2717792 lines=5962
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2651 |
| `process_role_sample` | 2651 |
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
| `chromeBrowserPssKb` | {'int': 2651} |
| `chromeGpuPssKb` | {'int': 2651} |
| `chromeOtherPssKb` | {'int': 2651} |
| `chromeProcesses` | {'int': 2651} |
| `chromeProfiles` | {'int': 2651} |
| `chromeRendererMaxPssKb` | {'int': 2651} |
| `chromeRendererPssKb` | {'int': 2651} |
| `chromeRenderers` | {'int': 2651} |
| `chromeTabs` | {'int': 2651} |
| `chromeTabsProbedProfiles` | {'int': 2651} |
| `chromeUtilityPssKb` | {'int': 2651} |
| `desktopPssKb` | {'int': 2651} |
| `hostPssKb` | {'int': 2651} |
| `kind` | {'str': 2651} |
| `memAvailableKb` | {'int': 2651} |
| `memTotalKb` | {'int': 2651} |
| `otherPssKb` | {'int': 2651} |
| `processes` | {'int': 2651} |
| `pssFallbackProcesses` | {'int': 2651} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2651} |
| `boundedLogPssKb` | {'int': 2651} |
| `boxNodeOtherPssKb` | {'int': 2651} |
| `cookiePersistPssKb` | {'int': 2651} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2651} |
| `execDaemonWindowProcesses` | {'int': 2651} |
| `execDaemonWindowPssKb` | {'int': 2651} |
| `kind` | {'str': 2651} |
| `playwrightServerPssKb` | {'int': 2651} |
| `playwrightWorkerPssKb` | {'int': 2651} |
| `sandHostPssKb` | {'int': 2651} |
| `sessionSyncPssKb` | {'int': 2651} |
| `supervisorPssKb` | {'int': 2651} |
| `uaGovernorPssKb` | {'int': 2651} |
| `unrecognizedNodeProcesses` | {'int': 2651} |
| `unrecognizedNodePssKb` | {'int': 2651} |
| `webBotAuthPssKb` | {'int': 2651} |
| `windowRouterPssKb` | {'int': 2651} |
| `xfcePanelPssKb` | {'int': 2651} |
| `xvfbPssKb` | {'int': 2651} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 652} |
| `kind` | {'str': 652} |
| `source` | {'str': 652} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2651 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
