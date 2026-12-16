# sandbox_telemetry_parse — 2026-12-16 10:40:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3546157 lines=7751
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3457 |
| `process_role_sample` | 3457 |
| `store_fuse_start` | 827 |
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
| `chromeBrowserPssKb` | {'int': 3457} |
| `chromeGpuPssKb` | {'int': 3457} |
| `chromeOtherPssKb` | {'int': 3457} |
| `chromeProcesses` | {'int': 3457} |
| `chromeProfiles` | {'int': 3457} |
| `chromeRendererMaxPssKb` | {'int': 3457} |
| `chromeRendererPssKb` | {'int': 3457} |
| `chromeRenderers` | {'int': 3457} |
| `chromeTabs` | {'int': 3457} |
| `chromeTabsProbedProfiles` | {'int': 3457} |
| `chromeUtilityPssKb` | {'int': 3457} |
| `desktopPssKb` | {'int': 3457} |
| `hostPssKb` | {'int': 3457} |
| `kind` | {'str': 3457} |
| `memAvailableKb` | {'int': 3457} |
| `memTotalKb` | {'int': 3457} |
| `otherPssKb` | {'int': 3457} |
| `processes` | {'int': 3457} |
| `pssFallbackProcesses` | {'int': 3457} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3457} |
| `boundedLogPssKb` | {'int': 3457} |
| `boxNodeOtherPssKb` | {'int': 3457} |
| `cookiePersistPssKb` | {'int': 3457} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3457} |
| `execDaemonWindowProcesses` | {'int': 3457} |
| `execDaemonWindowPssKb` | {'int': 3457} |
| `kind` | {'str': 3457} |
| `playwrightServerPssKb` | {'int': 3457} |
| `playwrightWorkerPssKb` | {'int': 3457} |
| `sandHostPssKb` | {'int': 3457} |
| `sessionSyncPssKb` | {'int': 3457} |
| `supervisorPssKb` | {'int': 3457} |
| `uaGovernorPssKb` | {'int': 3457} |
| `unrecognizedNodeProcesses` | {'int': 3457} |
| `unrecognizedNodePssKb` | {'int': 3457} |
| `webBotAuthPssKb` | {'int': 3457} |
| `windowRouterPssKb` | {'int': 3457} |
| `xfcePanelPssKb` | {'int': 3457} |
| `xvfbPssKb` | {'int': 3457} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 827} |
| `kind` | {'str': 827} |
| `source` | {'str': 827} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3457 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
