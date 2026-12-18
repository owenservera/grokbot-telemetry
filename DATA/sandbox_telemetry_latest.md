# sandbox_telemetry_parse — 2026-12-18 20:29:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6118035 lines=13277
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5967 |
| `process_role_sample` | 5967 |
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
| `chromeBrowserPssKb` | {'int': 5967} |
| `chromeGpuPssKb` | {'int': 5967} |
| `chromeOtherPssKb` | {'int': 5967} |
| `chromeProcesses` | {'int': 5967} |
| `chromeProfiles` | {'int': 5967} |
| `chromeRendererMaxPssKb` | {'int': 5967} |
| `chromeRendererPssKb` | {'int': 5967} |
| `chromeRenderers` | {'int': 5967} |
| `chromeTabs` | {'int': 5967} |
| `chromeTabsProbedProfiles` | {'int': 5967} |
| `chromeUtilityPssKb` | {'int': 5967} |
| `desktopPssKb` | {'int': 5967} |
| `hostPssKb` | {'int': 5967} |
| `kind` | {'str': 5967} |
| `memAvailableKb` | {'int': 5967} |
| `memTotalKb` | {'int': 5967} |
| `otherPssKb` | {'int': 5967} |
| `processes` | {'int': 5967} |
| `pssFallbackProcesses` | {'int': 5967} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5967} |
| `boundedLogPssKb` | {'int': 5967} |
| `boxNodeOtherPssKb` | {'int': 5967} |
| `cookiePersistPssKb` | {'int': 5967} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5967} |
| `execDaemonWindowProcesses` | {'int': 5967} |
| `execDaemonWindowPssKb` | {'int': 5967} |
| `kind` | {'str': 5967} |
| `playwrightServerPssKb` | {'int': 5967} |
| `playwrightWorkerPssKb` | {'int': 5967} |
| `sandHostPssKb` | {'int': 5967} |
| `sessionSyncPssKb` | {'int': 5967} |
| `supervisorPssKb` | {'int': 5967} |
| `uaGovernorPssKb` | {'int': 5967} |
| `unrecognizedNodeProcesses` | {'int': 5967} |
| `unrecognizedNodePssKb` | {'int': 5967} |
| `webBotAuthPssKb` | {'int': 5967} |
| `windowRouterPssKb` | {'int': 5967} |
| `xfcePanelPssKb` | {'int': 5967} |
| `xvfbPssKb` | {'int': 5967} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1333} |
| `kind` | {'str': 1333} |
| `source` | {'str': 1333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5967 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
