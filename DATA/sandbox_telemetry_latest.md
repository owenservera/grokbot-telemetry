# sandbox_telemetry_parse — 2026-12-19 20:03:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6563568 lines=14243
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6403 |
| `process_role_sample` | 6403 |
| `store_fuse_start` | 1427 |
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
| `chromeBrowserPssKb` | {'int': 6403} |
| `chromeGpuPssKb` | {'int': 6403} |
| `chromeOtherPssKb` | {'int': 6403} |
| `chromeProcesses` | {'int': 6403} |
| `chromeProfiles` | {'int': 6403} |
| `chromeRendererMaxPssKb` | {'int': 6403} |
| `chromeRendererPssKb` | {'int': 6403} |
| `chromeRenderers` | {'int': 6403} |
| `chromeTabs` | {'int': 6403} |
| `chromeTabsProbedProfiles` | {'int': 6403} |
| `chromeUtilityPssKb` | {'int': 6403} |
| `desktopPssKb` | {'int': 6403} |
| `hostPssKb` | {'int': 6403} |
| `kind` | {'str': 6403} |
| `memAvailableKb` | {'int': 6403} |
| `memTotalKb` | {'int': 6403} |
| `otherPssKb` | {'int': 6403} |
| `processes` | {'int': 6403} |
| `pssFallbackProcesses` | {'int': 6403} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6403} |
| `boundedLogPssKb` | {'int': 6403} |
| `boxNodeOtherPssKb` | {'int': 6403} |
| `cookiePersistPssKb` | {'int': 6403} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6403} |
| `execDaemonWindowProcesses` | {'int': 6403} |
| `execDaemonWindowPssKb` | {'int': 6403} |
| `kind` | {'str': 6403} |
| `playwrightServerPssKb` | {'int': 6403} |
| `playwrightWorkerPssKb` | {'int': 6403} |
| `sandHostPssKb` | {'int': 6403} |
| `sessionSyncPssKb` | {'int': 6403} |
| `supervisorPssKb` | {'int': 6403} |
| `uaGovernorPssKb` | {'int': 6403} |
| `unrecognizedNodeProcesses` | {'int': 6403} |
| `unrecognizedNodePssKb` | {'int': 6403} |
| `webBotAuthPssKb` | {'int': 6403} |
| `windowRouterPssKb` | {'int': 6403} |
| `xfcePanelPssKb` | {'int': 6403} |
| `xvfbPssKb` | {'int': 6403} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1427} |
| `kind` | {'str': 1427} |
| `source` | {'str': 1427} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6403 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
