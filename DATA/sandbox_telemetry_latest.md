# sandbox_telemetry_parse — 2026-12-18 10:39:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5726287 lines=12415
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5585 |
| `process_role_sample` | 5585 |
| `store_fuse_start` | 1235 |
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
| `chromeBrowserPssKb` | {'int': 5585} |
| `chromeGpuPssKb` | {'int': 5585} |
| `chromeOtherPssKb` | {'int': 5585} |
| `chromeProcesses` | {'int': 5585} |
| `chromeProfiles` | {'int': 5585} |
| `chromeRendererMaxPssKb` | {'int': 5585} |
| `chromeRendererPssKb` | {'int': 5585} |
| `chromeRenderers` | {'int': 5585} |
| `chromeTabs` | {'int': 5585} |
| `chromeTabsProbedProfiles` | {'int': 5585} |
| `chromeUtilityPssKb` | {'int': 5585} |
| `desktopPssKb` | {'int': 5585} |
| `hostPssKb` | {'int': 5585} |
| `kind` | {'str': 5585} |
| `memAvailableKb` | {'int': 5585} |
| `memTotalKb` | {'int': 5585} |
| `otherPssKb` | {'int': 5585} |
| `processes` | {'int': 5585} |
| `pssFallbackProcesses` | {'int': 5585} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5585} |
| `boundedLogPssKb` | {'int': 5585} |
| `boxNodeOtherPssKb` | {'int': 5585} |
| `cookiePersistPssKb` | {'int': 5585} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5585} |
| `execDaemonWindowProcesses` | {'int': 5585} |
| `execDaemonWindowPssKb` | {'int': 5585} |
| `kind` | {'str': 5585} |
| `playwrightServerPssKb` | {'int': 5585} |
| `playwrightWorkerPssKb` | {'int': 5585} |
| `sandHostPssKb` | {'int': 5585} |
| `sessionSyncPssKb` | {'int': 5585} |
| `supervisorPssKb` | {'int': 5585} |
| `uaGovernorPssKb` | {'int': 5585} |
| `unrecognizedNodeProcesses` | {'int': 5585} |
| `unrecognizedNodePssKb` | {'int': 5585} |
| `webBotAuthPssKb` | {'int': 5585} |
| `windowRouterPssKb` | {'int': 5585} |
| `xfcePanelPssKb` | {'int': 5585} |
| `xvfbPssKb` | {'int': 5585} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1235} |
| `kind` | {'str': 1235} |
| `source` | {'str': 1235} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5585 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
