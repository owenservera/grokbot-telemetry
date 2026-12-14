# sandbox_telemetry_parse — 2026-12-14 14:52:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1659678 lines=3669
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1621 |
| `process_role_sample` | 1621 |
| `store_fuse_start` | 419 |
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
| `chromeBrowserPssKb` | {'int': 1621} |
| `chromeGpuPssKb` | {'int': 1621} |
| `chromeOtherPssKb` | {'int': 1621} |
| `chromeProcesses` | {'int': 1621} |
| `chromeProfiles` | {'int': 1621} |
| `chromeRendererMaxPssKb` | {'int': 1621} |
| `chromeRendererPssKb` | {'int': 1621} |
| `chromeRenderers` | {'int': 1621} |
| `chromeTabs` | {'int': 1621} |
| `chromeTabsProbedProfiles` | {'int': 1621} |
| `chromeUtilityPssKb` | {'int': 1621} |
| `desktopPssKb` | {'int': 1621} |
| `hostPssKb` | {'int': 1621} |
| `kind` | {'str': 1621} |
| `memAvailableKb` | {'int': 1621} |
| `memTotalKb` | {'int': 1621} |
| `otherPssKb` | {'int': 1621} |
| `processes` | {'int': 1621} |
| `pssFallbackProcesses` | {'int': 1621} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1621} |
| `boundedLogPssKb` | {'int': 1621} |
| `boxNodeOtherPssKb` | {'int': 1621} |
| `cookiePersistPssKb` | {'int': 1621} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1621} |
| `execDaemonWindowProcesses` | {'int': 1621} |
| `execDaemonWindowPssKb` | {'int': 1621} |
| `kind` | {'str': 1621} |
| `playwrightServerPssKb` | {'int': 1621} |
| `playwrightWorkerPssKb` | {'int': 1621} |
| `sandHostPssKb` | {'int': 1621} |
| `sessionSyncPssKb` | {'int': 1621} |
| `supervisorPssKb` | {'int': 1621} |
| `uaGovernorPssKb` | {'int': 1621} |
| `unrecognizedNodeProcesses` | {'int': 1621} |
| `unrecognizedNodePssKb` | {'int': 1621} |
| `webBotAuthPssKb` | {'int': 1621} |
| `windowRouterPssKb` | {'int': 1621} |
| `xfcePanelPssKb` | {'int': 1621} |
| `xvfbPssKb` | {'int': 1621} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 419} |
| `kind` | {'str': 419} |
| `source` | {'str': 419} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1621 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
