# sandbox_telemetry_parse — 2026-12-18 00:30:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5275452 lines=11450
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5143 |
| `process_role_sample` | 5143 |
| `store_fuse_start` | 1154 |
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
| `chromeBrowserPssKb` | {'int': 5143} |
| `chromeGpuPssKb` | {'int': 5143} |
| `chromeOtherPssKb` | {'int': 5143} |
| `chromeProcesses` | {'int': 5143} |
| `chromeProfiles` | {'int': 5143} |
| `chromeRendererMaxPssKb` | {'int': 5143} |
| `chromeRendererPssKb` | {'int': 5143} |
| `chromeRenderers` | {'int': 5143} |
| `chromeTabs` | {'int': 5143} |
| `chromeTabsProbedProfiles` | {'int': 5143} |
| `chromeUtilityPssKb` | {'int': 5143} |
| `desktopPssKb` | {'int': 5143} |
| `hostPssKb` | {'int': 5143} |
| `kind` | {'str': 5143} |
| `memAvailableKb` | {'int': 5143} |
| `memTotalKb` | {'int': 5143} |
| `otherPssKb` | {'int': 5143} |
| `processes` | {'int': 5143} |
| `pssFallbackProcesses` | {'int': 5143} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5143} |
| `boundedLogPssKb` | {'int': 5143} |
| `boxNodeOtherPssKb` | {'int': 5143} |
| `cookiePersistPssKb` | {'int': 5143} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5143} |
| `execDaemonWindowProcesses` | {'int': 5143} |
| `execDaemonWindowPssKb` | {'int': 5143} |
| `kind` | {'str': 5143} |
| `playwrightServerPssKb` | {'int': 5143} |
| `playwrightWorkerPssKb` | {'int': 5143} |
| `sandHostPssKb` | {'int': 5143} |
| `sessionSyncPssKb` | {'int': 5143} |
| `supervisorPssKb` | {'int': 5143} |
| `uaGovernorPssKb` | {'int': 5143} |
| `unrecognizedNodeProcesses` | {'int': 5143} |
| `unrecognizedNodePssKb` | {'int': 5143} |
| `webBotAuthPssKb` | {'int': 5143} |
| `windowRouterPssKb` | {'int': 5143} |
| `xfcePanelPssKb` | {'int': 5143} |
| `xvfbPssKb` | {'int': 5143} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1154} |
| `kind` | {'str': 1154} |
| `source` | {'str': 1154} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5143 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
