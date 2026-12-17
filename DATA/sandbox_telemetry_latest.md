# sandbox_telemetry_parse — 2026-12-17 11:10:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4673682 lines=10153
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4557 |
| `process_role_sample` | 4557 |
| `store_fuse_start` | 1029 |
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
| `chromeBrowserPssKb` | {'int': 4557} |
| `chromeGpuPssKb` | {'int': 4557} |
| `chromeOtherPssKb` | {'int': 4557} |
| `chromeProcesses` | {'int': 4557} |
| `chromeProfiles` | {'int': 4557} |
| `chromeRendererMaxPssKb` | {'int': 4557} |
| `chromeRendererPssKb` | {'int': 4557} |
| `chromeRenderers` | {'int': 4557} |
| `chromeTabs` | {'int': 4557} |
| `chromeTabsProbedProfiles` | {'int': 4557} |
| `chromeUtilityPssKb` | {'int': 4557} |
| `desktopPssKb` | {'int': 4557} |
| `hostPssKb` | {'int': 4557} |
| `kind` | {'str': 4557} |
| `memAvailableKb` | {'int': 4557} |
| `memTotalKb` | {'int': 4557} |
| `otherPssKb` | {'int': 4557} |
| `processes` | {'int': 4557} |
| `pssFallbackProcesses` | {'int': 4557} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4557} |
| `boundedLogPssKb` | {'int': 4557} |
| `boxNodeOtherPssKb` | {'int': 4557} |
| `cookiePersistPssKb` | {'int': 4557} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4557} |
| `execDaemonWindowProcesses` | {'int': 4557} |
| `execDaemonWindowPssKb` | {'int': 4557} |
| `kind` | {'str': 4557} |
| `playwrightServerPssKb` | {'int': 4557} |
| `playwrightWorkerPssKb` | {'int': 4557} |
| `sandHostPssKb` | {'int': 4557} |
| `sessionSyncPssKb` | {'int': 4557} |
| `supervisorPssKb` | {'int': 4557} |
| `uaGovernorPssKb` | {'int': 4557} |
| `unrecognizedNodeProcesses` | {'int': 4557} |
| `unrecognizedNodePssKb` | {'int': 4557} |
| `webBotAuthPssKb` | {'int': 4557} |
| `windowRouterPssKb` | {'int': 4557} |
| `xfcePanelPssKb` | {'int': 4557} |
| `xvfbPssKb` | {'int': 4557} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1029} |
| `kind` | {'str': 1029} |
| `source` | {'str': 1029} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4557 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
