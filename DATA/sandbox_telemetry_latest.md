# sandbox_telemetry_parse — 2026-12-22 04:28:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7233737 lines=15686
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7059 |
| `process_role_sample` | 7059 |
| `store_fuse_start` | 1556 |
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
| `chromeBrowserPssKb` | {'int': 7059} |
| `chromeGpuPssKb` | {'int': 7059} |
| `chromeOtherPssKb` | {'int': 7059} |
| `chromeProcesses` | {'int': 7059} |
| `chromeProfiles` | {'int': 7059} |
| `chromeRendererMaxPssKb` | {'int': 7059} |
| `chromeRendererPssKb` | {'int': 7059} |
| `chromeRenderers` | {'int': 7059} |
| `chromeTabs` | {'int': 7059} |
| `chromeTabsProbedProfiles` | {'int': 7059} |
| `chromeUtilityPssKb` | {'int': 7059} |
| `desktopPssKb` | {'int': 7059} |
| `hostPssKb` | {'int': 7059} |
| `kind` | {'str': 7059} |
| `memAvailableKb` | {'int': 7059} |
| `memTotalKb` | {'int': 7059} |
| `otherPssKb` | {'int': 7059} |
| `processes` | {'int': 7059} |
| `pssFallbackProcesses` | {'int': 7059} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7059} |
| `boundedLogPssKb` | {'int': 7059} |
| `boxNodeOtherPssKb` | {'int': 7059} |
| `cookiePersistPssKb` | {'int': 7059} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7059} |
| `execDaemonWindowProcesses` | {'int': 7059} |
| `execDaemonWindowPssKb` | {'int': 7059} |
| `kind` | {'str': 7059} |
| `playwrightServerPssKb` | {'int': 7059} |
| `playwrightWorkerPssKb` | {'int': 7059} |
| `sandHostPssKb` | {'int': 7059} |
| `sessionSyncPssKb` | {'int': 7059} |
| `supervisorPssKb` | {'int': 7059} |
| `uaGovernorPssKb` | {'int': 7059} |
| `unrecognizedNodeProcesses` | {'int': 7059} |
| `unrecognizedNodePssKb` | {'int': 7059} |
| `webBotAuthPssKb` | {'int': 7059} |
| `windowRouterPssKb` | {'int': 7059} |
| `xfcePanelPssKb` | {'int': 7059} |
| `xvfbPssKb` | {'int': 7059} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1556} |
| `kind` | {'str': 1556} |
| `source` | {'str': 1556} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7059 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
