# sandbox_telemetry_parse — 2026-12-21 02:30:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6597372 lines=14315
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6436 |
| `process_role_sample` | 6436 |
| `store_fuse_start` | 1431 |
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
| `chromeBrowserPssKb` | {'int': 6436} |
| `chromeGpuPssKb` | {'int': 6436} |
| `chromeOtherPssKb` | {'int': 6436} |
| `chromeProcesses` | {'int': 6436} |
| `chromeProfiles` | {'int': 6436} |
| `chromeRendererMaxPssKb` | {'int': 6436} |
| `chromeRendererPssKb` | {'int': 6436} |
| `chromeRenderers` | {'int': 6436} |
| `chromeTabs` | {'int': 6436} |
| `chromeTabsProbedProfiles` | {'int': 6436} |
| `chromeUtilityPssKb` | {'int': 6436} |
| `desktopPssKb` | {'int': 6436} |
| `hostPssKb` | {'int': 6436} |
| `kind` | {'str': 6436} |
| `memAvailableKb` | {'int': 6436} |
| `memTotalKb` | {'int': 6436} |
| `otherPssKb` | {'int': 6436} |
| `processes` | {'int': 6436} |
| `pssFallbackProcesses` | {'int': 6436} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6436} |
| `boundedLogPssKb` | {'int': 6436} |
| `boxNodeOtherPssKb` | {'int': 6436} |
| `cookiePersistPssKb` | {'int': 6436} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6436} |
| `execDaemonWindowProcesses` | {'int': 6436} |
| `execDaemonWindowPssKb` | {'int': 6436} |
| `kind` | {'str': 6436} |
| `playwrightServerPssKb` | {'int': 6436} |
| `playwrightWorkerPssKb` | {'int': 6436} |
| `sandHostPssKb` | {'int': 6436} |
| `sessionSyncPssKb` | {'int': 6436} |
| `supervisorPssKb` | {'int': 6436} |
| `uaGovernorPssKb` | {'int': 6436} |
| `unrecognizedNodeProcesses` | {'int': 6436} |
| `unrecognizedNodePssKb` | {'int': 6436} |
| `webBotAuthPssKb` | {'int': 6436} |
| `windowRouterPssKb` | {'int': 6436} |
| `xfcePanelPssKb` | {'int': 6436} |
| `xvfbPssKb` | {'int': 6436} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1431} |
| `kind` | {'str': 1431} |
| `source` | {'str': 1431} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6436 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
