# sandbox_telemetry_parse — 2026-12-22 05:28:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7274710 lines=15776
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7099 |
| `process_role_sample` | 7099 |
| `store_fuse_start` | 1566 |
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
| `chromeBrowserPssKb` | {'int': 7099} |
| `chromeGpuPssKb` | {'int': 7099} |
| `chromeOtherPssKb` | {'int': 7099} |
| `chromeProcesses` | {'int': 7099} |
| `chromeProfiles` | {'int': 7099} |
| `chromeRendererMaxPssKb` | {'int': 7099} |
| `chromeRendererPssKb` | {'int': 7099} |
| `chromeRenderers` | {'int': 7099} |
| `chromeTabs` | {'int': 7099} |
| `chromeTabsProbedProfiles` | {'int': 7099} |
| `chromeUtilityPssKb` | {'int': 7099} |
| `desktopPssKb` | {'int': 7099} |
| `hostPssKb` | {'int': 7099} |
| `kind` | {'str': 7099} |
| `memAvailableKb` | {'int': 7099} |
| `memTotalKb` | {'int': 7099} |
| `otherPssKb` | {'int': 7099} |
| `processes` | {'int': 7099} |
| `pssFallbackProcesses` | {'int': 7099} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7099} |
| `boundedLogPssKb` | {'int': 7099} |
| `boxNodeOtherPssKb` | {'int': 7099} |
| `cookiePersistPssKb` | {'int': 7099} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7099} |
| `execDaemonWindowProcesses` | {'int': 7099} |
| `execDaemonWindowPssKb` | {'int': 7099} |
| `kind` | {'str': 7099} |
| `playwrightServerPssKb` | {'int': 7099} |
| `playwrightWorkerPssKb` | {'int': 7099} |
| `sandHostPssKb` | {'int': 7099} |
| `sessionSyncPssKb` | {'int': 7099} |
| `supervisorPssKb` | {'int': 7099} |
| `uaGovernorPssKb` | {'int': 7099} |
| `unrecognizedNodeProcesses` | {'int': 7099} |
| `unrecognizedNodePssKb` | {'int': 7099} |
| `webBotAuthPssKb` | {'int': 7099} |
| `windowRouterPssKb` | {'int': 7099} |
| `xfcePanelPssKb` | {'int': 7099} |
| `xvfbPssKb` | {'int': 7099} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1566} |
| `kind` | {'str': 1566} |
| `source` | {'str': 1566} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7099 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
