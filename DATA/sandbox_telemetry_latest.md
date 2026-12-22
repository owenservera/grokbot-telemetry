# sandbox_telemetry_parse — 2026-12-22 11:32:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7514360 lines=16300
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7332 |
| `process_role_sample` | 7332 |
| `store_fuse_start` | 1624 |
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
| `chromeBrowserPssKb` | {'int': 7332} |
| `chromeGpuPssKb` | {'int': 7332} |
| `chromeOtherPssKb` | {'int': 7332} |
| `chromeProcesses` | {'int': 7332} |
| `chromeProfiles` | {'int': 7332} |
| `chromeRendererMaxPssKb` | {'int': 7332} |
| `chromeRendererPssKb` | {'int': 7332} |
| `chromeRenderers` | {'int': 7332} |
| `chromeTabs` | {'int': 7332} |
| `chromeTabsProbedProfiles` | {'int': 7332} |
| `chromeUtilityPssKb` | {'int': 7332} |
| `desktopPssKb` | {'int': 7332} |
| `hostPssKb` | {'int': 7332} |
| `kind` | {'str': 7332} |
| `memAvailableKb` | {'int': 7332} |
| `memTotalKb` | {'int': 7332} |
| `otherPssKb` | {'int': 7332} |
| `processes` | {'int': 7332} |
| `pssFallbackProcesses` | {'int': 7332} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7332} |
| `boundedLogPssKb` | {'int': 7332} |
| `boxNodeOtherPssKb` | {'int': 7332} |
| `cookiePersistPssKb` | {'int': 7332} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7332} |
| `execDaemonWindowProcesses` | {'int': 7332} |
| `execDaemonWindowPssKb` | {'int': 7332} |
| `kind` | {'str': 7332} |
| `playwrightServerPssKb` | {'int': 7332} |
| `playwrightWorkerPssKb` | {'int': 7332} |
| `sandHostPssKb` | {'int': 7332} |
| `sessionSyncPssKb` | {'int': 7332} |
| `supervisorPssKb` | {'int': 7332} |
| `uaGovernorPssKb` | {'int': 7332} |
| `unrecognizedNodeProcesses` | {'int': 7332} |
| `unrecognizedNodePssKb` | {'int': 7332} |
| `webBotAuthPssKb` | {'int': 7332} |
| `windowRouterPssKb` | {'int': 7332} |
| `xfcePanelPssKb` | {'int': 7332} |
| `xvfbPssKb` | {'int': 7332} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1624} |
| `kind` | {'str': 1624} |
| `source` | {'str': 1624} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7332 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
