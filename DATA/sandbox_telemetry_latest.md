# sandbox_telemetry_parse — 2026-12-18 17:30:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5995201 lines=13010
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5847 |
| `process_role_sample` | 5847 |
| `store_fuse_start` | 1306 |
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
| `chromeBrowserPssKb` | {'int': 5847} |
| `chromeGpuPssKb` | {'int': 5847} |
| `chromeOtherPssKb` | {'int': 5847} |
| `chromeProcesses` | {'int': 5847} |
| `chromeProfiles` | {'int': 5847} |
| `chromeRendererMaxPssKb` | {'int': 5847} |
| `chromeRendererPssKb` | {'int': 5847} |
| `chromeRenderers` | {'int': 5847} |
| `chromeTabs` | {'int': 5847} |
| `chromeTabsProbedProfiles` | {'int': 5847} |
| `chromeUtilityPssKb` | {'int': 5847} |
| `desktopPssKb` | {'int': 5847} |
| `hostPssKb` | {'int': 5847} |
| `kind` | {'str': 5847} |
| `memAvailableKb` | {'int': 5847} |
| `memTotalKb` | {'int': 5847} |
| `otherPssKb` | {'int': 5847} |
| `processes` | {'int': 5847} |
| `pssFallbackProcesses` | {'int': 5847} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5847} |
| `boundedLogPssKb` | {'int': 5847} |
| `boxNodeOtherPssKb` | {'int': 5847} |
| `cookiePersistPssKb` | {'int': 5847} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5847} |
| `execDaemonWindowProcesses` | {'int': 5847} |
| `execDaemonWindowPssKb` | {'int': 5847} |
| `kind` | {'str': 5847} |
| `playwrightServerPssKb` | {'int': 5847} |
| `playwrightWorkerPssKb` | {'int': 5847} |
| `sandHostPssKb` | {'int': 5847} |
| `sessionSyncPssKb` | {'int': 5847} |
| `supervisorPssKb` | {'int': 5847} |
| `uaGovernorPssKb` | {'int': 5847} |
| `unrecognizedNodeProcesses` | {'int': 5847} |
| `unrecognizedNodePssKb` | {'int': 5847} |
| `webBotAuthPssKb` | {'int': 5847} |
| `windowRouterPssKb` | {'int': 5847} |
| `xfcePanelPssKb` | {'int': 5847} |
| `xvfbPssKb` | {'int': 5847} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1306} |
| `kind` | {'str': 1306} |
| `source` | {'str': 1306} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5847 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
