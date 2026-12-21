# sandbox_telemetry_parse — 2026-12-21 20:35:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6893441 lines=14948
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6726 |
| `process_role_sample` | 6726 |
| `store_fuse_start` | 1484 |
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
| `chromeBrowserPssKb` | {'int': 6726} |
| `chromeGpuPssKb` | {'int': 6726} |
| `chromeOtherPssKb` | {'int': 6726} |
| `chromeProcesses` | {'int': 6726} |
| `chromeProfiles` | {'int': 6726} |
| `chromeRendererMaxPssKb` | {'int': 6726} |
| `chromeRendererPssKb` | {'int': 6726} |
| `chromeRenderers` | {'int': 6726} |
| `chromeTabs` | {'int': 6726} |
| `chromeTabsProbedProfiles` | {'int': 6726} |
| `chromeUtilityPssKb` | {'int': 6726} |
| `desktopPssKb` | {'int': 6726} |
| `hostPssKb` | {'int': 6726} |
| `kind` | {'str': 6726} |
| `memAvailableKb` | {'int': 6726} |
| `memTotalKb` | {'int': 6726} |
| `otherPssKb` | {'int': 6726} |
| `processes` | {'int': 6726} |
| `pssFallbackProcesses` | {'int': 6726} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6726} |
| `boundedLogPssKb` | {'int': 6726} |
| `boxNodeOtherPssKb` | {'int': 6726} |
| `cookiePersistPssKb` | {'int': 6726} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6726} |
| `execDaemonWindowProcesses` | {'int': 6726} |
| `execDaemonWindowPssKb` | {'int': 6726} |
| `kind` | {'str': 6726} |
| `playwrightServerPssKb` | {'int': 6726} |
| `playwrightWorkerPssKb` | {'int': 6726} |
| `sandHostPssKb` | {'int': 6726} |
| `sessionSyncPssKb` | {'int': 6726} |
| `supervisorPssKb` | {'int': 6726} |
| `uaGovernorPssKb` | {'int': 6726} |
| `unrecognizedNodeProcesses` | {'int': 6726} |
| `unrecognizedNodePssKb` | {'int': 6726} |
| `webBotAuthPssKb` | {'int': 6726} |
| `windowRouterPssKb` | {'int': 6726} |
| `xfcePanelPssKb` | {'int': 6726} |
| `xvfbPssKb` | {'int': 6726} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1484} |
| `kind` | {'str': 1484} |
| `source` | {'str': 1484} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6726 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
