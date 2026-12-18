# sandbox_telemetry_parse — 2026-12-18 20:23:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6111999 lines=13265
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5961 |
| `process_role_sample` | 5961 |
| `store_fuse_start` | 1333 |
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
| `chromeBrowserPssKb` | {'int': 5961} |
| `chromeGpuPssKb` | {'int': 5961} |
| `chromeOtherPssKb` | {'int': 5961} |
| `chromeProcesses` | {'int': 5961} |
| `chromeProfiles` | {'int': 5961} |
| `chromeRendererMaxPssKb` | {'int': 5961} |
| `chromeRendererPssKb` | {'int': 5961} |
| `chromeRenderers` | {'int': 5961} |
| `chromeTabs` | {'int': 5961} |
| `chromeTabsProbedProfiles` | {'int': 5961} |
| `chromeUtilityPssKb` | {'int': 5961} |
| `desktopPssKb` | {'int': 5961} |
| `hostPssKb` | {'int': 5961} |
| `kind` | {'str': 5961} |
| `memAvailableKb` | {'int': 5961} |
| `memTotalKb` | {'int': 5961} |
| `otherPssKb` | {'int': 5961} |
| `processes` | {'int': 5961} |
| `pssFallbackProcesses` | {'int': 5961} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5961} |
| `boundedLogPssKb` | {'int': 5961} |
| `boxNodeOtherPssKb` | {'int': 5961} |
| `cookiePersistPssKb` | {'int': 5961} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5961} |
| `execDaemonWindowProcesses` | {'int': 5961} |
| `execDaemonWindowPssKb` | {'int': 5961} |
| `kind` | {'str': 5961} |
| `playwrightServerPssKb` | {'int': 5961} |
| `playwrightWorkerPssKb` | {'int': 5961} |
| `sandHostPssKb` | {'int': 5961} |
| `sessionSyncPssKb` | {'int': 5961} |
| `supervisorPssKb` | {'int': 5961} |
| `uaGovernorPssKb` | {'int': 5961} |
| `unrecognizedNodeProcesses` | {'int': 5961} |
| `unrecognizedNodePssKb` | {'int': 5961} |
| `webBotAuthPssKb` | {'int': 5961} |
| `windowRouterPssKb` | {'int': 5961} |
| `xfcePanelPssKb` | {'int': 5961} |
| `xvfbPssKb` | {'int': 5961} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1333} |
| `kind` | {'str': 1333} |
| `source` | {'str': 1333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5961 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
