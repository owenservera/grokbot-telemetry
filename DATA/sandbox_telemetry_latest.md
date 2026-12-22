# sandbox_telemetry_parse — 2026-12-22 02:59:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7169256 lines=15545
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6996 |
| `process_role_sample` | 6996 |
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
| `chromeBrowserPssKb` | {'int': 6996} |
| `chromeGpuPssKb` | {'int': 6996} |
| `chromeOtherPssKb` | {'int': 6996} |
| `chromeProcesses` | {'int': 6996} |
| `chromeProfiles` | {'int': 6996} |
| `chromeRendererMaxPssKb` | {'int': 6996} |
| `chromeRendererPssKb` | {'int': 6996} |
| `chromeRenderers` | {'int': 6996} |
| `chromeTabs` | {'int': 6996} |
| `chromeTabsProbedProfiles` | {'int': 6996} |
| `chromeUtilityPssKb` | {'int': 6996} |
| `desktopPssKb` | {'int': 6996} |
| `hostPssKb` | {'int': 6996} |
| `kind` | {'str': 6996} |
| `memAvailableKb` | {'int': 6996} |
| `memTotalKb` | {'int': 6996} |
| `otherPssKb` | {'int': 6996} |
| `processes` | {'int': 6996} |
| `pssFallbackProcesses` | {'int': 6996} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6996} |
| `boundedLogPssKb` | {'int': 6996} |
| `boxNodeOtherPssKb` | {'int': 6996} |
| `cookiePersistPssKb` | {'int': 6996} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6996} |
| `execDaemonWindowProcesses` | {'int': 6996} |
| `execDaemonWindowPssKb` | {'int': 6996} |
| `kind` | {'str': 6996} |
| `playwrightServerPssKb` | {'int': 6996} |
| `playwrightWorkerPssKb` | {'int': 6996} |
| `sandHostPssKb` | {'int': 6996} |
| `sessionSyncPssKb` | {'int': 6996} |
| `supervisorPssKb` | {'int': 6996} |
| `uaGovernorPssKb` | {'int': 6996} |
| `unrecognizedNodeProcesses` | {'int': 6996} |
| `unrecognizedNodePssKb` | {'int': 6996} |
| `webBotAuthPssKb` | {'int': 6996} |
| `windowRouterPssKb` | {'int': 6996} |
| `xfcePanelPssKb` | {'int': 6996} |
| `xvfbPssKb` | {'int': 6996} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1541} |
| `kind` | {'str': 1541} |
| `source` | {'str': 1541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6996 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
