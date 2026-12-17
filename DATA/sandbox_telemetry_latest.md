# sandbox_telemetry_parse — 2026-12-17 08:09:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4534505 lines=9859
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4421 |
| `process_role_sample` | 4421 |
| `store_fuse_start` | 1007 |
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
| `chromeBrowserPssKb` | {'int': 4421} |
| `chromeGpuPssKb` | {'int': 4421} |
| `chromeOtherPssKb` | {'int': 4421} |
| `chromeProcesses` | {'int': 4421} |
| `chromeProfiles` | {'int': 4421} |
| `chromeRendererMaxPssKb` | {'int': 4421} |
| `chromeRendererPssKb` | {'int': 4421} |
| `chromeRenderers` | {'int': 4421} |
| `chromeTabs` | {'int': 4421} |
| `chromeTabsProbedProfiles` | {'int': 4421} |
| `chromeUtilityPssKb` | {'int': 4421} |
| `desktopPssKb` | {'int': 4421} |
| `hostPssKb` | {'int': 4421} |
| `kind` | {'str': 4421} |
| `memAvailableKb` | {'int': 4421} |
| `memTotalKb` | {'int': 4421} |
| `otherPssKb` | {'int': 4421} |
| `processes` | {'int': 4421} |
| `pssFallbackProcesses` | {'int': 4421} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4421} |
| `boundedLogPssKb` | {'int': 4421} |
| `boxNodeOtherPssKb` | {'int': 4421} |
| `cookiePersistPssKb` | {'int': 4421} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4421} |
| `execDaemonWindowProcesses` | {'int': 4421} |
| `execDaemonWindowPssKb` | {'int': 4421} |
| `kind` | {'str': 4421} |
| `playwrightServerPssKb` | {'int': 4421} |
| `playwrightWorkerPssKb` | {'int': 4421} |
| `sandHostPssKb` | {'int': 4421} |
| `sessionSyncPssKb` | {'int': 4421} |
| `supervisorPssKb` | {'int': 4421} |
| `uaGovernorPssKb` | {'int': 4421} |
| `unrecognizedNodeProcesses` | {'int': 4421} |
| `unrecognizedNodePssKb` | {'int': 4421} |
| `webBotAuthPssKb` | {'int': 4421} |
| `windowRouterPssKb` | {'int': 4421} |
| `xfcePanelPssKb` | {'int': 4421} |
| `xvfbPssKb` | {'int': 4421} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1007} |
| `kind` | {'str': 1007} |
| `source` | {'str': 1007} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4421 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
