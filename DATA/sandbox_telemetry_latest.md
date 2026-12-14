# sandbox_telemetry_parse — 2026-12-14 20:42:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1908384 lines=4208
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1863 |
| `process_role_sample` | 1863 |
| `store_fuse_start` | 474 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1863} |
| `chromeGpuPssKb` | {'int': 1863} |
| `chromeOtherPssKb` | {'int': 1863} |
| `chromeProcesses` | {'int': 1863} |
| `chromeProfiles` | {'int': 1863} |
| `chromeRendererMaxPssKb` | {'int': 1863} |
| `chromeRendererPssKb` | {'int': 1863} |
| `chromeRenderers` | {'int': 1863} |
| `chromeTabs` | {'int': 1863} |
| `chromeTabsProbedProfiles` | {'int': 1863} |
| `chromeUtilityPssKb` | {'int': 1863} |
| `desktopPssKb` | {'int': 1863} |
| `hostPssKb` | {'int': 1863} |
| `kind` | {'str': 1863} |
| `memAvailableKb` | {'int': 1863} |
| `memTotalKb` | {'int': 1863} |
| `otherPssKb` | {'int': 1863} |
| `processes` | {'int': 1863} |
| `pssFallbackProcesses` | {'int': 1863} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1863} |
| `boundedLogPssKb` | {'int': 1863} |
| `boxNodeOtherPssKb` | {'int': 1863} |
| `cookiePersistPssKb` | {'int': 1863} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1863} |
| `execDaemonWindowProcesses` | {'int': 1863} |
| `execDaemonWindowPssKb` | {'int': 1863} |
| `kind` | {'str': 1863} |
| `playwrightServerPssKb` | {'int': 1863} |
| `playwrightWorkerPssKb` | {'int': 1863} |
| `sandHostPssKb` | {'int': 1863} |
| `sessionSyncPssKb` | {'int': 1863} |
| `supervisorPssKb` | {'int': 1863} |
| `uaGovernorPssKb` | {'int': 1863} |
| `unrecognizedNodeProcesses` | {'int': 1863} |
| `unrecognizedNodePssKb` | {'int': 1863} |
| `webBotAuthPssKb` | {'int': 1863} |
| `windowRouterPssKb` | {'int': 1863} |
| `xfcePanelPssKb` | {'int': 1863} |
| `xvfbPssKb` | {'int': 1863} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 474} |
| `kind` | {'str': 474} |
| `source` | {'str': 474} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1863 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
