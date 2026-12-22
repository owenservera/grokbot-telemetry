# sandbox_telemetry_parse — 2026-12-22 01:56:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7123401 lines=15447
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6951 |
| `process_role_sample` | 6951 |
| `store_fuse_start` | 1533 |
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
| `chromeBrowserPssKb` | {'int': 6951} |
| `chromeGpuPssKb` | {'int': 6951} |
| `chromeOtherPssKb` | {'int': 6951} |
| `chromeProcesses` | {'int': 6951} |
| `chromeProfiles` | {'int': 6951} |
| `chromeRendererMaxPssKb` | {'int': 6951} |
| `chromeRendererPssKb` | {'int': 6951} |
| `chromeRenderers` | {'int': 6951} |
| `chromeTabs` | {'int': 6951} |
| `chromeTabsProbedProfiles` | {'int': 6951} |
| `chromeUtilityPssKb` | {'int': 6951} |
| `desktopPssKb` | {'int': 6951} |
| `hostPssKb` | {'int': 6951} |
| `kind` | {'str': 6951} |
| `memAvailableKb` | {'int': 6951} |
| `memTotalKb` | {'int': 6951} |
| `otherPssKb` | {'int': 6951} |
| `processes` | {'int': 6951} |
| `pssFallbackProcesses` | {'int': 6951} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6951} |
| `boundedLogPssKb` | {'int': 6951} |
| `boxNodeOtherPssKb` | {'int': 6951} |
| `cookiePersistPssKb` | {'int': 6951} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6951} |
| `execDaemonWindowProcesses` | {'int': 6951} |
| `execDaemonWindowPssKb` | {'int': 6951} |
| `kind` | {'str': 6951} |
| `playwrightServerPssKb` | {'int': 6951} |
| `playwrightWorkerPssKb` | {'int': 6951} |
| `sandHostPssKb` | {'int': 6951} |
| `sessionSyncPssKb` | {'int': 6951} |
| `supervisorPssKb` | {'int': 6951} |
| `uaGovernorPssKb` | {'int': 6951} |
| `unrecognizedNodeProcesses` | {'int': 6951} |
| `unrecognizedNodePssKb` | {'int': 6951} |
| `webBotAuthPssKb` | {'int': 6951} |
| `windowRouterPssKb` | {'int': 6951} |
| `xfcePanelPssKb` | {'int': 6951} |
| `xvfbPssKb` | {'int': 6951} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1533} |
| `kind` | {'str': 1533} |
| `source` | {'str': 1533} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6951 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
