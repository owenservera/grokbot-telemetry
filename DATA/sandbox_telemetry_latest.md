# sandbox_telemetry_parse — 2026-12-22 11:06:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7496790 lines=16261
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7315 |
| `process_role_sample` | 7315 |
| `store_fuse_start` | 1619 |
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
| `chromeBrowserPssKb` | {'int': 7315} |
| `chromeGpuPssKb` | {'int': 7315} |
| `chromeOtherPssKb` | {'int': 7315} |
| `chromeProcesses` | {'int': 7315} |
| `chromeProfiles` | {'int': 7315} |
| `chromeRendererMaxPssKb` | {'int': 7315} |
| `chromeRendererPssKb` | {'int': 7315} |
| `chromeRenderers` | {'int': 7315} |
| `chromeTabs` | {'int': 7315} |
| `chromeTabsProbedProfiles` | {'int': 7315} |
| `chromeUtilityPssKb` | {'int': 7315} |
| `desktopPssKb` | {'int': 7315} |
| `hostPssKb` | {'int': 7315} |
| `kind` | {'str': 7315} |
| `memAvailableKb` | {'int': 7315} |
| `memTotalKb` | {'int': 7315} |
| `otherPssKb` | {'int': 7315} |
| `processes` | {'int': 7315} |
| `pssFallbackProcesses` | {'int': 7315} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7315} |
| `boundedLogPssKb` | {'int': 7315} |
| `boxNodeOtherPssKb` | {'int': 7315} |
| `cookiePersistPssKb` | {'int': 7315} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7315} |
| `execDaemonWindowProcesses` | {'int': 7315} |
| `execDaemonWindowPssKb` | {'int': 7315} |
| `kind` | {'str': 7315} |
| `playwrightServerPssKb` | {'int': 7315} |
| `playwrightWorkerPssKb` | {'int': 7315} |
| `sandHostPssKb` | {'int': 7315} |
| `sessionSyncPssKb` | {'int': 7315} |
| `supervisorPssKb` | {'int': 7315} |
| `uaGovernorPssKb` | {'int': 7315} |
| `unrecognizedNodeProcesses` | {'int': 7315} |
| `unrecognizedNodePssKb` | {'int': 7315} |
| `webBotAuthPssKb` | {'int': 7315} |
| `windowRouterPssKb` | {'int': 7315} |
| `xfcePanelPssKb` | {'int': 7315} |
| `xvfbPssKb` | {'int': 7315} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1619} |
| `kind` | {'str': 1619} |
| `source` | {'str': 1619} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7315 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
