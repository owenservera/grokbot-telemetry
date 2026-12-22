# sandbox_telemetry_parse — 2026-12-22 08:09:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7384551 lines=16016
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7206 |
| `process_role_sample` | 7206 |
| `store_fuse_start` | 1592 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7206} |
| `chromeGpuPssKb` | {'int': 7206} |
| `chromeOtherPssKb` | {'int': 7206} |
| `chromeProcesses` | {'int': 7206} |
| `chromeProfiles` | {'int': 7206} |
| `chromeRendererMaxPssKb` | {'int': 7206} |
| `chromeRendererPssKb` | {'int': 7206} |
| `chromeRenderers` | {'int': 7206} |
| `chromeTabs` | {'int': 7206} |
| `chromeTabsProbedProfiles` | {'int': 7206} |
| `chromeUtilityPssKb` | {'int': 7206} |
| `desktopPssKb` | {'int': 7206} |
| `hostPssKb` | {'int': 7206} |
| `kind` | {'str': 7206} |
| `memAvailableKb` | {'int': 7206} |
| `memTotalKb` | {'int': 7206} |
| `otherPssKb` | {'int': 7206} |
| `processes` | {'int': 7206} |
| `pssFallbackProcesses` | {'int': 7206} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7206} |
| `boundedLogPssKb` | {'int': 7206} |
| `boxNodeOtherPssKb` | {'int': 7206} |
| `cookiePersistPssKb` | {'int': 7206} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7206} |
| `execDaemonWindowProcesses` | {'int': 7206} |
| `execDaemonWindowPssKb` | {'int': 7206} |
| `kind` | {'str': 7206} |
| `playwrightServerPssKb` | {'int': 7206} |
| `playwrightWorkerPssKb` | {'int': 7206} |
| `sandHostPssKb` | {'int': 7206} |
| `sessionSyncPssKb` | {'int': 7206} |
| `supervisorPssKb` | {'int': 7206} |
| `uaGovernorPssKb` | {'int': 7206} |
| `unrecognizedNodeProcesses` | {'int': 7206} |
| `unrecognizedNodePssKb` | {'int': 7206} |
| `webBotAuthPssKb` | {'int': 7206} |
| `windowRouterPssKb` | {'int': 7206} |
| `xfcePanelPssKb` | {'int': 7206} |
| `xvfbPssKb` | {'int': 7206} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1592} |
| `kind` | {'str': 1592} |
| `source` | {'str': 1592} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7206 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
