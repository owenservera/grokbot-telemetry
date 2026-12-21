# sandbox_telemetry_parse — 2026-12-21 15:11:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6654948 lines=14440
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6492 |
| `process_role_sample` | 6492 |
| `store_fuse_start` | 1444 |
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
| `chromeBrowserPssKb` | {'int': 6492} |
| `chromeGpuPssKb` | {'int': 6492} |
| `chromeOtherPssKb` | {'int': 6492} |
| `chromeProcesses` | {'int': 6492} |
| `chromeProfiles` | {'int': 6492} |
| `chromeRendererMaxPssKb` | {'int': 6492} |
| `chromeRendererPssKb` | {'int': 6492} |
| `chromeRenderers` | {'int': 6492} |
| `chromeTabs` | {'int': 6492} |
| `chromeTabsProbedProfiles` | {'int': 6492} |
| `chromeUtilityPssKb` | {'int': 6492} |
| `desktopPssKb` | {'int': 6492} |
| `hostPssKb` | {'int': 6492} |
| `kind` | {'str': 6492} |
| `memAvailableKb` | {'int': 6492} |
| `memTotalKb` | {'int': 6492} |
| `otherPssKb` | {'int': 6492} |
| `processes` | {'int': 6492} |
| `pssFallbackProcesses` | {'int': 6492} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6492} |
| `boundedLogPssKb` | {'int': 6492} |
| `boxNodeOtherPssKb` | {'int': 6492} |
| `cookiePersistPssKb` | {'int': 6492} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6492} |
| `execDaemonWindowProcesses` | {'int': 6492} |
| `execDaemonWindowPssKb` | {'int': 6492} |
| `kind` | {'str': 6492} |
| `playwrightServerPssKb` | {'int': 6492} |
| `playwrightWorkerPssKb` | {'int': 6492} |
| `sandHostPssKb` | {'int': 6492} |
| `sessionSyncPssKb` | {'int': 6492} |
| `supervisorPssKb` | {'int': 6492} |
| `uaGovernorPssKb` | {'int': 6492} |
| `unrecognizedNodeProcesses` | {'int': 6492} |
| `unrecognizedNodePssKb` | {'int': 6492} |
| `webBotAuthPssKb` | {'int': 6492} |
| `windowRouterPssKb` | {'int': 6492} |
| `xfcePanelPssKb` | {'int': 6492} |
| `xvfbPssKb` | {'int': 6492} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1444} |
| `kind` | {'str': 1444} |
| `source` | {'str': 1444} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6492 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
