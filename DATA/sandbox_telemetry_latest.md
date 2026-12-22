# sandbox_telemetry_parse — 2026-12-22 02:54:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7165232 lines=15537
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6992 |
| `process_role_sample` | 6992 |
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
| `chromeBrowserPssKb` | {'int': 6992} |
| `chromeGpuPssKb` | {'int': 6992} |
| `chromeOtherPssKb` | {'int': 6992} |
| `chromeProcesses` | {'int': 6992} |
| `chromeProfiles` | {'int': 6992} |
| `chromeRendererMaxPssKb` | {'int': 6992} |
| `chromeRendererPssKb` | {'int': 6992} |
| `chromeRenderers` | {'int': 6992} |
| `chromeTabs` | {'int': 6992} |
| `chromeTabsProbedProfiles` | {'int': 6992} |
| `chromeUtilityPssKb` | {'int': 6992} |
| `desktopPssKb` | {'int': 6992} |
| `hostPssKb` | {'int': 6992} |
| `kind` | {'str': 6992} |
| `memAvailableKb` | {'int': 6992} |
| `memTotalKb` | {'int': 6992} |
| `otherPssKb` | {'int': 6992} |
| `processes` | {'int': 6992} |
| `pssFallbackProcesses` | {'int': 6992} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6992} |
| `boundedLogPssKb` | {'int': 6992} |
| `boxNodeOtherPssKb` | {'int': 6992} |
| `cookiePersistPssKb` | {'int': 6992} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6992} |
| `execDaemonWindowProcesses` | {'int': 6992} |
| `execDaemonWindowPssKb` | {'int': 6992} |
| `kind` | {'str': 6992} |
| `playwrightServerPssKb` | {'int': 6992} |
| `playwrightWorkerPssKb` | {'int': 6992} |
| `sandHostPssKb` | {'int': 6992} |
| `sessionSyncPssKb` | {'int': 6992} |
| `supervisorPssKb` | {'int': 6992} |
| `uaGovernorPssKb` | {'int': 6992} |
| `unrecognizedNodeProcesses` | {'int': 6992} |
| `unrecognizedNodePssKb` | {'int': 6992} |
| `webBotAuthPssKb` | {'int': 6992} |
| `windowRouterPssKb` | {'int': 6992} |
| `xfcePanelPssKb` | {'int': 6992} |
| `xvfbPssKb` | {'int': 6992} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1541} |
| `kind` | {'str': 1541} |
| `source` | {'str': 1541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6992 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
