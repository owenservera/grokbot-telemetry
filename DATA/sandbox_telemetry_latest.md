# sandbox_telemetry_parse — 2026-12-16 21:11:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4025448 lines=8767
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3925 |
| `process_role_sample` | 3925 |
| `store_fuse_start` | 907 |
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
| `chromeBrowserPssKb` | {'int': 3925} |
| `chromeGpuPssKb` | {'int': 3925} |
| `chromeOtherPssKb` | {'int': 3925} |
| `chromeProcesses` | {'int': 3925} |
| `chromeProfiles` | {'int': 3925} |
| `chromeRendererMaxPssKb` | {'int': 3925} |
| `chromeRendererPssKb` | {'int': 3925} |
| `chromeRenderers` | {'int': 3925} |
| `chromeTabs` | {'int': 3925} |
| `chromeTabsProbedProfiles` | {'int': 3925} |
| `chromeUtilityPssKb` | {'int': 3925} |
| `desktopPssKb` | {'int': 3925} |
| `hostPssKb` | {'int': 3925} |
| `kind` | {'str': 3925} |
| `memAvailableKb` | {'int': 3925} |
| `memTotalKb` | {'int': 3925} |
| `otherPssKb` | {'int': 3925} |
| `processes` | {'int': 3925} |
| `pssFallbackProcesses` | {'int': 3925} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3925} |
| `boundedLogPssKb` | {'int': 3925} |
| `boxNodeOtherPssKb` | {'int': 3925} |
| `cookiePersistPssKb` | {'int': 3925} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3925} |
| `execDaemonWindowProcesses` | {'int': 3925} |
| `execDaemonWindowPssKb` | {'int': 3925} |
| `kind` | {'str': 3925} |
| `playwrightServerPssKb` | {'int': 3925} |
| `playwrightWorkerPssKb` | {'int': 3925} |
| `sandHostPssKb` | {'int': 3925} |
| `sessionSyncPssKb` | {'int': 3925} |
| `supervisorPssKb` | {'int': 3925} |
| `uaGovernorPssKb` | {'int': 3925} |
| `unrecognizedNodeProcesses` | {'int': 3925} |
| `unrecognizedNodePssKb` | {'int': 3925} |
| `webBotAuthPssKb` | {'int': 3925} |
| `windowRouterPssKb` | {'int': 3925} |
| `xfcePanelPssKb` | {'int': 3925} |
| `xvfbPssKb` | {'int': 3925} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 907} |
| `kind` | {'str': 907} |
| `source` | {'str': 907} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3925 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
