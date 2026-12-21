# sandbox_telemetry_parse — 2026-12-22 00:52:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7079332 lines=15350
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6908 |
| `process_role_sample` | 6908 |
| `store_fuse_start` | 1522 |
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
| `chromeBrowserPssKb` | {'int': 6908} |
| `chromeGpuPssKb` | {'int': 6908} |
| `chromeOtherPssKb` | {'int': 6908} |
| `chromeProcesses` | {'int': 6908} |
| `chromeProfiles` | {'int': 6908} |
| `chromeRendererMaxPssKb` | {'int': 6908} |
| `chromeRendererPssKb` | {'int': 6908} |
| `chromeRenderers` | {'int': 6908} |
| `chromeTabs` | {'int': 6908} |
| `chromeTabsProbedProfiles` | {'int': 6908} |
| `chromeUtilityPssKb` | {'int': 6908} |
| `desktopPssKb` | {'int': 6908} |
| `hostPssKb` | {'int': 6908} |
| `kind` | {'str': 6908} |
| `memAvailableKb` | {'int': 6908} |
| `memTotalKb` | {'int': 6908} |
| `otherPssKb` | {'int': 6908} |
| `processes` | {'int': 6908} |
| `pssFallbackProcesses` | {'int': 6908} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6908} |
| `boundedLogPssKb` | {'int': 6908} |
| `boxNodeOtherPssKb` | {'int': 6908} |
| `cookiePersistPssKb` | {'int': 6908} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6908} |
| `execDaemonWindowProcesses` | {'int': 6908} |
| `execDaemonWindowPssKb` | {'int': 6908} |
| `kind` | {'str': 6908} |
| `playwrightServerPssKb` | {'int': 6908} |
| `playwrightWorkerPssKb` | {'int': 6908} |
| `sandHostPssKb` | {'int': 6908} |
| `sessionSyncPssKb` | {'int': 6908} |
| `supervisorPssKb` | {'int': 6908} |
| `uaGovernorPssKb` | {'int': 6908} |
| `unrecognizedNodeProcesses` | {'int': 6908} |
| `unrecognizedNodePssKb` | {'int': 6908} |
| `webBotAuthPssKb` | {'int': 6908} |
| `windowRouterPssKb` | {'int': 6908} |
| `xfcePanelPssKb` | {'int': 6908} |
| `xvfbPssKb` | {'int': 6908} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1522} |
| `kind` | {'str': 1522} |
| `source` | {'str': 1522} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6908 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
