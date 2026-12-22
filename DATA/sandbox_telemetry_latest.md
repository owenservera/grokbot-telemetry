# sandbox_telemetry_parse — 2026-12-22 07:52:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7374219 lines=15993
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7196 |
| `process_role_sample` | 7196 |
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
| `chromeBrowserPssKb` | {'int': 7196} |
| `chromeGpuPssKb` | {'int': 7196} |
| `chromeOtherPssKb` | {'int': 7196} |
| `chromeProcesses` | {'int': 7196} |
| `chromeProfiles` | {'int': 7196} |
| `chromeRendererMaxPssKb` | {'int': 7196} |
| `chromeRendererPssKb` | {'int': 7196} |
| `chromeRenderers` | {'int': 7196} |
| `chromeTabs` | {'int': 7196} |
| `chromeTabsProbedProfiles` | {'int': 7196} |
| `chromeUtilityPssKb` | {'int': 7196} |
| `desktopPssKb` | {'int': 7196} |
| `hostPssKb` | {'int': 7196} |
| `kind` | {'str': 7196} |
| `memAvailableKb` | {'int': 7196} |
| `memTotalKb` | {'int': 7196} |
| `otherPssKb` | {'int': 7196} |
| `processes` | {'int': 7196} |
| `pssFallbackProcesses` | {'int': 7196} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7196} |
| `boundedLogPssKb` | {'int': 7196} |
| `boxNodeOtherPssKb` | {'int': 7196} |
| `cookiePersistPssKb` | {'int': 7196} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7196} |
| `execDaemonWindowProcesses` | {'int': 7196} |
| `execDaemonWindowPssKb` | {'int': 7196} |
| `kind` | {'str': 7196} |
| `playwrightServerPssKb` | {'int': 7196} |
| `playwrightWorkerPssKb` | {'int': 7196} |
| `sandHostPssKb` | {'int': 7196} |
| `sessionSyncPssKb` | {'int': 7196} |
| `supervisorPssKb` | {'int': 7196} |
| `uaGovernorPssKb` | {'int': 7196} |
| `unrecognizedNodeProcesses` | {'int': 7196} |
| `unrecognizedNodePssKb` | {'int': 7196} |
| `webBotAuthPssKb` | {'int': 7196} |
| `windowRouterPssKb` | {'int': 7196} |
| `xfcePanelPssKb` | {'int': 7196} |
| `xvfbPssKb` | {'int': 7196} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1589} |
| `kind` | {'str': 1589} |
| `source` | {'str': 1589} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7196 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
