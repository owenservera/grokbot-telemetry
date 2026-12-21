# sandbox_telemetry_parse — 2026-12-21 21:14:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6924996 lines=15015
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6757 |
| `process_role_sample` | 6757 |
| `store_fuse_start` | 1489 |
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
| `chromeBrowserPssKb` | {'int': 6757} |
| `chromeGpuPssKb` | {'int': 6757} |
| `chromeOtherPssKb` | {'int': 6757} |
| `chromeProcesses` | {'int': 6757} |
| `chromeProfiles` | {'int': 6757} |
| `chromeRendererMaxPssKb` | {'int': 6757} |
| `chromeRendererPssKb` | {'int': 6757} |
| `chromeRenderers` | {'int': 6757} |
| `chromeTabs` | {'int': 6757} |
| `chromeTabsProbedProfiles` | {'int': 6757} |
| `chromeUtilityPssKb` | {'int': 6757} |
| `desktopPssKb` | {'int': 6757} |
| `hostPssKb` | {'int': 6757} |
| `kind` | {'str': 6757} |
| `memAvailableKb` | {'int': 6757} |
| `memTotalKb` | {'int': 6757} |
| `otherPssKb` | {'int': 6757} |
| `processes` | {'int': 6757} |
| `pssFallbackProcesses` | {'int': 6757} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6757} |
| `boundedLogPssKb` | {'int': 6757} |
| `boxNodeOtherPssKb` | {'int': 6757} |
| `cookiePersistPssKb` | {'int': 6757} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6757} |
| `execDaemonWindowProcesses` | {'int': 6757} |
| `execDaemonWindowPssKb` | {'int': 6757} |
| `kind` | {'str': 6757} |
| `playwrightServerPssKb` | {'int': 6757} |
| `playwrightWorkerPssKb` | {'int': 6757} |
| `sandHostPssKb` | {'int': 6757} |
| `sessionSyncPssKb` | {'int': 6757} |
| `supervisorPssKb` | {'int': 6757} |
| `uaGovernorPssKb` | {'int': 6757} |
| `unrecognizedNodeProcesses` | {'int': 6757} |
| `unrecognizedNodePssKb` | {'int': 6757} |
| `webBotAuthPssKb` | {'int': 6757} |
| `windowRouterPssKb` | {'int': 6757} |
| `xfcePanelPssKb` | {'int': 6757} |
| `xvfbPssKb` | {'int': 6757} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1489} |
| `kind` | {'str': 1489} |
| `source` | {'str': 1489} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6757 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
