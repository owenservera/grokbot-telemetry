# sandbox_telemetry_parse — 2026-12-22 21:10:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7908476 lines=17157
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7715 |
| `process_role_sample` | 7715 |
| `store_fuse_start` | 1715 |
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
| `chromeBrowserPssKb` | {'int': 7715} |
| `chromeGpuPssKb` | {'int': 7715} |
| `chromeOtherPssKb` | {'int': 7715} |
| `chromeProcesses` | {'int': 7715} |
| `chromeProfiles` | {'int': 7715} |
| `chromeRendererMaxPssKb` | {'int': 7715} |
| `chromeRendererPssKb` | {'int': 7715} |
| `chromeRenderers` | {'int': 7715} |
| `chromeTabs` | {'int': 7715} |
| `chromeTabsProbedProfiles` | {'int': 7715} |
| `chromeUtilityPssKb` | {'int': 7715} |
| `desktopPssKb` | {'int': 7715} |
| `hostPssKb` | {'int': 7715} |
| `kind` | {'str': 7715} |
| `memAvailableKb` | {'int': 7715} |
| `memTotalKb` | {'int': 7715} |
| `otherPssKb` | {'int': 7715} |
| `processes` | {'int': 7715} |
| `pssFallbackProcesses` | {'int': 7715} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7715} |
| `boundedLogPssKb` | {'int': 7715} |
| `boxNodeOtherPssKb` | {'int': 7715} |
| `cookiePersistPssKb` | {'int': 7715} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7715} |
| `execDaemonWindowProcesses` | {'int': 7715} |
| `execDaemonWindowPssKb` | {'int': 7715} |
| `kind` | {'str': 7715} |
| `playwrightServerPssKb` | {'int': 7715} |
| `playwrightWorkerPssKb` | {'int': 7715} |
| `sandHostPssKb` | {'int': 7715} |
| `sessionSyncPssKb` | {'int': 7715} |
| `supervisorPssKb` | {'int': 7715} |
| `uaGovernorPssKb` | {'int': 7715} |
| `unrecognizedNodeProcesses` | {'int': 7715} |
| `unrecognizedNodePssKb` | {'int': 7715} |
| `webBotAuthPssKb` | {'int': 7715} |
| `windowRouterPssKb` | {'int': 7715} |
| `xfcePanelPssKb` | {'int': 7715} |
| `xvfbPssKb` | {'int': 7715} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1715} |
| `kind` | {'str': 1715} |
| `source` | {'str': 1715} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7715 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
