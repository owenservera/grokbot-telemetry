# sandbox_telemetry_parse — 2026-12-21 16:59:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6736390 lines=14613
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6572 |
| `process_role_sample` | 6572 |
| `store_fuse_start` | 1457 |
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
| `chromeBrowserPssKb` | {'int': 6572} |
| `chromeGpuPssKb` | {'int': 6572} |
| `chromeOtherPssKb` | {'int': 6572} |
| `chromeProcesses` | {'int': 6572} |
| `chromeProfiles` | {'int': 6572} |
| `chromeRendererMaxPssKb` | {'int': 6572} |
| `chromeRendererPssKb` | {'int': 6572} |
| `chromeRenderers` | {'int': 6572} |
| `chromeTabs` | {'int': 6572} |
| `chromeTabsProbedProfiles` | {'int': 6572} |
| `chromeUtilityPssKb` | {'int': 6572} |
| `desktopPssKb` | {'int': 6572} |
| `hostPssKb` | {'int': 6572} |
| `kind` | {'str': 6572} |
| `memAvailableKb` | {'int': 6572} |
| `memTotalKb` | {'int': 6572} |
| `otherPssKb` | {'int': 6572} |
| `processes` | {'int': 6572} |
| `pssFallbackProcesses` | {'int': 6572} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6572} |
| `boundedLogPssKb` | {'int': 6572} |
| `boxNodeOtherPssKb` | {'int': 6572} |
| `cookiePersistPssKb` | {'int': 6572} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6572} |
| `execDaemonWindowProcesses` | {'int': 6572} |
| `execDaemonWindowPssKb` | {'int': 6572} |
| `kind` | {'str': 6572} |
| `playwrightServerPssKb` | {'int': 6572} |
| `playwrightWorkerPssKb` | {'int': 6572} |
| `sandHostPssKb` | {'int': 6572} |
| `sessionSyncPssKb` | {'int': 6572} |
| `supervisorPssKb` | {'int': 6572} |
| `uaGovernorPssKb` | {'int': 6572} |
| `unrecognizedNodeProcesses` | {'int': 6572} |
| `unrecognizedNodePssKb` | {'int': 6572} |
| `webBotAuthPssKb` | {'int': 6572} |
| `windowRouterPssKb` | {'int': 6572} |
| `xfcePanelPssKb` | {'int': 6572} |
| `xvfbPssKb` | {'int': 6572} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1457} |
| `kind` | {'str': 1457} |
| `source` | {'str': 1457} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6572 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
