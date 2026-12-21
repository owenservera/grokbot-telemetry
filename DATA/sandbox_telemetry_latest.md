# sandbox_telemetry_parse — 2026-12-21 14:39:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6636316 lines=14398
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6474 |
| `process_role_sample` | 6474 |
| `store_fuse_start` | 1438 |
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
| `chromeBrowserPssKb` | {'int': 6474} |
| `chromeGpuPssKb` | {'int': 6474} |
| `chromeOtherPssKb` | {'int': 6474} |
| `chromeProcesses` | {'int': 6474} |
| `chromeProfiles` | {'int': 6474} |
| `chromeRendererMaxPssKb` | {'int': 6474} |
| `chromeRendererPssKb` | {'int': 6474} |
| `chromeRenderers` | {'int': 6474} |
| `chromeTabs` | {'int': 6474} |
| `chromeTabsProbedProfiles` | {'int': 6474} |
| `chromeUtilityPssKb` | {'int': 6474} |
| `desktopPssKb` | {'int': 6474} |
| `hostPssKb` | {'int': 6474} |
| `kind` | {'str': 6474} |
| `memAvailableKb` | {'int': 6474} |
| `memTotalKb` | {'int': 6474} |
| `otherPssKb` | {'int': 6474} |
| `processes` | {'int': 6474} |
| `pssFallbackProcesses` | {'int': 6474} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6474} |
| `boundedLogPssKb` | {'int': 6474} |
| `boxNodeOtherPssKb` | {'int': 6474} |
| `cookiePersistPssKb` | {'int': 6474} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6474} |
| `execDaemonWindowProcesses` | {'int': 6474} |
| `execDaemonWindowPssKb` | {'int': 6474} |
| `kind` | {'str': 6474} |
| `playwrightServerPssKb` | {'int': 6474} |
| `playwrightWorkerPssKb` | {'int': 6474} |
| `sandHostPssKb` | {'int': 6474} |
| `sessionSyncPssKb` | {'int': 6474} |
| `supervisorPssKb` | {'int': 6474} |
| `uaGovernorPssKb` | {'int': 6474} |
| `unrecognizedNodeProcesses` | {'int': 6474} |
| `unrecognizedNodePssKb` | {'int': 6474} |
| `webBotAuthPssKb` | {'int': 6474} |
| `windowRouterPssKb` | {'int': 6474} |
| `xfcePanelPssKb` | {'int': 6474} |
| `xvfbPssKb` | {'int': 6474} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1438} |
| `kind` | {'str': 1438} |
| `source` | {'str': 1438} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6474 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
