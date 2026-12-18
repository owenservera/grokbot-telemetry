# sandbox_telemetry_parse — 2026-12-18 19:25:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6076278 lines=13188
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5926 |
| `process_role_sample` | 5926 |
| `store_fuse_start` | 1326 |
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
| `chromeBrowserPssKb` | {'int': 5926} |
| `chromeGpuPssKb` | {'int': 5926} |
| `chromeOtherPssKb` | {'int': 5926} |
| `chromeProcesses` | {'int': 5926} |
| `chromeProfiles` | {'int': 5926} |
| `chromeRendererMaxPssKb` | {'int': 5926} |
| `chromeRendererPssKb` | {'int': 5926} |
| `chromeRenderers` | {'int': 5926} |
| `chromeTabs` | {'int': 5926} |
| `chromeTabsProbedProfiles` | {'int': 5926} |
| `chromeUtilityPssKb` | {'int': 5926} |
| `desktopPssKb` | {'int': 5926} |
| `hostPssKb` | {'int': 5926} |
| `kind` | {'str': 5926} |
| `memAvailableKb` | {'int': 5926} |
| `memTotalKb` | {'int': 5926} |
| `otherPssKb` | {'int': 5926} |
| `processes` | {'int': 5926} |
| `pssFallbackProcesses` | {'int': 5926} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5926} |
| `boundedLogPssKb` | {'int': 5926} |
| `boxNodeOtherPssKb` | {'int': 5926} |
| `cookiePersistPssKb` | {'int': 5926} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5926} |
| `execDaemonWindowProcesses` | {'int': 5926} |
| `execDaemonWindowPssKb` | {'int': 5926} |
| `kind` | {'str': 5926} |
| `playwrightServerPssKb` | {'int': 5926} |
| `playwrightWorkerPssKb` | {'int': 5926} |
| `sandHostPssKb` | {'int': 5926} |
| `sessionSyncPssKb` | {'int': 5926} |
| `supervisorPssKb` | {'int': 5926} |
| `uaGovernorPssKb` | {'int': 5926} |
| `unrecognizedNodeProcesses` | {'int': 5926} |
| `unrecognizedNodePssKb` | {'int': 5926} |
| `webBotAuthPssKb` | {'int': 5926} |
| `windowRouterPssKb` | {'int': 5926} |
| `xfcePanelPssKb` | {'int': 5926} |
| `xvfbPssKb` | {'int': 5926} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1326} |
| `kind` | {'str': 1326} |
| `source` | {'str': 1326} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5926 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
