# sandbox_telemetry_parse — 2026-12-18 22:36:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6212926 lines=13481
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6060 |
| `process_role_sample` | 6060 |
| `store_fuse_start` | 1351 |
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
| `chromeBrowserPssKb` | {'int': 6060} |
| `chromeGpuPssKb` | {'int': 6060} |
| `chromeOtherPssKb` | {'int': 6060} |
| `chromeProcesses` | {'int': 6060} |
| `chromeProfiles` | {'int': 6060} |
| `chromeRendererMaxPssKb` | {'int': 6060} |
| `chromeRendererPssKb` | {'int': 6060} |
| `chromeRenderers` | {'int': 6060} |
| `chromeTabs` | {'int': 6060} |
| `chromeTabsProbedProfiles` | {'int': 6060} |
| `chromeUtilityPssKb` | {'int': 6060} |
| `desktopPssKb` | {'int': 6060} |
| `hostPssKb` | {'int': 6060} |
| `kind` | {'str': 6060} |
| `memAvailableKb` | {'int': 6060} |
| `memTotalKb` | {'int': 6060} |
| `otherPssKb` | {'int': 6060} |
| `processes` | {'int': 6060} |
| `pssFallbackProcesses` | {'int': 6060} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6060} |
| `boundedLogPssKb` | {'int': 6060} |
| `boxNodeOtherPssKb` | {'int': 6060} |
| `cookiePersistPssKb` | {'int': 6060} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6060} |
| `execDaemonWindowProcesses` | {'int': 6060} |
| `execDaemonWindowPssKb` | {'int': 6060} |
| `kind` | {'str': 6060} |
| `playwrightServerPssKb` | {'int': 6060} |
| `playwrightWorkerPssKb` | {'int': 6060} |
| `sandHostPssKb` | {'int': 6060} |
| `sessionSyncPssKb` | {'int': 6060} |
| `supervisorPssKb` | {'int': 6060} |
| `uaGovernorPssKb` | {'int': 6060} |
| `unrecognizedNodeProcesses` | {'int': 6060} |
| `unrecognizedNodePssKb` | {'int': 6060} |
| `webBotAuthPssKb` | {'int': 6060} |
| `windowRouterPssKb` | {'int': 6060} |
| `xfcePanelPssKb` | {'int': 6060} |
| `xvfbPssKb` | {'int': 6060} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1351} |
| `kind` | {'str': 1351} |
| `source` | {'str': 1351} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6060 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
