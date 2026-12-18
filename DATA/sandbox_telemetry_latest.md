# sandbox_telemetry_parse — 2026-12-18 08:29:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5627662 lines=12207
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5488 |
| `process_role_sample` | 5488 |
| `store_fuse_start` | 1221 |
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
| `chromeBrowserPssKb` | {'int': 5488} |
| `chromeGpuPssKb` | {'int': 5488} |
| `chromeOtherPssKb` | {'int': 5488} |
| `chromeProcesses` | {'int': 5488} |
| `chromeProfiles` | {'int': 5488} |
| `chromeRendererMaxPssKb` | {'int': 5488} |
| `chromeRendererPssKb` | {'int': 5488} |
| `chromeRenderers` | {'int': 5488} |
| `chromeTabs` | {'int': 5488} |
| `chromeTabsProbedProfiles` | {'int': 5488} |
| `chromeUtilityPssKb` | {'int': 5488} |
| `desktopPssKb` | {'int': 5488} |
| `hostPssKb` | {'int': 5488} |
| `kind` | {'str': 5488} |
| `memAvailableKb` | {'int': 5488} |
| `memTotalKb` | {'int': 5488} |
| `otherPssKb` | {'int': 5488} |
| `processes` | {'int': 5488} |
| `pssFallbackProcesses` | {'int': 5488} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5488} |
| `boundedLogPssKb` | {'int': 5488} |
| `boxNodeOtherPssKb` | {'int': 5488} |
| `cookiePersistPssKb` | {'int': 5488} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5488} |
| `execDaemonWindowProcesses` | {'int': 5488} |
| `execDaemonWindowPssKb` | {'int': 5488} |
| `kind` | {'str': 5488} |
| `playwrightServerPssKb` | {'int': 5488} |
| `playwrightWorkerPssKb` | {'int': 5488} |
| `sandHostPssKb` | {'int': 5488} |
| `sessionSyncPssKb` | {'int': 5488} |
| `supervisorPssKb` | {'int': 5488} |
| `uaGovernorPssKb` | {'int': 5488} |
| `unrecognizedNodeProcesses` | {'int': 5488} |
| `unrecognizedNodePssKb` | {'int': 5488} |
| `webBotAuthPssKb` | {'int': 5488} |
| `windowRouterPssKb` | {'int': 5488} |
| `xfcePanelPssKb` | {'int': 5488} |
| `xvfbPssKb` | {'int': 5488} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1221} |
| `kind` | {'str': 1221} |
| `source` | {'str': 1221} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5488 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
