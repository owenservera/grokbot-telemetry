# sandbox_telemetry_parse — 2026-12-21 18:57:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6822138 lines=14796
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6656 |
| `process_role_sample` | 6656 |
| `store_fuse_start` | 1472 |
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
| `chromeBrowserPssKb` | {'int': 6656} |
| `chromeGpuPssKb` | {'int': 6656} |
| `chromeOtherPssKb` | {'int': 6656} |
| `chromeProcesses` | {'int': 6656} |
| `chromeProfiles` | {'int': 6656} |
| `chromeRendererMaxPssKb` | {'int': 6656} |
| `chromeRendererPssKb` | {'int': 6656} |
| `chromeRenderers` | {'int': 6656} |
| `chromeTabs` | {'int': 6656} |
| `chromeTabsProbedProfiles` | {'int': 6656} |
| `chromeUtilityPssKb` | {'int': 6656} |
| `desktopPssKb` | {'int': 6656} |
| `hostPssKb` | {'int': 6656} |
| `kind` | {'str': 6656} |
| `memAvailableKb` | {'int': 6656} |
| `memTotalKb` | {'int': 6656} |
| `otherPssKb` | {'int': 6656} |
| `processes` | {'int': 6656} |
| `pssFallbackProcesses` | {'int': 6656} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6656} |
| `boundedLogPssKb` | {'int': 6656} |
| `boxNodeOtherPssKb` | {'int': 6656} |
| `cookiePersistPssKb` | {'int': 6656} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6656} |
| `execDaemonWindowProcesses` | {'int': 6656} |
| `execDaemonWindowPssKb` | {'int': 6656} |
| `kind` | {'str': 6656} |
| `playwrightServerPssKb` | {'int': 6656} |
| `playwrightWorkerPssKb` | {'int': 6656} |
| `sandHostPssKb` | {'int': 6656} |
| `sessionSyncPssKb` | {'int': 6656} |
| `supervisorPssKb` | {'int': 6656} |
| `uaGovernorPssKb` | {'int': 6656} |
| `unrecognizedNodeProcesses` | {'int': 6656} |
| `unrecognizedNodePssKb` | {'int': 6656} |
| `webBotAuthPssKb` | {'int': 6656} |
| `windowRouterPssKb` | {'int': 6656} |
| `xfcePanelPssKb` | {'int': 6656} |
| `xvfbPssKb` | {'int': 6656} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1472} |
| `kind` | {'str': 1472} |
| `source` | {'str': 1472} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6656 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
