# sandbox_telemetry_parse — 2026-12-21 15:42:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6680246 lines=14492
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6517 |
| `process_role_sample` | 6517 |
| `store_fuse_start` | 1446 |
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
| `chromeBrowserPssKb` | {'int': 6517} |
| `chromeGpuPssKb` | {'int': 6517} |
| `chromeOtherPssKb` | {'int': 6517} |
| `chromeProcesses` | {'int': 6517} |
| `chromeProfiles` | {'int': 6517} |
| `chromeRendererMaxPssKb` | {'int': 6517} |
| `chromeRendererPssKb` | {'int': 6517} |
| `chromeRenderers` | {'int': 6517} |
| `chromeTabs` | {'int': 6517} |
| `chromeTabsProbedProfiles` | {'int': 6517} |
| `chromeUtilityPssKb` | {'int': 6517} |
| `desktopPssKb` | {'int': 6517} |
| `hostPssKb` | {'int': 6517} |
| `kind` | {'str': 6517} |
| `memAvailableKb` | {'int': 6517} |
| `memTotalKb` | {'int': 6517} |
| `otherPssKb` | {'int': 6517} |
| `processes` | {'int': 6517} |
| `pssFallbackProcesses` | {'int': 6517} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6517} |
| `boundedLogPssKb` | {'int': 6517} |
| `boxNodeOtherPssKb` | {'int': 6517} |
| `cookiePersistPssKb` | {'int': 6517} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6517} |
| `execDaemonWindowProcesses` | {'int': 6517} |
| `execDaemonWindowPssKb` | {'int': 6517} |
| `kind` | {'str': 6517} |
| `playwrightServerPssKb` | {'int': 6517} |
| `playwrightWorkerPssKb` | {'int': 6517} |
| `sandHostPssKb` | {'int': 6517} |
| `sessionSyncPssKb` | {'int': 6517} |
| `supervisorPssKb` | {'int': 6517} |
| `uaGovernorPssKb` | {'int': 6517} |
| `unrecognizedNodeProcesses` | {'int': 6517} |
| `unrecognizedNodePssKb` | {'int': 6517} |
| `webBotAuthPssKb` | {'int': 6517} |
| `windowRouterPssKb` | {'int': 6517} |
| `xfcePanelPssKb` | {'int': 6517} |
| `xvfbPssKb` | {'int': 6517} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1446} |
| `kind` | {'str': 1446} |
| `source` | {'str': 1446} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6517 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
