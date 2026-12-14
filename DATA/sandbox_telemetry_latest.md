# sandbox_telemetry_parse — 2026-12-14 15:28:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1690307 lines=3733
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1651 |
| `process_role_sample` | 1651 |
| `store_fuse_start` | 423 |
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
| `chromeBrowserPssKb` | {'int': 1651} |
| `chromeGpuPssKb` | {'int': 1651} |
| `chromeOtherPssKb` | {'int': 1651} |
| `chromeProcesses` | {'int': 1651} |
| `chromeProfiles` | {'int': 1651} |
| `chromeRendererMaxPssKb` | {'int': 1651} |
| `chromeRendererPssKb` | {'int': 1651} |
| `chromeRenderers` | {'int': 1651} |
| `chromeTabs` | {'int': 1651} |
| `chromeTabsProbedProfiles` | {'int': 1651} |
| `chromeUtilityPssKb` | {'int': 1651} |
| `desktopPssKb` | {'int': 1651} |
| `hostPssKb` | {'int': 1651} |
| `kind` | {'str': 1651} |
| `memAvailableKb` | {'int': 1651} |
| `memTotalKb` | {'int': 1651} |
| `otherPssKb` | {'int': 1651} |
| `processes` | {'int': 1651} |
| `pssFallbackProcesses` | {'int': 1651} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1651} |
| `boundedLogPssKb` | {'int': 1651} |
| `boxNodeOtherPssKb` | {'int': 1651} |
| `cookiePersistPssKb` | {'int': 1651} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1651} |
| `execDaemonWindowProcesses` | {'int': 1651} |
| `execDaemonWindowPssKb` | {'int': 1651} |
| `kind` | {'str': 1651} |
| `playwrightServerPssKb` | {'int': 1651} |
| `playwrightWorkerPssKb` | {'int': 1651} |
| `sandHostPssKb` | {'int': 1651} |
| `sessionSyncPssKb` | {'int': 1651} |
| `supervisorPssKb` | {'int': 1651} |
| `uaGovernorPssKb` | {'int': 1651} |
| `unrecognizedNodeProcesses` | {'int': 1651} |
| `unrecognizedNodePssKb` | {'int': 1651} |
| `webBotAuthPssKb` | {'int': 1651} |
| `windowRouterPssKb` | {'int': 1651} |
| `xfcePanelPssKb` | {'int': 1651} |
| `xvfbPssKb` | {'int': 1651} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 423} |
| `kind` | {'str': 423} |
| `source` | {'str': 423} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1651 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
