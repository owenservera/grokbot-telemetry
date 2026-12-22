# sandbox_telemetry_parse — 2026-12-22 23:13:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7982927 lines=17323
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7787 |
| `process_role_sample` | 7787 |
| `store_fuse_start` | 1737 |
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
| `chromeBrowserPssKb` | {'int': 7787} |
| `chromeGpuPssKb` | {'int': 7787} |
| `chromeOtherPssKb` | {'int': 7787} |
| `chromeProcesses` | {'int': 7787} |
| `chromeProfiles` | {'int': 7787} |
| `chromeRendererMaxPssKb` | {'int': 7787} |
| `chromeRendererPssKb` | {'int': 7787} |
| `chromeRenderers` | {'int': 7787} |
| `chromeTabs` | {'int': 7787} |
| `chromeTabsProbedProfiles` | {'int': 7787} |
| `chromeUtilityPssKb` | {'int': 7787} |
| `desktopPssKb` | {'int': 7787} |
| `hostPssKb` | {'int': 7787} |
| `kind` | {'str': 7787} |
| `memAvailableKb` | {'int': 7787} |
| `memTotalKb` | {'int': 7787} |
| `otherPssKb` | {'int': 7787} |
| `processes` | {'int': 7787} |
| `pssFallbackProcesses` | {'int': 7787} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7787} |
| `boundedLogPssKb` | {'int': 7787} |
| `boxNodeOtherPssKb` | {'int': 7787} |
| `cookiePersistPssKb` | {'int': 7787} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7787} |
| `execDaemonWindowProcesses` | {'int': 7787} |
| `execDaemonWindowPssKb` | {'int': 7787} |
| `kind` | {'str': 7787} |
| `playwrightServerPssKb` | {'int': 7787} |
| `playwrightWorkerPssKb` | {'int': 7787} |
| `sandHostPssKb` | {'int': 7787} |
| `sessionSyncPssKb` | {'int': 7787} |
| `supervisorPssKb` | {'int': 7787} |
| `uaGovernorPssKb` | {'int': 7787} |
| `unrecognizedNodeProcesses` | {'int': 7787} |
| `unrecognizedNodePssKb` | {'int': 7787} |
| `webBotAuthPssKb` | {'int': 7787} |
| `windowRouterPssKb` | {'int': 7787} |
| `xfcePanelPssKb` | {'int': 7787} |
| `xvfbPssKb` | {'int': 7787} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1737} |
| `kind` | {'str': 1737} |
| `source` | {'str': 1737} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7787 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
