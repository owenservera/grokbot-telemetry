# sandbox_telemetry_parse — 2026-12-15 21:15:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2973474 lines=6512
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2900 |
| `process_role_sample` | 2900 |
| `store_fuse_start` | 702 |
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
| `chromeBrowserPssKb` | {'int': 2900} |
| `chromeGpuPssKb` | {'int': 2900} |
| `chromeOtherPssKb` | {'int': 2900} |
| `chromeProcesses` | {'int': 2900} |
| `chromeProfiles` | {'int': 2900} |
| `chromeRendererMaxPssKb` | {'int': 2900} |
| `chromeRendererPssKb` | {'int': 2900} |
| `chromeRenderers` | {'int': 2900} |
| `chromeTabs` | {'int': 2900} |
| `chromeTabsProbedProfiles` | {'int': 2900} |
| `chromeUtilityPssKb` | {'int': 2900} |
| `desktopPssKb` | {'int': 2900} |
| `hostPssKb` | {'int': 2900} |
| `kind` | {'str': 2900} |
| `memAvailableKb` | {'int': 2900} |
| `memTotalKb` | {'int': 2900} |
| `otherPssKb` | {'int': 2900} |
| `processes` | {'int': 2900} |
| `pssFallbackProcesses` | {'int': 2900} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2900} |
| `boundedLogPssKb` | {'int': 2900} |
| `boxNodeOtherPssKb` | {'int': 2900} |
| `cookiePersistPssKb` | {'int': 2900} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2900} |
| `execDaemonWindowProcesses` | {'int': 2900} |
| `execDaemonWindowPssKb` | {'int': 2900} |
| `kind` | {'str': 2900} |
| `playwrightServerPssKb` | {'int': 2900} |
| `playwrightWorkerPssKb` | {'int': 2900} |
| `sandHostPssKb` | {'int': 2900} |
| `sessionSyncPssKb` | {'int': 2900} |
| `supervisorPssKb` | {'int': 2900} |
| `uaGovernorPssKb` | {'int': 2900} |
| `unrecognizedNodeProcesses` | {'int': 2900} |
| `unrecognizedNodePssKb` | {'int': 2900} |
| `webBotAuthPssKb` | {'int': 2900} |
| `windowRouterPssKb` | {'int': 2900} |
| `xfcePanelPssKb` | {'int': 2900} |
| `xvfbPssKb` | {'int': 2900} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 702} |
| `kind` | {'str': 702} |
| `source` | {'str': 702} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2900 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
