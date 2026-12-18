# sandbox_telemetry_parse — 2026-12-18 23:40:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6256059 lines=13577
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6102 |
| `process_role_sample` | 6102 |
| `store_fuse_start` | 1363 |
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
| `chromeBrowserPssKb` | {'int': 6102} |
| `chromeGpuPssKb` | {'int': 6102} |
| `chromeOtherPssKb` | {'int': 6102} |
| `chromeProcesses` | {'int': 6102} |
| `chromeProfiles` | {'int': 6102} |
| `chromeRendererMaxPssKb` | {'int': 6102} |
| `chromeRendererPssKb` | {'int': 6102} |
| `chromeRenderers` | {'int': 6102} |
| `chromeTabs` | {'int': 6102} |
| `chromeTabsProbedProfiles` | {'int': 6102} |
| `chromeUtilityPssKb` | {'int': 6102} |
| `desktopPssKb` | {'int': 6102} |
| `hostPssKb` | {'int': 6102} |
| `kind` | {'str': 6102} |
| `memAvailableKb` | {'int': 6102} |
| `memTotalKb` | {'int': 6102} |
| `otherPssKb` | {'int': 6102} |
| `processes` | {'int': 6102} |
| `pssFallbackProcesses` | {'int': 6102} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6102} |
| `boundedLogPssKb` | {'int': 6102} |
| `boxNodeOtherPssKb` | {'int': 6102} |
| `cookiePersistPssKb` | {'int': 6102} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6102} |
| `execDaemonWindowProcesses` | {'int': 6102} |
| `execDaemonWindowPssKb` | {'int': 6102} |
| `kind` | {'str': 6102} |
| `playwrightServerPssKb` | {'int': 6102} |
| `playwrightWorkerPssKb` | {'int': 6102} |
| `sandHostPssKb` | {'int': 6102} |
| `sessionSyncPssKb` | {'int': 6102} |
| `supervisorPssKb` | {'int': 6102} |
| `uaGovernorPssKb` | {'int': 6102} |
| `unrecognizedNodeProcesses` | {'int': 6102} |
| `unrecognizedNodePssKb` | {'int': 6102} |
| `webBotAuthPssKb` | {'int': 6102} |
| `windowRouterPssKb` | {'int': 6102} |
| `xfcePanelPssKb` | {'int': 6102} |
| `xvfbPssKb` | {'int': 6102} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1363} |
| `kind` | {'str': 1363} |
| `source` | {'str': 1363} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6102 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
