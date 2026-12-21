# sandbox_telemetry_parse — 2026-12-21 19:06:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6827315 lines=14808
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6661 |
| `process_role_sample` | 6661 |
| `store_fuse_start` | 1474 |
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
| `chromeBrowserPssKb` | {'int': 6661} |
| `chromeGpuPssKb` | {'int': 6661} |
| `chromeOtherPssKb` | {'int': 6661} |
| `chromeProcesses` | {'int': 6661} |
| `chromeProfiles` | {'int': 6661} |
| `chromeRendererMaxPssKb` | {'int': 6661} |
| `chromeRendererPssKb` | {'int': 6661} |
| `chromeRenderers` | {'int': 6661} |
| `chromeTabs` | {'int': 6661} |
| `chromeTabsProbedProfiles` | {'int': 6661} |
| `chromeUtilityPssKb` | {'int': 6661} |
| `desktopPssKb` | {'int': 6661} |
| `hostPssKb` | {'int': 6661} |
| `kind` | {'str': 6661} |
| `memAvailableKb` | {'int': 6661} |
| `memTotalKb` | {'int': 6661} |
| `otherPssKb` | {'int': 6661} |
| `processes` | {'int': 6661} |
| `pssFallbackProcesses` | {'int': 6661} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6661} |
| `boundedLogPssKb` | {'int': 6661} |
| `boxNodeOtherPssKb` | {'int': 6661} |
| `cookiePersistPssKb` | {'int': 6661} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6661} |
| `execDaemonWindowProcesses` | {'int': 6661} |
| `execDaemonWindowPssKb` | {'int': 6661} |
| `kind` | {'str': 6661} |
| `playwrightServerPssKb` | {'int': 6661} |
| `playwrightWorkerPssKb` | {'int': 6661} |
| `sandHostPssKb` | {'int': 6661} |
| `sessionSyncPssKb` | {'int': 6661} |
| `supervisorPssKb` | {'int': 6661} |
| `uaGovernorPssKb` | {'int': 6661} |
| `unrecognizedNodeProcesses` | {'int': 6661} |
| `unrecognizedNodePssKb` | {'int': 6661} |
| `webBotAuthPssKb` | {'int': 6661} |
| `windowRouterPssKb` | {'int': 6661} |
| `xfcePanelPssKb` | {'int': 6661} |
| `xvfbPssKb` | {'int': 6661} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1474} |
| `kind` | {'str': 1474} |
| `source` | {'str': 1474} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6661 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
