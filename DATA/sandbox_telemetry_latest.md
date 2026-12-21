# sandbox_telemetry_parse — 2026-12-21 20:23:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6882301 lines=14925
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6715 |
| `process_role_sample` | 6715 |
| `store_fuse_start` | 1483 |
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
| `chromeBrowserPssKb` | {'int': 6715} |
| `chromeGpuPssKb` | {'int': 6715} |
| `chromeOtherPssKb` | {'int': 6715} |
| `chromeProcesses` | {'int': 6715} |
| `chromeProfiles` | {'int': 6715} |
| `chromeRendererMaxPssKb` | {'int': 6715} |
| `chromeRendererPssKb` | {'int': 6715} |
| `chromeRenderers` | {'int': 6715} |
| `chromeTabs` | {'int': 6715} |
| `chromeTabsProbedProfiles` | {'int': 6715} |
| `chromeUtilityPssKb` | {'int': 6715} |
| `desktopPssKb` | {'int': 6715} |
| `hostPssKb` | {'int': 6715} |
| `kind` | {'str': 6715} |
| `memAvailableKb` | {'int': 6715} |
| `memTotalKb` | {'int': 6715} |
| `otherPssKb` | {'int': 6715} |
| `processes` | {'int': 6715} |
| `pssFallbackProcesses` | {'int': 6715} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6715} |
| `boundedLogPssKb` | {'int': 6715} |
| `boxNodeOtherPssKb` | {'int': 6715} |
| `cookiePersistPssKb` | {'int': 6715} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6715} |
| `execDaemonWindowProcesses` | {'int': 6715} |
| `execDaemonWindowPssKb` | {'int': 6715} |
| `kind` | {'str': 6715} |
| `playwrightServerPssKb` | {'int': 6715} |
| `playwrightWorkerPssKb` | {'int': 6715} |
| `sandHostPssKb` | {'int': 6715} |
| `sessionSyncPssKb` | {'int': 6715} |
| `supervisorPssKb` | {'int': 6715} |
| `uaGovernorPssKb` | {'int': 6715} |
| `unrecognizedNodeProcesses` | {'int': 6715} |
| `unrecognizedNodePssKb` | {'int': 6715} |
| `webBotAuthPssKb` | {'int': 6715} |
| `windowRouterPssKb` | {'int': 6715} |
| `xfcePanelPssKb` | {'int': 6715} |
| `xvfbPssKb` | {'int': 6715} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1483} |
| `kind` | {'str': 1483} |
| `source` | {'str': 1483} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6715 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
