# sandbox_telemetry_parse — 2026-12-17 11:51:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4709456 lines=10228
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4592 |
| `process_role_sample` | 4592 |
| `store_fuse_start` | 1034 |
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
| `chromeBrowserPssKb` | {'int': 4592} |
| `chromeGpuPssKb` | {'int': 4592} |
| `chromeOtherPssKb` | {'int': 4592} |
| `chromeProcesses` | {'int': 4592} |
| `chromeProfiles` | {'int': 4592} |
| `chromeRendererMaxPssKb` | {'int': 4592} |
| `chromeRendererPssKb` | {'int': 4592} |
| `chromeRenderers` | {'int': 4592} |
| `chromeTabs` | {'int': 4592} |
| `chromeTabsProbedProfiles` | {'int': 4592} |
| `chromeUtilityPssKb` | {'int': 4592} |
| `desktopPssKb` | {'int': 4592} |
| `hostPssKb` | {'int': 4592} |
| `kind` | {'str': 4592} |
| `memAvailableKb` | {'int': 4592} |
| `memTotalKb` | {'int': 4592} |
| `otherPssKb` | {'int': 4592} |
| `processes` | {'int': 4592} |
| `pssFallbackProcesses` | {'int': 4592} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4592} |
| `boundedLogPssKb` | {'int': 4592} |
| `boxNodeOtherPssKb` | {'int': 4592} |
| `cookiePersistPssKb` | {'int': 4592} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4592} |
| `execDaemonWindowProcesses` | {'int': 4592} |
| `execDaemonWindowPssKb` | {'int': 4592} |
| `kind` | {'str': 4592} |
| `playwrightServerPssKb` | {'int': 4592} |
| `playwrightWorkerPssKb` | {'int': 4592} |
| `sandHostPssKb` | {'int': 4592} |
| `sessionSyncPssKb` | {'int': 4592} |
| `supervisorPssKb` | {'int': 4592} |
| `uaGovernorPssKb` | {'int': 4592} |
| `unrecognizedNodeProcesses` | {'int': 4592} |
| `unrecognizedNodePssKb` | {'int': 4592} |
| `webBotAuthPssKb` | {'int': 4592} |
| `windowRouterPssKb` | {'int': 4592} |
| `xfcePanelPssKb` | {'int': 4592} |
| `xvfbPssKb` | {'int': 4592} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1034} |
| `kind` | {'str': 1034} |
| `source` | {'str': 1034} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4592 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
