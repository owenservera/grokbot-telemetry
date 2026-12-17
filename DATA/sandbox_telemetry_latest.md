# sandbox_telemetry_parse — 2026-12-17 21:33:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5144130 lines=11169
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5015 |
| `process_role_sample` | 5015 |
| `store_fuse_start` | 1129 |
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
| `chromeBrowserPssKb` | {'int': 5015} |
| `chromeGpuPssKb` | {'int': 5015} |
| `chromeOtherPssKb` | {'int': 5015} |
| `chromeProcesses` | {'int': 5015} |
| `chromeProfiles` | {'int': 5015} |
| `chromeRendererMaxPssKb` | {'int': 5015} |
| `chromeRendererPssKb` | {'int': 5015} |
| `chromeRenderers` | {'int': 5015} |
| `chromeTabs` | {'int': 5015} |
| `chromeTabsProbedProfiles` | {'int': 5015} |
| `chromeUtilityPssKb` | {'int': 5015} |
| `desktopPssKb` | {'int': 5015} |
| `hostPssKb` | {'int': 5015} |
| `kind` | {'str': 5015} |
| `memAvailableKb` | {'int': 5015} |
| `memTotalKb` | {'int': 5015} |
| `otherPssKb` | {'int': 5015} |
| `processes` | {'int': 5015} |
| `pssFallbackProcesses` | {'int': 5015} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5015} |
| `boundedLogPssKb` | {'int': 5015} |
| `boxNodeOtherPssKb` | {'int': 5015} |
| `cookiePersistPssKb` | {'int': 5015} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5015} |
| `execDaemonWindowProcesses` | {'int': 5015} |
| `execDaemonWindowPssKb` | {'int': 5015} |
| `kind` | {'str': 5015} |
| `playwrightServerPssKb` | {'int': 5015} |
| `playwrightWorkerPssKb` | {'int': 5015} |
| `sandHostPssKb` | {'int': 5015} |
| `sessionSyncPssKb` | {'int': 5015} |
| `supervisorPssKb` | {'int': 5015} |
| `uaGovernorPssKb` | {'int': 5015} |
| `unrecognizedNodeProcesses` | {'int': 5015} |
| `unrecognizedNodePssKb` | {'int': 5015} |
| `webBotAuthPssKb` | {'int': 5015} |
| `windowRouterPssKb` | {'int': 5015} |
| `xfcePanelPssKb` | {'int': 5015} |
| `xvfbPssKb` | {'int': 5015} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1129} |
| `kind` | {'str': 1129} |
| `source` | {'str': 1129} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5015 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
