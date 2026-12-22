# sandbox_telemetry_parse — 2026-12-23 00:12:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8019063 lines=17403
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7822 |
| `process_role_sample` | 7822 |
| `store_fuse_start` | 1747 |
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
| `chromeBrowserPssKb` | {'int': 7822} |
| `chromeGpuPssKb` | {'int': 7822} |
| `chromeOtherPssKb` | {'int': 7822} |
| `chromeProcesses` | {'int': 7822} |
| `chromeProfiles` | {'int': 7822} |
| `chromeRendererMaxPssKb` | {'int': 7822} |
| `chromeRendererPssKb` | {'int': 7822} |
| `chromeRenderers` | {'int': 7822} |
| `chromeTabs` | {'int': 7822} |
| `chromeTabsProbedProfiles` | {'int': 7822} |
| `chromeUtilityPssKb` | {'int': 7822} |
| `desktopPssKb` | {'int': 7822} |
| `hostPssKb` | {'int': 7822} |
| `kind` | {'str': 7822} |
| `memAvailableKb` | {'int': 7822} |
| `memTotalKb` | {'int': 7822} |
| `otherPssKb` | {'int': 7822} |
| `processes` | {'int': 7822} |
| `pssFallbackProcesses` | {'int': 7822} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7822} |
| `boundedLogPssKb` | {'int': 7822} |
| `boxNodeOtherPssKb` | {'int': 7822} |
| `cookiePersistPssKb` | {'int': 7822} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7822} |
| `execDaemonWindowProcesses` | {'int': 7822} |
| `execDaemonWindowPssKb` | {'int': 7822} |
| `kind` | {'str': 7822} |
| `playwrightServerPssKb` | {'int': 7822} |
| `playwrightWorkerPssKb` | {'int': 7822} |
| `sandHostPssKb` | {'int': 7822} |
| `sessionSyncPssKb` | {'int': 7822} |
| `supervisorPssKb` | {'int': 7822} |
| `uaGovernorPssKb` | {'int': 7822} |
| `unrecognizedNodeProcesses` | {'int': 7822} |
| `unrecognizedNodePssKb` | {'int': 7822} |
| `webBotAuthPssKb` | {'int': 7822} |
| `windowRouterPssKb` | {'int': 7822} |
| `xfcePanelPssKb` | {'int': 7822} |
| `xvfbPssKb` | {'int': 7822} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1747} |
| `kind` | {'str': 1747} |
| `source` | {'str': 1747} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7822 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
