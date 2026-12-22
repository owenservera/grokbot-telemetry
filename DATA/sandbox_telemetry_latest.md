# sandbox_telemetry_parse — 2026-12-22 05:09:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7261485 lines=15748
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7086 |
| `process_role_sample` | 7086 |
| `store_fuse_start` | 1564 |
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
| `chromeBrowserPssKb` | {'int': 7086} |
| `chromeGpuPssKb` | {'int': 7086} |
| `chromeOtherPssKb` | {'int': 7086} |
| `chromeProcesses` | {'int': 7086} |
| `chromeProfiles` | {'int': 7086} |
| `chromeRendererMaxPssKb` | {'int': 7086} |
| `chromeRendererPssKb` | {'int': 7086} |
| `chromeRenderers` | {'int': 7086} |
| `chromeTabs` | {'int': 7086} |
| `chromeTabsProbedProfiles` | {'int': 7086} |
| `chromeUtilityPssKb` | {'int': 7086} |
| `desktopPssKb` | {'int': 7086} |
| `hostPssKb` | {'int': 7086} |
| `kind` | {'str': 7086} |
| `memAvailableKb` | {'int': 7086} |
| `memTotalKb` | {'int': 7086} |
| `otherPssKb` | {'int': 7086} |
| `processes` | {'int': 7086} |
| `pssFallbackProcesses` | {'int': 7086} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7086} |
| `boundedLogPssKb` | {'int': 7086} |
| `boxNodeOtherPssKb` | {'int': 7086} |
| `cookiePersistPssKb` | {'int': 7086} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7086} |
| `execDaemonWindowProcesses` | {'int': 7086} |
| `execDaemonWindowPssKb` | {'int': 7086} |
| `kind` | {'str': 7086} |
| `playwrightServerPssKb` | {'int': 7086} |
| `playwrightWorkerPssKb` | {'int': 7086} |
| `sandHostPssKb` | {'int': 7086} |
| `sessionSyncPssKb` | {'int': 7086} |
| `supervisorPssKb` | {'int': 7086} |
| `uaGovernorPssKb` | {'int': 7086} |
| `unrecognizedNodeProcesses` | {'int': 7086} |
| `unrecognizedNodePssKb` | {'int': 7086} |
| `webBotAuthPssKb` | {'int': 7086} |
| `windowRouterPssKb` | {'int': 7086} |
| `xfcePanelPssKb` | {'int': 7086} |
| `xvfbPssKb` | {'int': 7086} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1564} |
| `kind` | {'str': 1564} |
| `source` | {'str': 1564} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7086 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
