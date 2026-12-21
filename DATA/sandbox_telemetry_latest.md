# sandbox_telemetry_parse — 2026-12-22 00:21:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7059852 lines=15307
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6889 |
| `process_role_sample` | 6889 |
| `store_fuse_start` | 1517 |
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
| `chromeBrowserPssKb` | {'int': 6889} |
| `chromeGpuPssKb` | {'int': 6889} |
| `chromeOtherPssKb` | {'int': 6889} |
| `chromeProcesses` | {'int': 6889} |
| `chromeProfiles` | {'int': 6889} |
| `chromeRendererMaxPssKb` | {'int': 6889} |
| `chromeRendererPssKb` | {'int': 6889} |
| `chromeRenderers` | {'int': 6889} |
| `chromeTabs` | {'int': 6889} |
| `chromeTabsProbedProfiles` | {'int': 6889} |
| `chromeUtilityPssKb` | {'int': 6889} |
| `desktopPssKb` | {'int': 6889} |
| `hostPssKb` | {'int': 6889} |
| `kind` | {'str': 6889} |
| `memAvailableKb` | {'int': 6889} |
| `memTotalKb` | {'int': 6889} |
| `otherPssKb` | {'int': 6889} |
| `processes` | {'int': 6889} |
| `pssFallbackProcesses` | {'int': 6889} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6889} |
| `boundedLogPssKb` | {'int': 6889} |
| `boxNodeOtherPssKb` | {'int': 6889} |
| `cookiePersistPssKb` | {'int': 6889} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6889} |
| `execDaemonWindowProcesses` | {'int': 6889} |
| `execDaemonWindowPssKb` | {'int': 6889} |
| `kind` | {'str': 6889} |
| `playwrightServerPssKb` | {'int': 6889} |
| `playwrightWorkerPssKb` | {'int': 6889} |
| `sandHostPssKb` | {'int': 6889} |
| `sessionSyncPssKb` | {'int': 6889} |
| `supervisorPssKb` | {'int': 6889} |
| `uaGovernorPssKb` | {'int': 6889} |
| `unrecognizedNodeProcesses` | {'int': 6889} |
| `unrecognizedNodePssKb` | {'int': 6889} |
| `webBotAuthPssKb` | {'int': 6889} |
| `windowRouterPssKb` | {'int': 6889} |
| `xfcePanelPssKb` | {'int': 6889} |
| `xvfbPssKb` | {'int': 6889} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1517} |
| `kind` | {'str': 1517} |
| `source` | {'str': 1517} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6889 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
