# sandbox_telemetry_parse — 2026-12-23 01:21:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8072470 lines=17518
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7874 |
| `process_role_sample` | 7874 |
| `store_fuse_start` | 1758 |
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
| `chromeBrowserPssKb` | {'int': 7874} |
| `chromeGpuPssKb` | {'int': 7874} |
| `chromeOtherPssKb` | {'int': 7874} |
| `chromeProcesses` | {'int': 7874} |
| `chromeProfiles` | {'int': 7874} |
| `chromeRendererMaxPssKb` | {'int': 7874} |
| `chromeRendererPssKb` | {'int': 7874} |
| `chromeRenderers` | {'int': 7874} |
| `chromeTabs` | {'int': 7874} |
| `chromeTabsProbedProfiles` | {'int': 7874} |
| `chromeUtilityPssKb` | {'int': 7874} |
| `desktopPssKb` | {'int': 7874} |
| `hostPssKb` | {'int': 7874} |
| `kind` | {'str': 7874} |
| `memAvailableKb` | {'int': 7874} |
| `memTotalKb` | {'int': 7874} |
| `otherPssKb` | {'int': 7874} |
| `processes` | {'int': 7874} |
| `pssFallbackProcesses` | {'int': 7874} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7874} |
| `boundedLogPssKb` | {'int': 7874} |
| `boxNodeOtherPssKb` | {'int': 7874} |
| `cookiePersistPssKb` | {'int': 7874} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7874} |
| `execDaemonWindowProcesses` | {'int': 7874} |
| `execDaemonWindowPssKb` | {'int': 7874} |
| `kind` | {'str': 7874} |
| `playwrightServerPssKb` | {'int': 7874} |
| `playwrightWorkerPssKb` | {'int': 7874} |
| `sandHostPssKb` | {'int': 7874} |
| `sessionSyncPssKb` | {'int': 7874} |
| `supervisorPssKb` | {'int': 7874} |
| `uaGovernorPssKb` | {'int': 7874} |
| `unrecognizedNodeProcesses` | {'int': 7874} |
| `unrecognizedNodePssKb` | {'int': 7874} |
| `webBotAuthPssKb` | {'int': 7874} |
| `windowRouterPssKb` | {'int': 7874} |
| `xfcePanelPssKb` | {'int': 7874} |
| `xvfbPssKb` | {'int': 7874} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1758} |
| `kind` | {'str': 1758} |
| `source` | {'str': 1758} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7874 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
