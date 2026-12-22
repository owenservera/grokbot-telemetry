# sandbox_telemetry_parse — 2026-12-22 07:55:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7376241 lines=15997
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7198 |
| `process_role_sample` | 7198 |
| `store_fuse_start` | 1589 |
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
| `chromeBrowserPssKb` | {'int': 7198} |
| `chromeGpuPssKb` | {'int': 7198} |
| `chromeOtherPssKb` | {'int': 7198} |
| `chromeProcesses` | {'int': 7198} |
| `chromeProfiles` | {'int': 7198} |
| `chromeRendererMaxPssKb` | {'int': 7198} |
| `chromeRendererPssKb` | {'int': 7198} |
| `chromeRenderers` | {'int': 7198} |
| `chromeTabs` | {'int': 7198} |
| `chromeTabsProbedProfiles` | {'int': 7198} |
| `chromeUtilityPssKb` | {'int': 7198} |
| `desktopPssKb` | {'int': 7198} |
| `hostPssKb` | {'int': 7198} |
| `kind` | {'str': 7198} |
| `memAvailableKb` | {'int': 7198} |
| `memTotalKb` | {'int': 7198} |
| `otherPssKb` | {'int': 7198} |
| `processes` | {'int': 7198} |
| `pssFallbackProcesses` | {'int': 7198} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7198} |
| `boundedLogPssKb` | {'int': 7198} |
| `boxNodeOtherPssKb` | {'int': 7198} |
| `cookiePersistPssKb` | {'int': 7198} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7198} |
| `execDaemonWindowProcesses` | {'int': 7198} |
| `execDaemonWindowPssKb` | {'int': 7198} |
| `kind` | {'str': 7198} |
| `playwrightServerPssKb` | {'int': 7198} |
| `playwrightWorkerPssKb` | {'int': 7198} |
| `sandHostPssKb` | {'int': 7198} |
| `sessionSyncPssKb` | {'int': 7198} |
| `supervisorPssKb` | {'int': 7198} |
| `uaGovernorPssKb` | {'int': 7198} |
| `unrecognizedNodeProcesses` | {'int': 7198} |
| `unrecognizedNodePssKb` | {'int': 7198} |
| `webBotAuthPssKb` | {'int': 7198} |
| `windowRouterPssKb` | {'int': 7198} |
| `xfcePanelPssKb` | {'int': 7198} |
| `xvfbPssKb` | {'int': 7198} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1589} |
| `kind` | {'str': 1589} |
| `source` | {'str': 1589} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7198 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
