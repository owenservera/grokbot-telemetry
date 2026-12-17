# sandbox_telemetry_parse — 2026-12-17 12:39:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4744571 lines=10306
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4626 |
| `process_role_sample` | 4626 |
| `store_fuse_start` | 1044 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4626} |
| `chromeGpuPssKb` | {'int': 4626} |
| `chromeOtherPssKb` | {'int': 4626} |
| `chromeProcesses` | {'int': 4626} |
| `chromeProfiles` | {'int': 4626} |
| `chromeRendererMaxPssKb` | {'int': 4626} |
| `chromeRendererPssKb` | {'int': 4626} |
| `chromeRenderers` | {'int': 4626} |
| `chromeTabs` | {'int': 4626} |
| `chromeTabsProbedProfiles` | {'int': 4626} |
| `chromeUtilityPssKb` | {'int': 4626} |
| `desktopPssKb` | {'int': 4626} |
| `hostPssKb` | {'int': 4626} |
| `kind` | {'str': 4626} |
| `memAvailableKb` | {'int': 4626} |
| `memTotalKb` | {'int': 4626} |
| `otherPssKb` | {'int': 4626} |
| `processes` | {'int': 4626} |
| `pssFallbackProcesses` | {'int': 4626} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4626} |
| `boundedLogPssKb` | {'int': 4626} |
| `boxNodeOtherPssKb` | {'int': 4626} |
| `cookiePersistPssKb` | {'int': 4626} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4626} |
| `execDaemonWindowProcesses` | {'int': 4626} |
| `execDaemonWindowPssKb` | {'int': 4626} |
| `kind` | {'str': 4626} |
| `playwrightServerPssKb` | {'int': 4626} |
| `playwrightWorkerPssKb` | {'int': 4626} |
| `sandHostPssKb` | {'int': 4626} |
| `sessionSyncPssKb` | {'int': 4626} |
| `supervisorPssKb` | {'int': 4626} |
| `uaGovernorPssKb` | {'int': 4626} |
| `unrecognizedNodeProcesses` | {'int': 4626} |
| `unrecognizedNodePssKb` | {'int': 4626} |
| `webBotAuthPssKb` | {'int': 4626} |
| `windowRouterPssKb` | {'int': 4626} |
| `xfcePanelPssKb` | {'int': 4626} |
| `xvfbPssKb` | {'int': 4626} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1044} |
| `kind` | {'str': 1044} |
| `source` | {'str': 1044} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4626 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
