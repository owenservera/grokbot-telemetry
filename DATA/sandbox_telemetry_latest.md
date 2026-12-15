# sandbox_telemetry_parse — 2026-12-15 08:45:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2425800 lines=5326
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2367 |
| `process_role_sample` | 2367 |
| `store_fuse_start` | 584 |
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
| `chromeBrowserPssKb` | {'int': 2367} |
| `chromeGpuPssKb` | {'int': 2367} |
| `chromeOtherPssKb` | {'int': 2367} |
| `chromeProcesses` | {'int': 2367} |
| `chromeProfiles` | {'int': 2367} |
| `chromeRendererMaxPssKb` | {'int': 2367} |
| `chromeRendererPssKb` | {'int': 2367} |
| `chromeRenderers` | {'int': 2367} |
| `chromeTabs` | {'int': 2367} |
| `chromeTabsProbedProfiles` | {'int': 2367} |
| `chromeUtilityPssKb` | {'int': 2367} |
| `desktopPssKb` | {'int': 2367} |
| `hostPssKb` | {'int': 2367} |
| `kind` | {'str': 2367} |
| `memAvailableKb` | {'int': 2367} |
| `memTotalKb` | {'int': 2367} |
| `otherPssKb` | {'int': 2367} |
| `processes` | {'int': 2367} |
| `pssFallbackProcesses` | {'int': 2367} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2367} |
| `boundedLogPssKb` | {'int': 2367} |
| `boxNodeOtherPssKb` | {'int': 2367} |
| `cookiePersistPssKb` | {'int': 2367} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2367} |
| `execDaemonWindowProcesses` | {'int': 2367} |
| `execDaemonWindowPssKb` | {'int': 2367} |
| `kind` | {'str': 2367} |
| `playwrightServerPssKb` | {'int': 2367} |
| `playwrightWorkerPssKb` | {'int': 2367} |
| `sandHostPssKb` | {'int': 2367} |
| `sessionSyncPssKb` | {'int': 2367} |
| `supervisorPssKb` | {'int': 2367} |
| `uaGovernorPssKb` | {'int': 2367} |
| `unrecognizedNodeProcesses` | {'int': 2367} |
| `unrecognizedNodePssKb` | {'int': 2367} |
| `webBotAuthPssKb` | {'int': 2367} |
| `windowRouterPssKb` | {'int': 2367} |
| `xfcePanelPssKb` | {'int': 2367} |
| `xvfbPssKb` | {'int': 2367} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 584} |
| `kind` | {'str': 584} |
| `source` | {'str': 584} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2367 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
