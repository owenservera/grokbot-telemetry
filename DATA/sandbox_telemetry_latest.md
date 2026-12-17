# sandbox_telemetry_parse — 2026-12-17 01:09:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4217117 lines=9175
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4112 |
| `process_role_sample` | 4112 |
| `store_fuse_start` | 941 |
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
| `chromeBrowserPssKb` | {'int': 4112} |
| `chromeGpuPssKb` | {'int': 4112} |
| `chromeOtherPssKb` | {'int': 4112} |
| `chromeProcesses` | {'int': 4112} |
| `chromeProfiles` | {'int': 4112} |
| `chromeRendererMaxPssKb` | {'int': 4112} |
| `chromeRendererPssKb` | {'int': 4112} |
| `chromeRenderers` | {'int': 4112} |
| `chromeTabs` | {'int': 4112} |
| `chromeTabsProbedProfiles` | {'int': 4112} |
| `chromeUtilityPssKb` | {'int': 4112} |
| `desktopPssKb` | {'int': 4112} |
| `hostPssKb` | {'int': 4112} |
| `kind` | {'str': 4112} |
| `memAvailableKb` | {'int': 4112} |
| `memTotalKb` | {'int': 4112} |
| `otherPssKb` | {'int': 4112} |
| `processes` | {'int': 4112} |
| `pssFallbackProcesses` | {'int': 4112} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4112} |
| `boundedLogPssKb` | {'int': 4112} |
| `boxNodeOtherPssKb` | {'int': 4112} |
| `cookiePersistPssKb` | {'int': 4112} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4112} |
| `execDaemonWindowProcesses` | {'int': 4112} |
| `execDaemonWindowPssKb` | {'int': 4112} |
| `kind` | {'str': 4112} |
| `playwrightServerPssKb` | {'int': 4112} |
| `playwrightWorkerPssKb` | {'int': 4112} |
| `sandHostPssKb` | {'int': 4112} |
| `sessionSyncPssKb` | {'int': 4112} |
| `supervisorPssKb` | {'int': 4112} |
| `uaGovernorPssKb` | {'int': 4112} |
| `unrecognizedNodeProcesses` | {'int': 4112} |
| `unrecognizedNodePssKb` | {'int': 4112} |
| `webBotAuthPssKb` | {'int': 4112} |
| `windowRouterPssKb` | {'int': 4112} |
| `xfcePanelPssKb` | {'int': 4112} |
| `xvfbPssKb` | {'int': 4112} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 941} |
| `kind` | {'str': 941} |
| `source` | {'str': 941} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4112 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
