# sandbox_telemetry_parse — 2026-12-15 11:17:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2533815 lines=5562
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2472 |
| `process_role_sample` | 2472 |
| `store_fuse_start` | 610 |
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
| `chromeBrowserPssKb` | {'int': 2472} |
| `chromeGpuPssKb` | {'int': 2472} |
| `chromeOtherPssKb` | {'int': 2472} |
| `chromeProcesses` | {'int': 2472} |
| `chromeProfiles` | {'int': 2472} |
| `chromeRendererMaxPssKb` | {'int': 2472} |
| `chromeRendererPssKb` | {'int': 2472} |
| `chromeRenderers` | {'int': 2472} |
| `chromeTabs` | {'int': 2472} |
| `chromeTabsProbedProfiles` | {'int': 2472} |
| `chromeUtilityPssKb` | {'int': 2472} |
| `desktopPssKb` | {'int': 2472} |
| `hostPssKb` | {'int': 2472} |
| `kind` | {'str': 2472} |
| `memAvailableKb` | {'int': 2472} |
| `memTotalKb` | {'int': 2472} |
| `otherPssKb` | {'int': 2472} |
| `processes` | {'int': 2472} |
| `pssFallbackProcesses` | {'int': 2472} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2472} |
| `boundedLogPssKb` | {'int': 2472} |
| `boxNodeOtherPssKb` | {'int': 2472} |
| `cookiePersistPssKb` | {'int': 2472} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2472} |
| `execDaemonWindowProcesses` | {'int': 2472} |
| `execDaemonWindowPssKb` | {'int': 2472} |
| `kind` | {'str': 2472} |
| `playwrightServerPssKb` | {'int': 2472} |
| `playwrightWorkerPssKb` | {'int': 2472} |
| `sandHostPssKb` | {'int': 2472} |
| `sessionSyncPssKb` | {'int': 2472} |
| `supervisorPssKb` | {'int': 2472} |
| `uaGovernorPssKb` | {'int': 2472} |
| `unrecognizedNodeProcesses` | {'int': 2472} |
| `unrecognizedNodePssKb` | {'int': 2472} |
| `webBotAuthPssKb` | {'int': 2472} |
| `windowRouterPssKb` | {'int': 2472} |
| `xfcePanelPssKb` | {'int': 2472} |
| `xvfbPssKb` | {'int': 2472} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 610} |
| `kind` | {'str': 610} |
| `source` | {'str': 610} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2472 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
