# sandbox_telemetry_parse — 2026-12-22 04:18:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7225542 lines=15668
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7051 |
| `process_role_sample` | 7051 |
| `store_fuse_start` | 1554 |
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
| `chromeBrowserPssKb` | {'int': 7051} |
| `chromeGpuPssKb` | {'int': 7051} |
| `chromeOtherPssKb` | {'int': 7051} |
| `chromeProcesses` | {'int': 7051} |
| `chromeProfiles` | {'int': 7051} |
| `chromeRendererMaxPssKb` | {'int': 7051} |
| `chromeRendererPssKb` | {'int': 7051} |
| `chromeRenderers` | {'int': 7051} |
| `chromeTabs` | {'int': 7051} |
| `chromeTabsProbedProfiles` | {'int': 7051} |
| `chromeUtilityPssKb` | {'int': 7051} |
| `desktopPssKb` | {'int': 7051} |
| `hostPssKb` | {'int': 7051} |
| `kind` | {'str': 7051} |
| `memAvailableKb` | {'int': 7051} |
| `memTotalKb` | {'int': 7051} |
| `otherPssKb` | {'int': 7051} |
| `processes` | {'int': 7051} |
| `pssFallbackProcesses` | {'int': 7051} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7051} |
| `boundedLogPssKb` | {'int': 7051} |
| `boxNodeOtherPssKb` | {'int': 7051} |
| `cookiePersistPssKb` | {'int': 7051} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7051} |
| `execDaemonWindowProcesses` | {'int': 7051} |
| `execDaemonWindowPssKb` | {'int': 7051} |
| `kind` | {'str': 7051} |
| `playwrightServerPssKb` | {'int': 7051} |
| `playwrightWorkerPssKb` | {'int': 7051} |
| `sandHostPssKb` | {'int': 7051} |
| `sessionSyncPssKb` | {'int': 7051} |
| `supervisorPssKb` | {'int': 7051} |
| `uaGovernorPssKb` | {'int': 7051} |
| `unrecognizedNodeProcesses` | {'int': 7051} |
| `unrecognizedNodePssKb` | {'int': 7051} |
| `webBotAuthPssKb` | {'int': 7051} |
| `windowRouterPssKb` | {'int': 7051} |
| `xfcePanelPssKb` | {'int': 7051} |
| `xvfbPssKb` | {'int': 7051} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1554} |
| `kind` | {'str': 1554} |
| `source` | {'str': 1554} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7051 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
