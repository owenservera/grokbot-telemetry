# sandbox_telemetry_parse — 2026-12-18 04:42:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5465053 lines=11853
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5329 |
| `process_role_sample` | 5329 |
| `store_fuse_start` | 1185 |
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
| `chromeBrowserPssKb` | {'int': 5329} |
| `chromeGpuPssKb` | {'int': 5329} |
| `chromeOtherPssKb` | {'int': 5329} |
| `chromeProcesses` | {'int': 5329} |
| `chromeProfiles` | {'int': 5329} |
| `chromeRendererMaxPssKb` | {'int': 5329} |
| `chromeRendererPssKb` | {'int': 5329} |
| `chromeRenderers` | {'int': 5329} |
| `chromeTabs` | {'int': 5329} |
| `chromeTabsProbedProfiles` | {'int': 5329} |
| `chromeUtilityPssKb` | {'int': 5329} |
| `desktopPssKb` | {'int': 5329} |
| `hostPssKb` | {'int': 5329} |
| `kind` | {'str': 5329} |
| `memAvailableKb` | {'int': 5329} |
| `memTotalKb` | {'int': 5329} |
| `otherPssKb` | {'int': 5329} |
| `processes` | {'int': 5329} |
| `pssFallbackProcesses` | {'int': 5329} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5329} |
| `boundedLogPssKb` | {'int': 5329} |
| `boxNodeOtherPssKb` | {'int': 5329} |
| `cookiePersistPssKb` | {'int': 5329} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5329} |
| `execDaemonWindowProcesses` | {'int': 5329} |
| `execDaemonWindowPssKb` | {'int': 5329} |
| `kind` | {'str': 5329} |
| `playwrightServerPssKb` | {'int': 5329} |
| `playwrightWorkerPssKb` | {'int': 5329} |
| `sandHostPssKb` | {'int': 5329} |
| `sessionSyncPssKb` | {'int': 5329} |
| `supervisorPssKb` | {'int': 5329} |
| `uaGovernorPssKb` | {'int': 5329} |
| `unrecognizedNodeProcesses` | {'int': 5329} |
| `unrecognizedNodePssKb` | {'int': 5329} |
| `webBotAuthPssKb` | {'int': 5329} |
| `windowRouterPssKb` | {'int': 5329} |
| `xfcePanelPssKb` | {'int': 5329} |
| `xvfbPssKb` | {'int': 5329} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1185} |
| `kind` | {'str': 1185} |
| `source` | {'str': 1185} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5329 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
