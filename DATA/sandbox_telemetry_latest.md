# sandbox_telemetry_parse — 2026-12-22 02:43:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7154166 lines=15515
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6981 |
| `process_role_sample` | 6981 |
| `store_fuse_start` | 1541 |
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
| `chromeBrowserPssKb` | {'int': 6981} |
| `chromeGpuPssKb` | {'int': 6981} |
| `chromeOtherPssKb` | {'int': 6981} |
| `chromeProcesses` | {'int': 6981} |
| `chromeProfiles` | {'int': 6981} |
| `chromeRendererMaxPssKb` | {'int': 6981} |
| `chromeRendererPssKb` | {'int': 6981} |
| `chromeRenderers` | {'int': 6981} |
| `chromeTabs` | {'int': 6981} |
| `chromeTabsProbedProfiles` | {'int': 6981} |
| `chromeUtilityPssKb` | {'int': 6981} |
| `desktopPssKb` | {'int': 6981} |
| `hostPssKb` | {'int': 6981} |
| `kind` | {'str': 6981} |
| `memAvailableKb` | {'int': 6981} |
| `memTotalKb` | {'int': 6981} |
| `otherPssKb` | {'int': 6981} |
| `processes` | {'int': 6981} |
| `pssFallbackProcesses` | {'int': 6981} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6981} |
| `boundedLogPssKb` | {'int': 6981} |
| `boxNodeOtherPssKb` | {'int': 6981} |
| `cookiePersistPssKb` | {'int': 6981} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6981} |
| `execDaemonWindowProcesses` | {'int': 6981} |
| `execDaemonWindowPssKb` | {'int': 6981} |
| `kind` | {'str': 6981} |
| `playwrightServerPssKb` | {'int': 6981} |
| `playwrightWorkerPssKb` | {'int': 6981} |
| `sandHostPssKb` | {'int': 6981} |
| `sessionSyncPssKb` | {'int': 6981} |
| `supervisorPssKb` | {'int': 6981} |
| `uaGovernorPssKb` | {'int': 6981} |
| `unrecognizedNodeProcesses` | {'int': 6981} |
| `unrecognizedNodePssKb` | {'int': 6981} |
| `webBotAuthPssKb` | {'int': 6981} |
| `windowRouterPssKb` | {'int': 6981} |
| `xfcePanelPssKb` | {'int': 6981} |
| `xvfbPssKb` | {'int': 6981} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1541} |
| `kind` | {'str': 1541} |
| `source` | {'str': 1541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6981 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
