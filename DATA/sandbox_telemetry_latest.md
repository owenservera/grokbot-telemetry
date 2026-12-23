# sandbox_telemetry_parse — 2026-12-23 06:14:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8289415 lines=17976
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8086 |
| `process_role_sample` | 8086 |
| `store_fuse_start` | 1792 |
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
| `chromeBrowserPssKb` | {'int': 8086} |
| `chromeGpuPssKb` | {'int': 8086} |
| `chromeOtherPssKb` | {'int': 8086} |
| `chromeProcesses` | {'int': 8086} |
| `chromeProfiles` | {'int': 8086} |
| `chromeRendererMaxPssKb` | {'int': 8086} |
| `chromeRendererPssKb` | {'int': 8086} |
| `chromeRenderers` | {'int': 8086} |
| `chromeTabs` | {'int': 8086} |
| `chromeTabsProbedProfiles` | {'int': 8086} |
| `chromeUtilityPssKb` | {'int': 8086} |
| `desktopPssKb` | {'int': 8086} |
| `hostPssKb` | {'int': 8086} |
| `kind` | {'str': 8086} |
| `memAvailableKb` | {'int': 8086} |
| `memTotalKb` | {'int': 8086} |
| `otherPssKb` | {'int': 8086} |
| `processes` | {'int': 8086} |
| `pssFallbackProcesses` | {'int': 8086} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8086} |
| `boundedLogPssKb` | {'int': 8086} |
| `boxNodeOtherPssKb` | {'int': 8086} |
| `cookiePersistPssKb` | {'int': 8086} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8086} |
| `execDaemonWindowProcesses` | {'int': 8086} |
| `execDaemonWindowPssKb` | {'int': 8086} |
| `kind` | {'str': 8086} |
| `playwrightServerPssKb` | {'int': 8086} |
| `playwrightWorkerPssKb` | {'int': 8086} |
| `sandHostPssKb` | {'int': 8086} |
| `sessionSyncPssKb` | {'int': 8086} |
| `supervisorPssKb` | {'int': 8086} |
| `uaGovernorPssKb` | {'int': 8086} |
| `unrecognizedNodeProcesses` | {'int': 8086} |
| `unrecognizedNodePssKb` | {'int': 8086} |
| `webBotAuthPssKb` | {'int': 8086} |
| `windowRouterPssKb` | {'int': 8086} |
| `xfcePanelPssKb` | {'int': 8086} |
| `xvfbPssKb` | {'int': 8086} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1792} |
| `kind` | {'str': 1792} |
| `source` | {'str': 1792} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8086 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
