# sandbox_telemetry_parse — 2026-12-17 23:59:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5251893 lines=11400
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5120 |
| `process_role_sample` | 5120 |
| `store_fuse_start` | 1150 |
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
| `chromeBrowserPssKb` | {'int': 5120} |
| `chromeGpuPssKb` | {'int': 5120} |
| `chromeOtherPssKb` | {'int': 5120} |
| `chromeProcesses` | {'int': 5120} |
| `chromeProfiles` | {'int': 5120} |
| `chromeRendererMaxPssKb` | {'int': 5120} |
| `chromeRendererPssKb` | {'int': 5120} |
| `chromeRenderers` | {'int': 5120} |
| `chromeTabs` | {'int': 5120} |
| `chromeTabsProbedProfiles` | {'int': 5120} |
| `chromeUtilityPssKb` | {'int': 5120} |
| `desktopPssKb` | {'int': 5120} |
| `hostPssKb` | {'int': 5120} |
| `kind` | {'str': 5120} |
| `memAvailableKb` | {'int': 5120} |
| `memTotalKb` | {'int': 5120} |
| `otherPssKb` | {'int': 5120} |
| `processes` | {'int': 5120} |
| `pssFallbackProcesses` | {'int': 5120} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5120} |
| `boundedLogPssKb` | {'int': 5120} |
| `boxNodeOtherPssKb` | {'int': 5120} |
| `cookiePersistPssKb` | {'int': 5120} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5120} |
| `execDaemonWindowProcesses` | {'int': 5120} |
| `execDaemonWindowPssKb` | {'int': 5120} |
| `kind` | {'str': 5120} |
| `playwrightServerPssKb` | {'int': 5120} |
| `playwrightWorkerPssKb` | {'int': 5120} |
| `sandHostPssKb` | {'int': 5120} |
| `sessionSyncPssKb` | {'int': 5120} |
| `supervisorPssKb` | {'int': 5120} |
| `uaGovernorPssKb` | {'int': 5120} |
| `unrecognizedNodeProcesses` | {'int': 5120} |
| `unrecognizedNodePssKb` | {'int': 5120} |
| `webBotAuthPssKb` | {'int': 5120} |
| `windowRouterPssKb` | {'int': 5120} |
| `xfcePanelPssKb` | {'int': 5120} |
| `xvfbPssKb` | {'int': 5120} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1150} |
| `kind` | {'str': 1150} |
| `source` | {'str': 1150} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5120 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
