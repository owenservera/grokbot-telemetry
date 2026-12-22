# sandbox_telemetry_parse — 2026-12-22 03:58:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7211238 lines=15637
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7037 |
| `process_role_sample` | 7037 |
| `store_fuse_start` | 1551 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7037} |
| `chromeGpuPssKb` | {'int': 7037} |
| `chromeOtherPssKb` | {'int': 7037} |
| `chromeProcesses` | {'int': 7037} |
| `chromeProfiles` | {'int': 7037} |
| `chromeRendererMaxPssKb` | {'int': 7037} |
| `chromeRendererPssKb` | {'int': 7037} |
| `chromeRenderers` | {'int': 7037} |
| `chromeTabs` | {'int': 7037} |
| `chromeTabsProbedProfiles` | {'int': 7037} |
| `chromeUtilityPssKb` | {'int': 7037} |
| `desktopPssKb` | {'int': 7037} |
| `hostPssKb` | {'int': 7037} |
| `kind` | {'str': 7037} |
| `memAvailableKb` | {'int': 7037} |
| `memTotalKb` | {'int': 7037} |
| `otherPssKb` | {'int': 7037} |
| `processes` | {'int': 7037} |
| `pssFallbackProcesses` | {'int': 7037} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7037} |
| `boundedLogPssKb` | {'int': 7037} |
| `boxNodeOtherPssKb` | {'int': 7037} |
| `cookiePersistPssKb` | {'int': 7037} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7037} |
| `execDaemonWindowProcesses` | {'int': 7037} |
| `execDaemonWindowPssKb` | {'int': 7037} |
| `kind` | {'str': 7037} |
| `playwrightServerPssKb` | {'int': 7037} |
| `playwrightWorkerPssKb` | {'int': 7037} |
| `sandHostPssKb` | {'int': 7037} |
| `sessionSyncPssKb` | {'int': 7037} |
| `supervisorPssKb` | {'int': 7037} |
| `uaGovernorPssKb` | {'int': 7037} |
| `unrecognizedNodeProcesses` | {'int': 7037} |
| `unrecognizedNodePssKb` | {'int': 7037} |
| `webBotAuthPssKb` | {'int': 7037} |
| `windowRouterPssKb` | {'int': 7037} |
| `xfcePanelPssKb` | {'int': 7037} |
| `xvfbPssKb` | {'int': 7037} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1551} |
| `kind` | {'str': 1551} |
| `source` | {'str': 1551} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7037 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
