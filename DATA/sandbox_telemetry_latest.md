# sandbox_telemetry_parse — 2026-12-21 02:14:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6582207 lines=14285
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6421 |
| `process_role_sample` | 6421 |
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
| `chromeBrowserPssKb` | {'int': 6421} |
| `chromeGpuPssKb` | {'int': 6421} |
| `chromeOtherPssKb` | {'int': 6421} |
| `chromeProcesses` | {'int': 6421} |
| `chromeProfiles` | {'int': 6421} |
| `chromeRendererMaxPssKb` | {'int': 6421} |
| `chromeRendererPssKb` | {'int': 6421} |
| `chromeRenderers` | {'int': 6421} |
| `chromeTabs` | {'int': 6421} |
| `chromeTabsProbedProfiles` | {'int': 6421} |
| `chromeUtilityPssKb` | {'int': 6421} |
| `desktopPssKb` | {'int': 6421} |
| `hostPssKb` | {'int': 6421} |
| `kind` | {'str': 6421} |
| `memAvailableKb` | {'int': 6421} |
| `memTotalKb` | {'int': 6421} |
| `otherPssKb` | {'int': 6421} |
| `processes` | {'int': 6421} |
| `pssFallbackProcesses` | {'int': 6421} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6421} |
| `boundedLogPssKb` | {'int': 6421} |
| `boxNodeOtherPssKb` | {'int': 6421} |
| `cookiePersistPssKb` | {'int': 6421} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6421} |
| `execDaemonWindowProcesses` | {'int': 6421} |
| `execDaemonWindowPssKb` | {'int': 6421} |
| `kind` | {'str': 6421} |
| `playwrightServerPssKb` | {'int': 6421} |
| `playwrightWorkerPssKb` | {'int': 6421} |
| `sandHostPssKb` | {'int': 6421} |
| `sessionSyncPssKb` | {'int': 6421} |
| `supervisorPssKb` | {'int': 6421} |
| `uaGovernorPssKb` | {'int': 6421} |
| `unrecognizedNodeProcesses` | {'int': 6421} |
| `unrecognizedNodePssKb` | {'int': 6421} |
| `webBotAuthPssKb` | {'int': 6421} |
| `windowRouterPssKb` | {'int': 6421} |
| `xfcePanelPssKb` | {'int': 6421} |
| `xvfbPssKb` | {'int': 6421} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1431} |
| `kind` | {'str': 1431} |
| `source` | {'str': 1431} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6421 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
